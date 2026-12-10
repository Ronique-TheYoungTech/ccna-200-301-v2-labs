# Objective 1.1 — Troubleshooting Notes

Working technical notes for interface and cable troubleshooting. Sections are marked **tested** (backed by an exercise in this repo) or **discussed** (theory and method only — not yet tested here).

---

## Interface status pairs

`show interfaces` reports two states: the interface (physical layer) and line protocol (data link layer).

| Interface / Line protocol | Meaning | Typical cause | First action | Tested here? |
|---|---|---|---|---|
| up / up | Operational | — | — | Yes — after recovery (Exercise 1, syslog evidence) |
| administratively down / down | Port disabled by configuration | `shutdown` on the interface | `no shutdown` | **Yes — Exercise 1** |
| down / down | Port enabled, no physical link | Layer 1 problem (see below) | Check cabling and the far end | No — discussed only |

## Administratively down vs. down/down (tested: admin down only)

- **Administratively down/down** — the interface was deliberately disabled. This is a configuration state, not a fault in the cable or hardware. Confirmed in Exercise 1: `shutdown` produced `administratively down, line protocol is down (disabled)` and `no shutdown` restored up/up.
- **Down/down** — the interface is enabled but no physical link is established. This is a Layer 1 problem.

## Down/down — possible causes (discussed, not tested)

- Damaged Ethernet cable
- Improper cable termination
- Unpowered or disconnected peer device
- Disabled or defective workstation NIC
- Defective switch port

## Fault-isolation method (discussed, not tested)

Change one variable at a time, substituting a known-good component:

1. **Cable** — replace with a known-good cable. If the link comes up, the original cable is the fault.
2. **End device** — connect a known-good device to the same port and cable. If the link comes up, the original device or its NIC is the fault.
3. **Switch port** — move the known-good cable and device to a different port. If the link comes up there but not on the original, the original port is the fault.

Verify after each change with `show interfaces <int>` and `show interfaces status`.

> These isolation tests have **not** been performed in this lab yet. They are listed as outstanding in [PROGRESS.md](../../PROGRESS.md).

## Useful commands

| Command | Use |
|---|---|
| `show interfaces status` | One-line-per-port summary: status, VLAN, duplex, speed, type |
| `show interfaces <int>` | Full interface detail: states, duplex/speed, counters (errors, CRC, collisions) |
| `show running-config` | Confirm interface configuration (e.g. presence of `shutdown`) |
| `show running-config interface <int>` | Interface-scoped config — **not accepted by Packet Tracer** in Exercise 1; works on real IOS |
