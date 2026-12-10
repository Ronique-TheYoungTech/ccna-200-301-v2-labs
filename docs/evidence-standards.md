# Evidence Standards

The value of this repository depends on a reviewer trusting that what is documented actually happened. These rules protect that.

## Evidence categories

Every exercise labels its content with one of these categories:

| Category | Meaning |
|---|---|
| **Executed** | A command that was actually typed on a device |
| **Observed** | Output that was actually displayed, reproduced as recorded |
| **Expected** | What correct output *should* look like, from documentation or theory — not seen in this lab |
| **Simulated** | A scenario performed in Packet Tracer (or another simulator) rather than on physical hardware |
| **Interpretation** | The engineer's analysis of what the output means |
| **Outstanding** | A test, capture, or verification that has not been done yet |

## Rules

1. **No fabrication.** Never invent screenshots, configurations, outputs, or test results. If something was not captured, say so.
2. **Simulated is not physical.** A Packet Tracer result demonstrates IOS behavior in the simulator. It is not evidence of physical cabling, optics, or hardware behavior, and is never described as such.
3. **Administrative faults are not physical faults.** A `shutdown` command produces an administratively down interface. It does not reproduce a cable, NIC, or port failure.
4. **Discussed is not performed.** Troubleshooting methods that were only discussed are listed as outstanding, not completed.
5. **Record the gap.** If a command was run but its output was not saved, the exercise says "output not recorded" rather than filling it in from memory or theory.
6. **Simulator limitations are documented.** When Packet Tracer rejects or behaves differently from real IOS, record what was typed, what happened, and the workaround used.
7. **Transcription is noted.** If output was transcribed by hand (rather than copied from the terminal) or line-wrapped for readability, say so.

## Storage

- Screenshots: `objectives/<objective>/evidence/exercise-NN-<name>/screenshots/`
- CLI captures: `objectives/<objective>/evidence/exercise-NN-<name>/*.txt`
- Screenshots should show enough context (device name, prompt, and where possible the system clock) to show when and where the work was done.

## Review checklist

Before committing an exercise:

- [ ] Every output block is labeled observed or expected
- [ ] Nothing describes an untested scenario as tested
- [ ] Simulator limitations are noted
- [ ] Outstanding items are listed in the exercise and in `PROGRESS.md`
