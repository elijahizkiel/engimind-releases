# EngiMind architecture

EngiMind runs as a local command-line application. A project combines a directory of engineering files with records in a SQLite database. Local commands can run independently of model services. The user selects a remote provider when requesting model assistance.

## Components and trust boundaries

```mermaid
flowchart TD
    User[Engineer] --> CLI[CLI]
    User --> Host[Application host]
    CLI --> Records[Projects and approved specifications]
    CLI --> Plan[Simulation coordinator]
    CLI --> Host
    CLI --> Report[Verification and reporting]
    Plan --> Solver[Local ngspice process]
    Host --> Policy[Tool policy and approval journal]
    Policy --> MCP[Local MCP servers]
    MCP --> CAD[FreeCAD and KiCad]
    Plan --> DB[(SQLite)]
    Records --> DB
    Policy --> DB
    CAD --> Files[Workspace artifacts]
    Solver --> Files
    DB --> Report
    Files --> Report
    CLI -->|Optional review| Roles[Role runner]
    Roles --> Gateway[Provider gateway]
    Gateway <-->|Selected model| Cloud[Gemini, Groq or OpenRouter]
    Gateway -. Tool proposal .-> Host
```

The arrows distinguish requests from evidence. A model can propose an operation. The host determines whether that operation can run. The verification layer reads stored evidence and computes the engineering verdict locally.

| Component | Responsibility | Output |
|---|---|---|
| Project and specification records | Associate requirements with a revision, units, targets and tolerances | Approved specification snapshot |
| Planning and roles | Assemble task context, check dependencies and prepare work for review | Proposed tasks or a simulation plan |
| Provider gateway | Translate requests, apply deadlines and normalize responses | Text, structured proposals and available token counts |
| Tool host | Discover allowed operations, validate arguments and enforce the review decision | One invocation and an audit record |
| Engineering adapters | Run supported operations against project files | Measurements, rule checks, manifests and generated files |
| Verification | Check evidence identity, units and acceptance criteria | Requirement verdicts and a report |

## Two execution paths

**Electrical simulation.** The coordinator reads the approved specification and records a fingerprint of the proposed run and its input files. The operator approves a specific electrical run. The solver checks that the inputs still match, executes ngspice and retains the deck and logs. Reporting can later reconstruct the decision without repeating the simulation.

**Model-assisted tool use.** A host application can expose a catalog of discovered Model Context Protocol (MCP) tools. The adapter accepts a single proposed call. The host checks its identity, schema, role and file arguments. Before execution, it checks the current tool definition and input hashes again. Where approval is required, the decision applies to that invocation only. Sending the result back for a model summary requires a separate decision.

## Where data goes

- **SQLite** stores projects, specifications, requirements, tasks, runs, review metadata and invocation history. The database can refer to files outside the database itself.
- **The workspace** contains engineering inputs and retained evidence. Preserve the workspace and database together when backing up a project. A changed evidence file can invalidate a previous check.
- **Remote model services** receive the context for requested operations. Simulation review can send stored inputs, outputs and status for a coordinator and its children. OpenRouter may route data to an upstream service. Review confidentiality requirements before enabling a provider.

## Platform boundaries

The downloadable command-line application includes its Python runtime. External CAD and solver programs have separate installation and compatibility requirements. Native CAD publication uses POSIX directory locking. FreeCAD workers in the packaged build require a compatible Python 3.12 interpreter. Mechanical simulation planning can record blocked work while integrated structural solver execution remains unavailable.

Continue with the [design decisions and verification example](DESIGN.md).
