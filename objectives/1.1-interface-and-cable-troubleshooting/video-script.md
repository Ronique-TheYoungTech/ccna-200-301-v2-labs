# Objective 1.1 — Video Demonstration Script

**Status:** 🟡 Exercise 1 segment written. Segments for later exercises will be added as those exercises are completed.

**Recording tool:** OBS Studio
**Source material:** Exercise 1 re-run, 2026-12-10 ([lab guide](lab-guide.md#exercise-1--interface-states), [CLI evidence](evidence/exercise-01-interface-states/cli-output.txt)). Every output line referenced below was observed in that run.

---

## Production setup (do this before recording)

### Readability: Packet Tracer text is too small for video

Packet Tracer's CLI font does not survive screen recording: at normal window sizes, viewers cannot read the console text, especially on phones. Fix this before recording:

1. **Increase Packet Tracer's font sizes.** Packet Tracer has font size settings under **Options → Preferences** (look for a Font tab). Raise the console/CLI size as far as it stays clean. Check what your version offers, and record the setting you used in the notes at the bottom of this file.
2. **Give the CLI window most of the screen.** Maximize the Switch1 device window when the CLI is the subject.
3. **Record at 1920×1080, and zoom in OBS.** Use two OBS scenes:
   - **Scene A, "Topology"**: the full Packet Tracer window.
   - **Scene B, "CLI close-up"**: the same capture, cropped (Alt-drag the source edges in OBS) to the lines currently on screen, then scaled up to fill the canvas.
   Switch to Scene B every time output is read aloud.
4. **Clear the screen between commands.** Press Enter a few times so the command you're discussing sits near the top of the cropped area.
5. **Keep the Windows taskbar clock visible** in Scene A. It does the same job as in the evidence screenshots: it shows when the work was done.
6. **Close or hide everything else:** browser tabs, chat windows, notifications. Turn on Windows Focus / Do Not Disturb.

### Before you hit record

- Open `resources/CCNA-1.1-Interface-Troubleshooting.pkt`.
- Confirm Fa0/1 is up and **both ends of the link are green** (wait about 30 seconds after loading for the switch port to go from amber to green).
- Open Switch1 → CLI and be at the `Switch1#` prompt.

---

## Exercise 1 segment — Interface States (target length: 6–8 min)

Format: **[SCENE]** · *on-screen action* · narration (said by you, in your own words. Rephrase freely, but keep the facts).

### 1. Opening (0:00–0:40)

**[SCENE A: Topology]**

> I'm Ronique Young, and this is Objective 1.1 of the new CCNA 200-301 version 2.0: diagnosing interface and cable issues. In this first exercise I'm going to show the difference between an interface that's been deliberately disabled and one that's actually broken, because they look similar at a glance and they're fixed in completely different ways.
>
> Everything here is in Cisco Packet Tracer, so it's a simulation, not physical hardware. I'll point out where Packet Tracer behaves differently from a real switch.

### 2. Topology (0:40–1:20)

**[SCENE A]** *Hover over the PC, the cable, then the switch.*

> The setup is simple on purpose: one PC, PC0, connected from its FastEthernet0 port to FastEthernet0/1 on Switch1, a Catalyst 2960-24TT, with a copper straight-through cable. A PC to a switch is a link between two different kinds of device, so straight-through is the correct cable.
>
> Notice the link lights. When this file first loaded, the switch end was amber, not green. That's spanning tree: the port is physically up, but it spends about 30 seconds listening and learning before it forwards traffic. Physically up and forwarding are not the same moment.

### 3. Baseline (1:20–2:30)

**[SCENE B: CLI close-up]**

*Type:* `show interface status`

> First, a baseline. You always want to know what "good" looks like before you break anything. `show interface status` gives me one line per port. Fa0/1 is **connected**, in VLAN 1. Every other port is notconnect, because nothing's plugged into them.

*Type:* `show interface fa0/1`

> Now the detailed view. Top line: **FastEthernet0/1 is up, line protocol is up**. Two states. The first is the physical layer and the second is the data link layer. Both up is healthy. Further down: **full duplex, 100 megabits**, and zero input errors, zero CRC, zero collisions. That's a clean interface.
>
> One Packet Tracer quirk: the status table says "auto, auto" for duplex and speed even while connected. A real switch would show what it negotiated, like "a-full" and "a-100". The detailed view confirms it's full duplex at 100.

### 4. Fault injection (2:30–3:40)

**[SCENE B]**

*Type:*
```text
configure terminal
interface fa0/1
shutdown
end
```

> Now I'm going to disable the port on purpose with the `shutdown` command.

*Pause on the syslog messages.*

> The switch logs two messages. The first is **LINK-5-CHANGED**: the interface changed state to **administratively down**. The second is **LINEPROTO-5-UPDOWN**: line protocol changed state to **down**. Again, two layers, reported separately.

**[SCENE A]** *Show the red link indicator.*

> And in the topology, the link has gone red.

### 5. Verification of the fault (3:40–4:40)

**[SCENE B]**

*Type:* `show interface status`

> Fa0/1 now shows **disabled**. Not notconnect, disabled. That word tells you somebody turned this port off.

*Type:* `show interface fa0/1`

> The detailed view says **administratively down, line protocol is down**, with **disabled** in brackets. This is the key point of the exercise. "Administratively down" means a configuration command did this. The cable is fine, the PC is fine, and the port hardware is fine. If you see this on the job, you don't go swapping cables. You go find out who shut it and why, and then you fix it with one command.

### 6. Administratively down vs. down/down (4:40–5:30)

**[SCENE B]** *(or a simple title card)*

> Compare that with an interface that shows **down, line protocol down**, without the word "administratively". That port is enabled, but there's no physical link. That's a Layer 1 problem: a damaged or badly terminated cable, a device on the other end that's off or unplugged, a bad NIC, or a bad switch port. You isolate it by swapping in known-good parts one at a time: cable, then device, then port.
>
> I haven't demonstrated down/down in this video. That's a separate exercise. Today is the administrative case only.

### 7. Recovery (5:30–6:20)

**[SCENE B]**

*Type:*
```text
configure terminal
interface fa0/1
no shutdown
end
```

> The fix is `no shutdown`.

*Pause on the syslog messages.*

> **LINK** changes state to **up** first, and then **LINEPROTO** changes state to **up**. The physical layer has to come up before the data link layer can.

**[SCENE A]** *Wait for amber → green at the switch end.*

> And the link goes green again, after that same spanning-tree delay at the switch end.

### 8. Post-recovery verification and the counter finding (6:20–7:30)

**[SCENE B]**

*Type:* `show interface status`, then `show interface fa0/1`, and press Space through `--More--`.

> Fa0/1 is back to **connected**, and up, line protocol up. Fixed and verified.
>
> One more thing, because it matters for the rest of this objective. Look at the counters: 956 packets in, 2357 out, 10 interface resets. Those are **exactly the same numbers** as my baseline from before the shutdown, about 30 minutes earlier in simulation time. On a real switch, the output count would keep climbing from spanning-tree traffic alone, and the shutdown would normally add to the interface resets. In this Packet Tracer lab, the counters didn't move.
>
> I also tried to clear the counters first. On a real 2960 that's `clear counters`, but in Packet Tracer, `clear ?` doesn't even offer it.
>
> That's important, because duplex mismatches, CRC errors and collisions are all diagnosed from these counters. Before I build those exercises in Packet Tracer, I need to test whether it simulates them at all.

### 9. Close (7:30–8:00)

**[SCENE A]**

> To sum up: administratively down means configuration, and the fix is `no shutdown`. Down/down means a physical-layer problem, and you isolate it with known-good parts. Read both states on the interface line, and always take a baseline before you change anything.
>
> All the commands, outputs and screenshots from this lab are in my GitHub repository, ccna-200-301-v2-labs. Next up: down/down and physical fault isolation.

---

## Optional segment: readability and CAINO (30–45 s)

Place it after section 9 or use it as a short standalone clip. Keep the wording factual: CAINO is in development, so present readability as a **design goal**, not a shipped feature.

> If you've ever tried to follow a Packet Tracer video and couldn't read the console, that's not your eyes. The CLI text is tiny on a recording, which is why I'm zooming in throughout. It's one of the things I'm designing into CAINO, the network simulator I'm building: a CLI that's readable on video and on a phone from the start.

---

## Recording notes

*(Fill in after recording.)*

| Item | Value |
|---|---|
| Recording date | |
| Packet Tracer version | |
| Packet Tracer font setting used | |
| OBS resolution / frame rate | |
| Final video length | |
| Published link | |
| Differences from script | Record any output that differed on camera. The recording wins over the script. |
