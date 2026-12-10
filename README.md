# CCNA 200-301 v2.0 Labs

Hands-on networking labs, troubleshooting exercises, configurations, verification evidence, and technical demonstrations mapped to the Cisco CCNA 200-301 v2.0 exam objectives.

**Author:** Ronique Young
**Exam:** Implementing and Administering Cisco Solutions (200-301 CCNA) v2.0
**Status:** In progress — Objective 1.1, Exercise 1 complete

---

## Purpose

This repository is an engineering portfolio, not a collection of study notes. Each CCNA v2.0 objective is worked through as a practical lab: build the environment, inject or observe a fault, diagnose it, correct it, verify the correction, and document the result so another network engineer can review and reproduce it.

The goal is to prepare for the CCNA while building real entry-level network engineering capability:

- Build network environments
- Configure network infrastructure
- Diagnose faults and troubleshoot systematically
- Verify corrective actions
- Document engineering decisions
- Explain and defend the technical work

## Evidence integrity

Every exercise separates **commands executed**, **output observed**, **expected output**, **simulated scenarios**, **interpretation**, and **outstanding tests**. Nothing is documented as completed unless it was actually performed. Work done in a simulator (Cisco Packet Tracer) is labeled as simulated, and simulator limitations are recorded where they differ from real IOS. See [docs/evidence-standards.md](docs/evidence-standards.md).

## Progress

See [PROGRESS.md](PROGRESS.md) for the full tracker.

| Domain | Objective | Status |
|---|---|---|
| 1.0 Network Infrastructure and Connectivity | [1.1 Diagnose interface and cable (copper and fiber) issues](objectives/1.1-interface-and-cable-troubleshooting/) | 🟡 In progress — 1 exercise complete |
| | [1.2 Describe hypervisors, virtual machines, and containers](objectives/1.2-hypervisors-vms-containers/) | ⚪ Not started (placeholder) |
| | 1.3 – 1.7 | ⚪ Not started |
| 2.0 Switching and Network Access | 2.1 – 2.5 | ⚪ Not started |
| 3.0 IP Routing | 3.1 – 3.4 | ⚪ Not started |
| 4.0 Network Services and Security | 4.1 – 4.7 | ⚪ Not started |
| 5.0 AI, and Network Operations and Management | 5.1 – 5.6 | ⚪ Not started |

## Repository layout

```text
ccna-200-301-v2-labs/
├── README.md
├── PROGRESS.md                     # Objective and exercise tracker
├── docs/
│   ├── lab-standards.md            # How each objective/lab is structured
│   └── evidence-standards.md       # What counts as evidence and how it is labeled
└── objectives/
    ├── 1.1-interface-and-cable-troubleshooting/
    │   ├── README.md               # Objective overview and exercise index
    │   ├── lab-guide.md            # Lab instructions, exercise by exercise
    │   ├── troubleshooting-notes.md
    │   ├── incident-report.md      # Final lab report (written when objective completes)
    │   ├── video-script.md         # Demonstration script (written when objective completes)
    │   ├── configurations/         # Commands and configs applied
    │   ├── evidence/               # CLI captures and screenshots, per exercise
    │   └── resources/
    └── 1.2-hypervisors-vms-containers/
        └── README.md               # Placeholder
```

## Lab environment

| Component | Detail |
|---|---|
| Simulator | Cisco Packet Tracer |
| Host OS | Windows |
| Linux tooling | Ubuntu via WSL2 (available for later exercises) |
| Devices used so far | Cisco 2960 switch, one PC |

## Scope

This repository covers the CCNA 200-301 v2.0 curriculum only. It is intentionally separate from the APEX Lab Ladder (`netlab-core`), which is an independent engineering development program.

## How this repo is maintained

Lab work is performed by Ronique Young. Documentation is drafted with AI assistance (Claude) from the actual commands, outputs, and notes recorded during each session, and is reviewed against the evidence before being committed. Commits made with AI assistance carry a `Co-Authored-By` trailer.
