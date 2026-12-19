# SANS Holiday Hack Challenge 2026 — Summary

SANS / Counter Hack's annual, free, beginner‑to‑expert Capture‑the‑Flag event wrapped in a festive multiplayer world. Players roam a snowy, browser‑based game map, meet elves and fellow hackers, interact with kiosks and terminals, and work through a series of objectives spanning web exploitation, reverse engineering, forensics, and puzzle‑solving.

![Castle Approach — the Holiday Hack 2026 game board](images/castle-approach.png)

## The Event

The 2026 Holiday Hack Challenge plays out as a seasonal MMO‑style lobby. The screenshot above shows the **Castle Approach** zone — a giant, jigsaw‑tiled Christmas tree flanked by candy‑cane arches and glowing lanterns, surrounded by other players' snow‑globe avatars (CyberKay, RunCyclAnon, edarbs23, and others). Interactive **kiosks** scattered across the map launch each challenge; a side rail provides the map, objectives/badges, chat, and hints.

Near the challenge kiosks you meet the event's cast — including recurring SANS character **Wunorse Openslae** (the pink‑suited elf) — gathered around the **SARIF** terminal:

![SARIF kiosk and characters](images/sarif-kiosk.png)

Progress is tracked through **17 objectives**, mixing light onboarding tasks with serious technical challenges. The write‑up below summarizes each.

## Objectives

| # | Objective | Theme / Skill |
|---|-----------|---------------|
| 1 | Holiday Hack Orientation (20) | Onboarding — movement, chat, kiosks, terminals |
| 2 | SQL Injection | Web exploitation |
| 3 | Holiday Hack Hero | Progress / achievement meta‑objective |
| 4 | Reversing Introduction | Intro reverse engineering |
| 5 | Buffer Overflow | Binary exploitation (memory corruption) |
| 6 | The Shared Responsibility Sorting Game | Cloud security concepts |
| 7 | Holiday Portal | Web / access challenge |
| 8 | 3D Jigsaw Pyramid | Client‑side game integrity |
| 9 | Santa's Game of Ice | Logic puzzle + web auth bug |
| 10 | CLI Whetstone | Command‑line fundamentals |
| 11 | Holiday Hack Z: Freezer Dream Tournament | Game reverse engineering |
| 12 | 5n4ck3y | Hardware / vending‑machine puzzle |
| 13 | Cold Trail | Forensics investigation |
| 14 | 3D Printer | USB forensics |
| 15 | DTMF | Audio forensics |
| 16 | Race Condition | TOCTOU exploitation |
| 17 | SARIF | Static‑analysis results review |

### 1. Holiday Hack Orientation (20)
The welcome tutorial. Teaches the basics of the game world — moving your avatar, opening chat, approaching kiosks, and using in‑game terminals — and awards the first 20 points for getting oriented.

### 2. SQL Injection
A web app accepts user‑controlled parameters in a request. The exploit path is a classic injection, but the highest‑value target is an **encoded field** (a value restricted to a tiny alphabet that the server decodes before use) — a filter‑bypass channel where a WAF never sees the quotes or `UNION` on the wire. Methodology: baseline each parameter, probe with a lone `'` and numeric perturbations, then escalate error‑based → boolean‑blind → `UNION` → time‑based.

### 3. Holiday Hack Hero
A meta/achievement objective that unlocks as you make progress through the other challenges — effectively a recognition of reaching "hero" status in the event.

### 4. Reversing Introduction
A gentle on‑ramp to reverse engineering: inspect a small binary, understand its control flow, and recover the condition (a password/key check) that unlocks the answer. Good practice with `strings`, a disassembler, and a debugger before the harder RE tasks.

### 5. Buffer Overflow
Classic memory‑corruption exploitation — supply input that overruns a buffer to redirect execution or clobber a critical variable. Teaches stack layout, overwriting a return address/flag, and controlling program flow.

### 6. The Shared Responsibility Sorting Game
A cloud‑security concept challenge framed as a sorting game: correctly divide duties between the **cloud provider** and the **customer** under the shared‑responsibility model (patching, data, identity, physical, network, etc.).

### 7. Holiday Portal
A web portal challenge centered on access and logic — working through authentication, authorization, or request‑flow weaknesses to reach a protected area or function.

### 8. 3D Jigsaw Pyramid
A timed 3D jigsaw/pyramid game. The result is **signed in the browser**, so the signing key ships with the page. Recovering it (bundle + source map) reveals the result is `HMAC‑SHA256("<level>:<elapsedMs>", KEY)`; you forge a winning result and submit it. The server enforces a plausibility floor (impossibly fast times are rejected as cheating), so the win is a *fast‑but‑plausible* forged time.

### 9. Santa's Game of Ice
A finite **Conway's Game of Life** puzzle (B3/S23) with a heavily obfuscated bundle. Two parts:
- **Relight the Toyshop** (training): place Winter Magic only in the allowed "reach" region (each placement forces a Frost Pulse) to leave exactly four lights inside the protected Glow and a fully *settled* board within the pulse deadline.
- **Clear the Toyshop Entrance**: an **authorization/integrity bug** — the server's "proof" token carries Gold/Silver efficiency authority but is bound only to assignment/fixture/rules/owner, not to the specific attempt, so a Gold proof can be recorded against a Silver attempt ("record Silver work as Gold").

### 10. CLI Whetstone
A command‑line "whetstone" to sharpen terminal skills — a series of shell tasks (navigation, pipes, filters, text processing) that reward fluency with standard Unix tooling.

### 11. Holiday Hack Z: Freezer Dream Tournament
A browser game built on the **Godot** engine. The real game pack is encrypted, but a deliberately **public helper pack** leaks the save‑file signing key. The `.hhz` save format is base64(`HHZ\x01` + version + length + zlib(JSON) + hex **HMAC‑SHA256**); with the key, you forge and sign a save in any winning state and load it.

### 12. 5n4ck3y
The returning SANS "5n4ck3y" (snack‑ey) puzzle — a vending/ticket‑machine style challenge that mixes light hardware/logic reasoning with codes to earn snacks (and points).

### 13. Cold Trail
A forensics investigation: follow a "cold trail" of evidence (logs, captures, or artifacts) to reconstruct what happened and recover the answer.

### 14. 3D Printer
A **USB packet‑capture** forensics task. Extract the USB payload (`usb.capdata`), decode it to **G‑code**, and plot the printer toolpath (drawing only the extruding moves) — the flag is literally drawn by the print.

### 15. DTMF
An **audio forensics** challenge. A recording hides **DTMF** (touch‑tone) digits, each a pair of low‑ and high‑group frequencies; decode the tone pairs via spectrogram or a Goertzel/FFT decoder (watching for tones buried in ambient noise) to recover a numeric code/PIN.

### 16. Race Condition
A **TOCTOU** (time‑of‑check / time‑of‑use) exploit against a `decrypt` program that writes a short‑lived `meta.txt` while showing "Decrypting…". Swapping that temp file during the window — reliably by freezing the process (`SIGSTOP`) or using an atomic rename — makes the program act on attacker‑controlled contents.

### 17. SARIF
A challenge at the SARIF kiosk centered on the **Static Analysis Results Interchange Format** — reading/triaging static‑analysis findings (the standardized JSON output of code scanners) to identify the real issue among the results.

## Techniques Recap

- **Client‑side secrets:** if the browser signs or validates, the key ships in the JavaScript or game pack — read bundles and source maps.
- **Forge, don't play:** once you understand a submission's shape and signature, replay or forge it instead of beating the game by hand.
- **Authorization vs. identity:** integrity bugs often come from a token that proves *authority* but isn't bound to the specific *target*.
- **Races/TOCTOU:** win deterministically by freezing the process or using atomic file replacement rather than racing the clock.
- **USB & audio forensics:** `tshark -e usb.capdata` → decode to G‑code or HID keystrokes; spectrogram/Goertzel for DTMF.

---

