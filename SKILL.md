---
name: irite
description: iRite language reference for the Rice Lake 920i and 1280 Enterprise Series programmable weight indicators. Use when writing, reviewing, or debugging iRite programs (.src program files or .iri includes) — the Pascal/Ada-flavored, event-driven language for scale reads, tares, setpoints, batching, timers, serial I/O, stored databases, display/touchscreen widgets, charts, networking, FTP, email, and SD/USB file access on Rice Lake 920i and 1280 indicators.
---

# iRite — Rice Lake 920i & 1280 Enterprise Series

This skill loads a complete reference for **iRite**, Rice Lake Weighing Systems' proprietary
programming language for its programmable indicators. Use it to write, review, and debug iRite
programs for both the **920i** and its newer color-touchscreen successor, the **1280 Enterprise
Series**.

## How to use

Read the bundled reference [`irite.md`](./irite.md) for the full language specification before
writing or reviewing iRite code. Lines marked `> **1280:**` in that file call out behavior and
APIs specific to the 1280. It covers:

- Program structure, file layout (`.src` / `.iri`), includes, comments
- The 34 reserved keywords, primitive and compound types (records, arrays, enums, stored databases),
  plus 1280-specific types (`FileDevice`, `BooleanType`, larger arrays, 6 option slots)
- Operators, control flow (`if/elsif/else`, `for`, `while`, `loop/exit`)
- Subprograms — `procedure`, `function`, `handler` — and `var` (by-reference) parameters
- Built-in libraries: string, math/bitwise, Scale API, display, serial I/O, database ops, timers,
  setpoints & batching, USB file I/O
- **1280 additions:** color touchscreen widgets and charts, networking/Wi-Fi, FTP server, email,
  and the device-targeted `File*` API (USB / micro SD / FTP)
- Built-in enum types, all `SysCode` return values, and every event handler
- A complete worked example (batch fill logger)

## Targeting the right indicator

- Confirm which indicator the program is for (920i vs 1280) — the core language is shared, but the
  1280 adds touchscreen widgets, networking, and the multi-device file system.
- 1280-only APIs (e.g. `SetWidgetColor`, `Chart*`, `StartFTPServer`, `SendEmail`, `FileOpen`) will
  not compile on a 920i; don't use them unless the target is a 1280.
- **Build/load tooling differs:** 920i uses iRev; the 1280 uses Revolution or the VS Code iRite
  extension.

## Conventions to follow when generating iRite code

- Statements end with `;`; comments start with `--`; identifiers are case-insensitive.
- `real` literals need both sides of the decimal (`3.14`, `0.5`).
- Scale/display/database/IO calls return a `SysCode` — always check the result against `SysOK`.
- Respond to hardware via event handlers (`ProgramStartup`, `PrintKeyPressed`, `SP_x_Trip`,
  `Timer_x_Trip`, `Port_x_CharReceived`, etc.) rather than polling loops.
- Never write an unbounded `loop` without a reachable `exit` — infinite loops block all queued events.
