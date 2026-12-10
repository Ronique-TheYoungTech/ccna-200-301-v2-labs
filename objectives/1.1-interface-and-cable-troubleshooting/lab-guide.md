# Objective 1.1 — Lab Guide

Exercises are added here as they are performed. Evidence categories follow [docs/evidence-standards.md](../../docs/evidence-standards.md).

---

## Exercise 1 — Interface States

**Status:** ✅ Complete (simulated), with evidence captured in the 2026-12-10 re-run

### Objective

Show the difference between an operational interface and an administratively disabled one, by deliberately disabling a switch port, verifying its state, and restoring it.

### Topology

```text
+-------+  Fa0               Fa0/1  +---------------+
|  PC0  |---------------------------|  Switch (2960) |
+-------+  Copper straight-through  +---------------+
```

| Device | Interface | Connects to | Cable |
|---|---|---|---|
| PC0 | FastEthernet0 | Switch Fa0/1 | Copper straight-through |
| Switch (Cisco 2960) | FastEthernet0/1 | PC0 Fa0 | Copper straight-through |

**Observed (re-run, 2026-12-10):** topology screenshot [`ex01-01-topology-switch-port-amber.png`](evidence/exercise-01-interface-states/screenshots/ex01-01-topology-switch-port-amber.png) shows PC0 (PC-PT) linked to **Switch1, model 2960-24TT**, by a solid black line, which is consistent with copper straight-through. The PC end shows a green link indicator; the switch Fa0/1 end shows **amber**. In Packet Tracer, amber on a switch port typically means the link is physically up but spanning tree has not yet reached the forwarding state (listening/learning, about 30 s without PortFast). The screenshot does not include the Windows taskbar clock; the 19:24:30 shown is Packet Tracer's own clock and does not match the operator's local time, so it is not used as a timestamp.

**Observed (re-run, follow-up screenshot):** [`ex01-02-topology-link-converged-green.png`](evidence/exercise-01-interface-states/screenshots/ex01-02-topology-link-converged-green.png) shows **both ends green**. The Packet Tracer simulation timer advanced from 48:41:24 to 48:43:31 (about 2 min) between the two screenshots, which is consistent with the switch port completing STP listening/learning and moving to forwarding. Over the same interval the top-right Packet Tracer clock moved from 19:24:30 to 20:28:00, which confirms that clock is not a reliable timestamp. No OS clock is visible in this screenshot either.

A straight-through cable is the correct type for a host-to-switch link (unlike devices: the PC transmits on pins 1/2 and the switch receives on 1/2).

### Environment

| Item | Value |
|---|---|
| Platform | Cisco Packet Tracer — **simulated** |
| Switch model | Cisco 2960 |
| Host OS | Windows |
| Lab file | [`resources/CCNA-1.1-Interface-Troubleshooting.pkt`](resources/CCNA-1.1-Interface-Troubleshooting.pkt) |

The `.pkt` file is the Packet Tracer topology used for this objective. The interface state it was saved in (shut down or restored) has not been checked and is not documented here. Open it in Packet Tracer to reproduce the exercise.

### Procedure

#### Step 1 — Baseline (executed)

```text
enable
show interfaces status
show interfaces fastEthernet 0/1
show running-config
```

The interface-scoped form `show running-config interface fastEthernet 0/1` was attempted first and **rejected by Packet Tracer**. Full `show running-config` was used instead and the Fa0/1 section was inspected manually. *(See Limitations.)*

**Observed output (original session):** not recorded.

**Observed output (re-run, 2026-12-10, Windows clock 12:29 PM visible):** see [`cli-output.txt`](evidence/exercise-01-interface-states/cli-output.txt) sections R1–R3 and screenshots [`ex01-03`](evidence/exercise-01-interface-states/screenshots/ex01-03-baseline-show-interfaces-status.png) and [`ex01-04`](evidence/exercise-01-interface-states/screenshots/ex01-04-baseline-show-interfaces-fa01.png).

- **Configuration change:** at the start of the re-run the hostname was changed from `Switch` to `Switch1` (`hostname Switch1`). Earlier screenshots labeled "Switch1" show Packet Tracer's device display name, not the IOS hostname.
- `show interface status`: Fa0/1 `connected`, VLAN 1; all other ports `notconnect`.
- `show interfaces fa0/1`: `FastEthernet0/1 is up, line protocol is up (connected)`, **Full-duplex, 100Mb/s**, 0 input errors, 0 CRC, 0 collisions, 0 late collisions.
- Counters show **10 interface resets** with `Last clearing of "show interface" counters never`. *(Correction: this note originally attributed the 10 resets to the original session's shutdown/recovery. Step 5 showed that a full shutdown/recovery cycle leaves the count at 10, so that attribution is unsupported. The origin of the value is unknown and is most likely a static Packet Tracer value.)*

**Interpretation:** this is a clean baseline. The port is up/up at full duplex, 100 Mb/s, with no error or collision counters, which is the reference state for comparison with later duplex, error, and collision exercises.

**Limitation:** in Packet Tracer, `show interface status` displays `auto / auto` in the Duplex/Speed columns even while connected. Real IOS displays the negotiated result (for example `a-full` / `a-100`). The negotiated values were confirmed from `show interfaces fa0/1`.

#### Step 2 — Fault injection: administrative shutdown (executed)

```text
configure terminal
interface fastEthernet 0/1
shutdown
end
```

**Observed syslog output** (transcribed; line breaks added for readability):

```text
%LINK-5-CHANGED: Interface FastEthernet0/1,
changed state to administratively down

%LINEPROTO-5-UPDOWN: Line protocol on Interface
FastEthernet0/1, changed state to down
```

#### Step 3 — Verification of fault state (executed)

```text
show interfaces fa0/1
```

**Observed output** (first line of the command output; transcribed):

```text
FastEthernet0/1 is administratively down,
line protocol is down (disabled)
```

**Observed (re-run, 2026-12-10, OS clock 12:37–12:38 PM):** see `cli-output.txt` R5–R6 and screenshots [`ex01-06`](evidence/exercise-01-interface-states/screenshots/ex01-06-shutdown-syslog-and-status-disabled.png) and [`ex01-07`](evidence/exercise-01-interface-states/screenshots/ex01-07-shutdown-show-interfaces-admin-down.png).

- The syslog messages match the original session: `%LINK-5-CHANGED … administratively down`, then `%LINEPROTO-5-UPDOWN … down`.
- `show interface status`: Fa0/1 shows **`disabled`**.
- `show interface fa0/1`: `administratively down, line protocol is down (disabled)`.
- The topology shows a red link indicator at the PC0 end.

**Observations to verify:**
- **Counters appear static.** Packets input/output (956 / 2357) and `Last input 00:00:08, output 00:00:05` are identical to the baseline taken about 9 minutes earlier (sim timer 48:47 → 48:57). On a real switch, an up access port sends STP BPDUs every 2 s, so output packets would increase. This suggests Packet Tracer does not update these counters realistically, which matters for any later exercise that relies on error or collision counters.
- **Duplex/speed while shut down:** the output still shows `Full-duplex, 100Mb/s`. A real 2960 typically reports `Auto-duplex, Auto-speed` for an administratively down port, since no link is negotiated. This is likely a Packet Tracer display difference.
- The `interface resets` line is below the `--More--` prompt and has not yet been captured, so the reset delta from the baseline (10) is still outstanding.

#### Step 4 — Recovery (executed)

```text
configure terminal
interface fa0/1
no shutdown
end
```

**Observed syslog output** (transcribed; line breaks added for readability):

```text
%LINK-5-CHANGED: Interface FastEthernet0/1,
changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface
FastEthernet0/1, changed state to up
```

**Observed (re-run, 2026-12-10, OS clock 12:56 PM):** see `cli-output.txt` R7 and screenshot [`ex01-08`](evidence/exercise-01-interface-states/screenshots/ex01-08-recovery-syslog-and-status-connected.png). The syslog messages match the original session: `%LINK-5-CHANGED … up`, then `%LINEPROTO-5-UPDOWN … up`. The physical layer comes up before line protocol.

#### Step 5 — Post-recovery verification

**Original session:** not recorded.

**Re-run, 2026-12-10 (OS clock 12:56 PM):** see `cli-output.txt` R7–R8 and screenshots [`ex01-08`](evidence/exercise-01-interface-states/screenshots/ex01-08-recovery-syslog-and-status-connected.png) and [`ex01-09`](evidence/exercise-01-interface-states/screenshots/ex01-09-recovery-show-interfaces-up.png).

- `show interface status`: Fa0/1 shows **`connected`**, VLAN 1.
- `show interface fa0/1`: **`up, line protocol is up (connected)`**, Full-duplex, 100Mb/s.
- The PC0 end of the link is green. The switch end is hidden behind the CLI window in these screenshots.

**Post-recovery counters (re-run, OS clock 12:58 PM):** see `cli-output.txt` R9 and screenshot [`ex01-10`](evidence/exercise-01-interface-states/screenshots/ex01-10-recovery-counters-unchanged.png). The shutdown-state counters were not captured (they were below `--More--`), so the comparison spans the full shutdown + recovery cycle.

**Finding: interface counters do not update in this Packet Tracer lab.** After a full shutdown/recovery cycle and about 30 minutes of simulation time (sim timer 48:47 → 49:17), every counter is identical to the baseline: 956 packets input, 2357 output, 0 errors, **10 interface resets**, and `Last input 00:00:08, output 00:00:05`. On real IOS, an up access port continuously transmits STP BPDUs (so output packets increase), and a shutdown/no shutdown cycle normally increments interface resets.

**Implication for Objective 1.1:** duplex mismatch, CRC errors, collisions, and late collisions are diagnosed from these counters. Before those exercises are planned in Packet Tracer, a test is needed to establish whether Packet Tracer reflects them at all (for example, a deliberate duplex mismatch). If it does not, those exercises require a different platform (for example Cisco CML or physical hardware).

### Expected output (reference — not observed in this lab)

These are what the outstanding captures should show if repeated:

| Check | Expected when shut down | Expected after `no shutdown` |
|---|---|---|
| `show interfaces fa0/1` (first line) | `FastEthernet0/1 is administratively down, line protocol is down (disabled)` | `FastEthernet0/1 is up, line protocol is up (connected)` |
| `show interfaces status` — Status column for Fa0/1 | `disabled` | `connected` |

### Interpretation

- **Administratively down / down** means the port was deliberately disabled by configuration (`shutdown`). The switch does not attempt to bring up the physical link, so line protocol is also down. The `(disabled)` suffix confirms the cause is configuration, not a link fault.
- The syslog messages show the two layers changing separately: `%LINK` reports the physical interface state and `%LINEPROTO` reports the line protocol (data link) state. On shutdown, LINK reports *administratively down* first; on recovery, LINK comes up before LINEPROTO — the physical link must be established before line protocol can come up.
- **Fix for administratively down:** `no shutdown` on the interface. No cabling or hardware change is needed or indicated.
- The recovery messages show the link and line protocol returning to up, which is consistent with the cable, PC NIC, and switch port being functional in the simulation.

### What this exercise does **not** demonstrate

- It does **not** reproduce a physical fault. No cable was damaged, removed, or substituted, and no NIC or port failure was simulated.
- It does **not** test the **down/down** state (interface enabled, no physical link). The possible causes of down/down and the isolation method have been discussed (see [troubleshooting-notes.md](troubleshooting-notes.md)) but **not tested**.
- It is a Packet Tracer simulation; it is not evidence of behavior on physical hardware.

### Limitations

| Issue | Detail | Workaround |
|---|---|---|
| `show running-config interface fastEthernet 0/1` rejected | Packet Tracer did not accept the interface-scoped running-config command. This form is supported on real Cisco IOS. | Used `show running-config` and inspected Fa0/1 manually |
| `clear counters` unavailable | `clear ?` on the Packet Tracer 2960 lists aaa, access-list, arp-cache, cdp, ip, mac, mac-address-table, port-security and vtp, but no `counters` option. `clear counters` is standard on a real Catalyst 2960. Evidence: [`ex01-05`](evidence/exercise-01-interface-states/screenshots/ex01-05-pt-limitation-no-clear-counters.png), `cli-output.txt` R4. | Compare counters against the baseline instead (10 interface resets before fault injection) |
| `clear ?` rejected in global config mode | Expected IOS behavior, not a simulator limitation: `clear` is a privileged EXEC command (real IOS accepts it in config mode only with the `do` prefix) | Run from `Switch1#` |
| Output transcribed | Observed output above was transcribed from the session, not exported from the terminal | Capture terminal text and screenshots on the next run |

### Outstanding

- [x] Capture baseline output: `show interfaces status`, `show interfaces fa0/1` (re-run, 2026-12-10)
- [x] Capture `show interfaces status` while Fa0/1 is shut down (re-run)
- [x] Capture post-recovery `show interfaces fa0/1` and `show interfaces status` (re-run; counters section still outstanding)
- [x] Capture post-recovery `interface resets` counter (re-run; delta = 0, counters static)
- [x] Add Packet Tracer screenshots (ex01-01 to ex01-10) to [`evidence/exercise-01-interface-states/screenshots/`](evidence/exercise-01-interface-states/screenshots/)

Configuration applied: [`configurations/exercise-01-interface-states.txt`](configurations/exercise-01-interface-states.txt)
CLI evidence: [`evidence/exercise-01-interface-states/cli-output.txt`](evidence/exercise-01-interface-states/cli-output.txt)
