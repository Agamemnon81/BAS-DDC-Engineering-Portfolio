# PI Control: Integral Initialization and Windup Management

**Building Automation Systems (BAS) · Direct Digital Control (DDC) · HVAC Controls Engineering**

Michael Palmer | BAS/DDC Engineering Portfolio

## Engineering objective

A correctly tuned proportional-integral (PI) loop should drive a measured process variable toward its setpoint without excessive oscillation, overshoot, or unnecessary actuator movement. The startup value of the integral term also matters: an inappropriate command at equipment enable can produce a large step in valve position, damper position, or fan speed.

This article examines how integral initialization influences startup behavior, how the integral term evolves during normal operation, and how reset logic can prevent the accumulation of an unwanted correction while equipment is disabled. Alerton VisualLogic Function 51 serves as a concrete implementation example; the underlying concepts apply to other BAS platforms, although their parameter names, bias conventions and reset behavior may differ.

[Download the two-page printable Function 51 reference](./Alerton_Function_51_PI_STUP_Reference.pdf).

## 1. Closed-loop control architecture

A PI controller compares measured feedback to a setpoint and combines an immediate proportional correction with a correction accumulated over time. The equipment responds to the command, and the resulting measurement feeds back into the controller.

```mermaid
flowchart LR
    SP["Setpoint"] --> PI["PI controller"]
    PI --> L["Command limits<br/>and enable logic"]
    L --> A["Actuator or VFD"]
    A --> P["HVAC process"]
    P --> S["Sensor / feedback"]
    S --> PI
```

Typical controlled variables include space temperature, supply-air temperature, duct static pressure, airflow, and hydronic differential pressure.

## 2. Alerton VisualLogic Function 51

Function 51 uses the feedback-minus-setpoint error convention and a fixed 50-point output bias. The following equations describe its proportional contribution and unconstrained output:

$$
e = FB - SP
$$

$$
P = K_p e
$$

$$
u_{raw} = 50 + P + I
$$

| Input | Meaning | Engineering effect |
|---|---|---|
| FB | Feedback | Measured process variable |
| SP | Setpoint | Desired process variable |
| Kp | Proportional gain | Immediate correction per unit of error |
| Ki | Integral gain | Accumulated correction per minute per unit of error |
| IMX / IMAX | Maximum integral change | Limits the integral rate per minute |
| STUP | Integral startup | Seeds or resets the integral correction |
| ILMT | Integral limit | Bounds accumulated integral correction to ±ILMT |

During normal operation, the documented integral update occurs once per second. A useful equivalent representation for fixed tuning parameters is:

$$
\Delta I = \operatorname{clip}(K_i e / 60,\;-IMX/60,\;IMX/60)
$$

$$
I_{new} = \operatorname{clip}(I_{prev} + \Delta I,\;-ILMT,\;ILMT)
$$

Here, `clip(x, lower, upper)` limits a value to the given range. This describes the accumulation and limiting behavior; it is not a claim about every controller's internal implementation or numeric precision. Actual equipment commands can also be affected by output limiting, reversal, scaling, enable logic and interlocks.

## 3. Understanding integral startup (STUP)

STUP determines the starting value of the stored integral term. It does not change Kp, Ki, or the integral rate limit, and it is not an additional term added on every DDC scan.

At initialization, Function 51 seeds the previous integral value with STUP. When Ki is zero, the integral term is set to STUP. Under the zero-proportional-contribution assumption (feedback equals setpoint, or Kp = 0):

$$
u_{initial} = 50 + STUP
$$

For a normal 0–100% command, the target startup value can be calculated as:

$$
STUP = u_{target} - 50
$$

If the downstream command is reversed using `100 - normal output`:

$$
STUP = 50 - u_{target}
$$

| STUP | Normal output | Reversed output |
|---:|---:|---:|
| −50 | 0% | 100% |
| −30 | 20% | 80% |
| 0 | 50% | 50% |
| +1 | 51% | 49% |
| +30 | 80% | 20% |
| +50 | 100% | 0% |

Assumptions: zero proportional contribution, integral limits compatible with STUP, and a 0–100% command range. Under nonzero startup error, the proportional term must also be accounted for.

![Four calculated startup command bars showing 12%, 37%, 62% and 87% for STUP values −50, −25, 0 and +25 at 1°F of cooling error and Kp of 12.](./assets/startup_command_comparison.png)

The comparison isolates the effect of STUP while keeping the proportional contribution constant at 12 percentage points. A negative STUP offsets the fixed 50-point bias and reduces the normal-action startup command. For a reversed output, the relationship is opposite.

## 4. Worked example: modulating cooling valve

Consider a generic direct-acting cooling valve application with the following illustrative settings:

| Parameter | Value |
|---|---:|
| Feedback (space temperature) | 75°F |
| Cooling setpoint | 72°F |
| Kp | 12 |
| Ki | 1 |
| IMX | 3 |
| STUP | 1 |
| ILMT | 50 |

The initial error is +3°F, giving a proportional correction of 36 points. Before further integral accumulation, the nominal command is:

$$
u_{initial} = 50 + (12 \times 3) + 1 = 87\%
$$

If feedback remains at 75°F, the integral term increases by 3 points per minute, which equals IMX in this example.

| Elapsed time | Integral correction | Raw command |
|---|---:|---:|
| Startup (seeded) | 1 | 87% |
| 1 minute | 4 | 90% |
| 2 minutes | 7 | 93% |
| 3 minutes | 10 | 96% |
| 4 minutes | 13 | 99% |

![Illustrative trend showing integral value increasing from 1 to 13 and raw command from 87% to 99% over four minutes, while STUP remains fixed at 1.](./assets/integral_accumulation.png)

The constant-error assumption isolates the controller math; it is not a measured equipment response. A real cooling valve should change feedback, which changes both P and the integral rate. The controller may also perform its first update immediately. The actual command must be limited and interpreted according to the configured output range.

When feedback reaches setpoint, proportional error becomes zero and integration stops. The integral correction generally retains its accumulated value. This allows the controller to maintain a nonzero valve command even at zero error when the process requires it.

## 5. Reset behavior and integral windup

| Event | Integral reset to STUP in Function 51? |
|---|---|
| DDC initialization | Yes: previous integral seeded |
| Ki set to 0 | Yes: integral held at STUP |
| Normal running scan, Ki nonzero | No |
| Equipment enable or disable alone | No |
| Setpoint or occupancy change alone | No |
| Feedback reaches setpoint | No |

If a fan is disabled while a pressure loop continues to integrate, the error may persist even though the controller cannot influence the process. Upon re-enable, the accumulated correction can cause a large or sustained command. This is one form of integral windup.

A possible VisualLogic implementation is to switch Ki to zero while the equipment is disabled using Function 40, then restore the normal Ki when operation is allowed.

```mermaid
flowchart TD
    E{"Equipment enable<br/>and permissives satisfied?"}
    E -->|No| Z["Select Ki = 0<br/>I resets to STUP"]
    E -->|Yes| K["Select normal Ki<br/>Continue integration"]
    Z --> PI["Function 51 PI controller"]
    K --> PI
    PI --> G{"Output permitted?"}
    G -->|No| D["Sequence-defined disabled state"]
    G -->|Yes| L["Apply required limits,<br/>scaling and startup sequencing"]
    L --> O["Equipment command"]
```

This conceptual sequence is not production-ready DDC. The Ki reset is separate from equipment output authorization. Equipment safeties, interlocks, required minimums, and any startup ramps must follow the approved sequence of operation.

Resetting an integral value during operation can introduce a command step. For applications requiring smooth transitions, consider platform-supported tracking, anti-windup, or bumpless-transfer strategies instead of indiscriminately resetting the loop.

## 6. Practical HVAC applications

These initial settings illustrate the zero-error calculation, not final commissioned values.

| Application | Assumed command action | Example STUP | Nominal zero-error startup |
|---|---|---:|---:|
| Cooling valve | Normal | −50 | 0% |
| Heating valve | Reversed | +50 | 0% |
| Duct static pressure fan | Reversed | +30 | 20% |

Verify the actual feedback orientation, actuator signal scaling, and equipment minimum before selecting STUP. A fan's acceptable initial command, for example, depends on its approved startup sequence and operating limits, not a universal 20% recommendation.

## 7. Commissioning and validation checklist

Use a simulator or an authorized controlled commissioning procedure before applying tuning changes to live equipment.

- [ ] Review the sequence of operation, controller documentation and equipment limits.
- [ ] Verify feedback calibration, engineering units, setpoint and direction of control.
- [ ] Confirm that rising error produces the intended heating, cooling or pressure response.
- [ ] Calculate the expected zero-error startup command from STUP.
- [ ] Check startup with realistic nonzero error; include the proportional term.
- [ ] Verify disabled and enabled states, including whether the integral term resets as intended.
- [ ] Trend feedback, setpoint, raw loop output (when available), final equipment command, and equipment status through startup and steady operation.
- [ ] Test recovery after command limits are reached; inspect for sustained saturation or delayed recovery from integral windup.
- [ ] Confirm stable behavior after approved setpoint and occupancy transitions.
- [ ] Record the final tuning parameters, observed response and any required sequence changes.

### Troubleshooting guide

| Symptom | Investigation |
|---|---|
| Large command immediately at startup | Check STUP, startup error, Kp and whether Ki actually reset. |
| Slow recovery after prolonged saturation | Check integral windup, ILMT, output limits and integration during equipment disable. |
| Hunting around setpoint | Review proportional gain, integral gain/rate limit, sensor noise, process delay and actuator travel time. |
| Output remains nonzero at setpoint | May be normal; retained integral correction can sustain the required load. |
| Changing STUP has no immediate effect | With nonzero Ki during normal operation, the accumulated correction persists until a reset. |
| Equipment responds opposite to intended demand | Verify error convention, output reversal, wiring and actuator direction. |

Use trends and change one tuning variable at a time where practical. Evaluate both startup and steady-state behavior rather than treating STUP as a general-purpose tuning gain.

## 8. Transferable engineering principles

This example demonstrates the difference between **initial conditions**, **response gains**, **integral rate limits**, and **output limits**. Function 51 has specific bias and reset conventions; other DDC platforms may use a different error sign, initialize the whole command rather than the integral term, or implement anti-windup and tracking differently.

The value of understanding PI control is the ability to translate a sequence of operation into a predictable control response and validate it during commissioning, regardless of the BAS platform.

## References and scope

- Alerton, *VisualLogic Programmers Guide* (updated December 2019), programming techniques and strategies, pp. 87–88; Function 51 PI Controller reference. [Publicly accessible guide copy](https://www.scribd.com/document/1051509992/VisualLogic-Programmers-Guide-Updated-12-2019).
- [Printable Function 51 / STUP reference sheet](./Alerton_Function_51_PI_STUP_Reference.pdf).

All calculations, diagrams and scenarios in this article are explanatory examples, not results from a specific field installation. No client, employer, site, network or device identifiers are included. Consult the appropriate controller documentation and approved sequence of operation before implementing or tuning a live system.
