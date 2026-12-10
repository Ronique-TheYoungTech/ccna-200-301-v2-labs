# Lab Standards

How every objective in this repository is structured and documented.

## Per-objective deliverables

Each objective folder (`objectives/<number>-<short-name>/`) builds toward:

| # | Deliverable | Location |
|---|---|---|
| 1 | Objective overview and learning outcomes | `README.md` |
| 2 | Practical lab instructions | `lab-guide.md` |
| 3 | Network topology and environment requirements | `lab-guide.md` (per exercise) |
| 4 | Configuration files and commands | `configurations/` |
| 5 | Troubleshooting scenarios | `lab-guide.md`, `troubleshooting-notes.md` |
| 6 | Verification procedures | `lab-guide.md` (per exercise) |
| 7 | Screenshots and supporting evidence | `evidence/exercise-NN-<name>/` |
| 8 | Technical explanations and findings | `troubleshooting-notes.md` |
| 9 | Final lab report | `incident-report.md` |
| 10 | Video demonstration | Linked from the objective README (published on YouTube) |

Deliverables are filled in as the work is actually performed. A file may exist as a placeholder, but it must say so.

## Exercise format

Each exercise in `lab-guide.md` uses these sections, in this order:

1. **Objective** — what the exercise demonstrates
2. **Topology** — devices, interfaces, cabling
3. **Environment** — simulator or hardware, software versions where known
4. **Procedure** — commands executed, in order
5. **Observed output** — only what was actually seen
6. **Expected output** — what a correct result should look like (clearly labeled as expected, not observed)
7. **Interpretation** — what the output means and why
8. **Limitations** — simulator differences, things not tested
9. **Outstanding** — tests or captures still to do

## Naming conventions

- Objective folders: `<objective-number>-<kebab-case-topic>` (e.g. `1.1-interface-and-cable-troubleshooting`)
- Evidence folders: `exercise-<two-digit-number>-<kebab-case-name>` (e.g. `exercise-01-interface-states`)
- Screenshots: `exNN-<step>-<what-it-shows>.png` (e.g. `ex01-03-fa01-admin-down.png`)
- CLI captures: plain `.txt`, one file per exercise or per major step

## Interface naming

Use the full interface name in prose the first time (`FastEthernet0/1`), abbreviations are fine afterward (`Fa0/1`). In command blocks, reproduce exactly what was typed.

## Separation from APEX

This repository is CCNA v2.0 only. APEX Lab Ladder work belongs in `netlab-core` and is not cross-posted here.
