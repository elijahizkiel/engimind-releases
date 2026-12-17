# Engineering workflow design

EngiMind separates three decisions. The engineer defines what must be true, approves the operation that can measure it, and reviews the resulting evidence. Keeping these decisions separate makes it possible to explain a verdict after the original process has exited.

## Worked example — voltage divider

Suppose a design must produce **2.50 V ± 0.01 V** from a 5 V supply. A simulation of two equal resistors should produce a midpoint of 2.50 V.

| Stage | What the engineer reviews | What EngiMind checks |
|---|---|---|
| Specify | The voltage target, tolerance and operating condition | The requirement belongs to the selected specification |
| Plan | The circuit deck, measurement and solver inputs | The plan refers to the approved revision and recorded source hashes |
| Approve | The proposed electrical run | The supplied approval matches that run and the reviewed inputs are unchanged |
| Execute | Solver completion, measured voltage and retained files | The measurement is finite and the run records the expected evidence |
| Verify | The measurement against the approved interval | The units and requirement match, the evidence hashes still agree and the value is in range |

The acceptable interval is **2.49 V through 2.51 V**, inclusive. A valid 2.50 V result passes. With a 1 kΩ upper resistor and a 2 kΩ lower resistor, a new run produces about 3.33 V and fails. If the input file changes after approval, review a new plan before executing it. A changed or missing log prevents the report from treating the earlier measurement as verified.

## Interpreting a requirement

The report combines the selected checks in the following order.

| Verdict | Meaning | Next step |
|---|---|---|
| FAIL | At least one check failed | Investigate that finding and revise the design or requirement through review |
| PASS | Every selected check passed | Review whether the selected checks cover the intended operating conditions |
| PARTIAL | At least one check passed and other checks remain unresolved | Complete the remaining checks |
| INCONCLUSIVE | Evidence is insufficient or inconsistent and no check passed or failed | Recover the original evidence or repeat the measurement |
| NOT_TESTED | No selected check established a result | Select relevant evidence or plan a test |

An exported file alone establishes that an artifact exists. A claim about clearance, voltage or electrical rules needs a corresponding check. Optional AI commentary is stored separately and cannot change the verdict.

## Why approvals expire

A proposed tool call refers to a specific tool definition, role, arguments and reviewed inputs. Rechecking those bindings helps prevent a file edit or tool update from silently changing the approved operation. The host consumes a decision once. If an operation is interrupted, inspect the recorded state and any partial outputs before authorizing another attempt.

## Mechanical fit and its limits

The supported board-to-enclosure check starts from a reviewed interface revision. It connects the selected board, mounting holes and placement assumptions to a generated assembly. The evidence can establish alignment and clearance for that revision.

The current board profile requires one rectangular outline, no vias and one to sixteen distinct round non-plated mounting holes. Unsupported profiles need another review method. A passing fit check provides no evidence of thermal performance, mechanical strength or manufacturing readiness.

See the [architecture overview](ARCHITECTURE.md) for component boundaries and storage.
