# Workflow design format (draft)

Status: draft, tried on several real workflows (see Lessons from trials). Nothing in `skills/` or `rules/` depends on it.

Scope: orchestration workflows in the style of Netflix/Orkes Conductor: a workflow is a sequence of tasks run by workers, with system tasks for branching (switch), dynamic forks and joins, sub-workflows and waits, and optional rollback workflows. The keywords map onto those constructs. It is not meant for BPMN-style business processes, CI pipelines or in-process state machines.

Goal: a plain-text way to describe such workflows in a design, as an alternative to workflow drawings. A design may be informal and incomplete: it can say what a workflow or task should do or produce, without saying how. When a part is precise enough, Claude can generate code from it with the ConductorSharp skill and the C# rule, and asks about the rest.

## Principles
- **Structure is fixed, content may be prose.** The order of tasks, branches, parallel work, failure and rollback use a few keywords; what a task does is plain language.
- **Precision is chosen per task.** Start with intent, add detail where it matters (see the levels below).
- **Undecided is explicit.** Write `OPEN: ...`; everything else is meant as written.
- **Text is the source.** A diagram is generated from the text when someone wants one, never drawn by hand.

## The format
A Markdown file with the workflow in an indented block. Indentation shows nesting.

| Keyword | Meaning |
|---|---|
| `workflow Name` | A workflow; a file may hold several (for example one per phase) |
| `task Name` | One unit of work; it may become one or more workers, or a system task |
| `optional` | After a task name: the workflow continues if it fails |
| `does:` | What it does, in prose |
| `produces:` | The expected result or output, in prose |
| `input:` / `output:` | Data in and out; `name = Task.field` says where a value comes from |
| `fail:` | Error code and when it occurs |
| `if` / `else` | A branch; the condition is prose or an expression |
| `parallel` / `branch` | Branches that run at the same time (a fork and join); a task or `if` directly under `parallel` is a branch of its own |
| `for each` | The same tasks for every item in a list (a dynamic fork, or a loop) |
| `wait` | Wait for an event or condition, with a limit |
| `rollback` | What to undo when the workflow fails |
| `uses:` | The task runs a sub-workflow (described elsewhere in the file, or existing) |
| `OPEN:` | An undecided point; Claude asks instead of guessing |

Other `key:` lines (`retry:`, `timeout:`, `external:`, `note:`, `worker:` for the implementing worker when its name differs from the task) are allowed and read as prose. Add a keyword to the table only when it keeps coming back.

### Precision levels per task
1. **Intent**: `does:` only
2. **Outcome**: `does:` and/or `produces:`, plus `fail:`
3. **Contract**: typed `input:` / `output:` with bindings, the external call, retries and timeouts; needed before code generation

## Example: informal
```
workflow ProvisionWorkspace
  does:   set up mail and storage for a new customer
  input:  customer, chosen products
  output: an account id per product

  task ValidateOrder
    produces: a clean order, or E100 listing what is wrong
  parallel
    branch
      if the customer chose mail
        task CreateMailbox
          does: create the mailbox; reuse it if it already exists
    branch
      if the customer chose storage
        task CreateStorage
  task SendWelcome optional
    does: mail the customer their login details
  OPEN: does this workflow send the invoice, or billing?

  rollback
    undo whatever was created, newest first
```

## Example: precise
```
workflow AddMailbox
  input:  service_id: string, order: OrderData
  output: mailbox_id = CreateMailbox.id

  task CreateMailbox
    does:     get-or-create the mailbox
    external: mail provider, POST /mailboxes
    input:    service_id, domain = order.domain_name
    output:   id: string
    fail:     E210 on 409 or 5xx
  task WaitProvisioning optional
    wait:     until the provider reports the mailbox ready; poll every 5s, at most 2m
    input:    id = CreateMailbox.id
  task VerifyProvisioning
    input:    id = CreateMailbox.id
    fail:     E211 unless status == Ready

  rollback
    task FindMailbox
      input: service_id
    if FindMailbox.exists
      task DeleteMailbox
        input: service_id
    task ReleaseLock optional
```

## Structuring a file
- **Conventions first.** Start with a short list of what holds for every task, such as the parameters every task receives, what `parallel` means here, and where error codes are defined, so they are not repeated per task.
- **One workflow per phase.** When an operation runs in phases (for example preparation, feasibility, fulfillment), write one `workflow` per phase under its own heading, and state the phase order and the mapped rollbacks once in the file header.
- **Not active yet.** A workflow or phase that exists but is not wired in gets that in its heading, for example "(not mapped yet)", so readers don't take it for live behaviour.

## Next to the workflow (optional tables)
- Characteristics: type, required per operation, validation, default
- Error catalogue: code, condition, workflow, message
- Config keys with defaults
- Scenarios (Given/When/Then) for the happy path and every error; they become the unit, integration and end-to-end tests

## Diagrams
Claude can render the text as a Mermaid flowchart or a PlantUML activity diagram for readers who want a picture. The generated diagram is a view, not a source: change the text, then regenerate.

## Alternatives considered
- **Drawings** (Visio, draw.io, BPMN tools): slow to make and change, hard to diff and review, often out of date
- **PlantUML activity diagrams** ([syntax](https://plantuml.com/activity-diagram-beta)): also plain text (`:Create mailbox;`, `if (...) then (yes)`, `fork` / `fork again`, `partition`, notes) and renders a picture for free. It has no data flow, inputs/outputs or failure semantics beyond notes, so it suits as an output format, not as the design source
- **Mermaid flowcharts**: the same strengths and limits as PlantUML, with wider rendering support (GitHub, many wikis)
- **WDL pseudocode** (the first version of this draft): precise data flow, but reads as code and leaves no room for prose; few readers know WDL
- **Raw Conductor JSON, CNCF Serverless Workflow YAML**: precise but verbose to review, and generation would run in the wrong direction

## Lessons from trials
Writing existing Conductor workflows back into this format (three operations, each with three phases and up to two layers) showed:
- The format holds a real workflow at the contract level in roughly a third of the lines of the code, and reads top to bottom without a diagram
- Writing a workflow back from code is a cheap review: it brought out missing rollbacks, outputs that nothing reads, aggregation tasks whose result is ignored, placeholder values, misleading task names, and steps that differ between sibling workflows. Each became an `OPEN:` point
- A design written from code goes stale with the code. State the commit it was checked against in the header, and re-check claims about other workflows before repeating them
- `uses:`, `worker:`, a conventions block and a per-phase heading came back in every trial; they are now part of the format
- Inline conditions inside `parallel` (`if X` followed by a task) read better than `branch` blocks when each branch is a single task

## Caveats
- Mixed precision only works if `OPEN:` is used consistently; a vague prose line without it reads as a decision
- The text makes the flow clear, not the external systems: generating code still needs the real API description or sample responses
- `task` is a design term: one design task may become several workers, or a system task such as a switch

## Next step
Write one new workflow in this form before it is coded, once informally and once precisely, and judge how it reads for both developers and non-developers (the trials so far went from code to design). If it works, add a skill that turns a design into code (constants, data contract types, tests from the scenarios, workers and workflows, then rollbacks; build and test, never commit), a skill that interviews the user to fill the `OPEN:` points, and a way to render the diagram.
