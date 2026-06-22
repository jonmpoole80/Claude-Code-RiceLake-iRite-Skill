---
name: irite
description: iRite language reference for the Rice Lake 920i programmable weight indicator. Use when writing, reviewing, or debugging iRite programs (.src program files or .iri includes) — the Pascal/Ada-flavored, event-driven language for scale reads, tares, setpoints, batching, timers, serial I/O, stored databases, and front-panel display logic on Rice Lake 920i indicators.
---

# iRite — Rice Lake 920i

This skill loads a complete reference for **iRite**, Rice Lake Weighing Systems' proprietary
programming language for the 920i programmable indicator. Use it to write, review, and debug
iRite programs.

## How to use

Read the bundled reference [`irite.md`](./irite.md) for the full language specification before
writing or reviewing iRite code. It covers:

- Program structure, file layout (`.src` / `.iri`), includes, comments
- The 34 reserved keywords, primitive and compound types (records, arrays, enums, stored databases)
- Operators, control flow (`if/elsif/else`, `for`, `while`, `loop/exit`)
- Subprograms — `procedure`, `function`, `handler` — and `var` (by-reference) parameters
- Built-in libraries: string, math/bitwise, Scale API, display, serial I/O, database ops, timers,
  setpoints & batching, USB file I/O
- Built-in enum types, all `SysCode` return values, and every event handler
- A complete worked example (batch fill logger)

## Conventions to follow when generating iRite code

- Statements end with `;`; comments start with `--`; identifiers are case-insensitive.
- `real` literals need both sides of the decimal (`3.14`, `0.5`).
- Scale/display/database/IO calls return a `SysCode` — always check the result against `SysOK`.
- Respond to hardware via event handlers (`ProgramStartup`, `PrintKeyPressed`, `SP_x_Trip`,
  `Timer_x_Trip`, `Port_x_CharReceived`, etc.) rather than polling loops.
- Never write an unbounded `loop` without a reachable `exit` — infinite loops block all queued events.
