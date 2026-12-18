# How to report an issue or request a feature

Use [GitHub Issues](https://github.com/elijahizkiel/engimind-releases/issues/new/choose) for public reports. This distribution repository accepts issues only. Pull requests are closed. Do not attach patches or copies of the application.

**Suspect a vulnerability?** Stop here and use the [private reporting instructions](../SECURITY.md). Never include API keys, project databases, private schematics or customer information in an issue.

## Submit a report

1. Search [existing issues](https://github.com/elijahizkiel/engimind-releases/issues?q=is%3Aissue) for the same request, including closed issues.
2. Choose **Feature request** or **Bug report**. Use one issue per problem.
3. Provide the build number from [Releases](https://github.com/elijahizkiel/engimind-releases/releases) and the download filename when relevant. Use a small synthetic example.
4. Preview your report, remove identifying details and submit. Add follow-up findings to the same issue.

## Feature request format

Describe the task, who needs it, the current workaround and its cost. Specify the behavior you want and an observable way to confirm it works.

**Example title** — Export a filtered verification checklist as CSV

**Problem** — A reviewer copies failed checks into a spreadsheet by hand before each design review.

**Proposed behavior** — Let the reviewer export only failed checks, with requirement ID, verdict and evidence filename.

**Acceptance check** — Given a report containing two failures and one pass, the export contains two data rows. The stored report remains unchanged.

## Bug report format

Include the platform and CPU, build, installation method, relevant external tool versions, numbered reproduction steps, expected result and actual result. Include the exit status and a short redacted error message if available. State whether the failure repeats in a new project.

**Example title** — A newly created project is missing from the project list

**Example steps** — Create a disposable workspace, register a project named Example, then run `engimind project list` under the same user with the same database. State what appeared and whether the command returned an error. This example illustrates the format and does not describe a confirmed bug.
