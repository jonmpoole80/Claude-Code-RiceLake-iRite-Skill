# Claude Code — iRite Skill for Rice Lake 920i

A Claude Code custom skill that loads a complete reference for **iRite**, Rice Lake Weighing Systems' proprietary programming language for the 920i programmable indicator. Once installed, typing `/irite` in any Claude Code session gives you a fully language-aware assistant that can write, review, and debug iRite programs.

---

## What is iRite?

iRite is a Pascal/Ada-flavored event-driven language built specifically for the Rice Lake 920i weight indicator. Programs respond to hardware events — key presses, scale readings crossing setpoints, serial port data, timer trips — while the indicator's firmware manages the weigh loop and display in the background.

Source files are plain text (`.src` extension) and can be written in any editor. iRev (Rice Lake's IDE) is only needed to compile and download to the device.

---

## What This Skill Covers

Loading `/irite` gives Claude knowledge of:

- Program structure and file layout (`.src`, `.iri` includes)
- All 34 reserved keywords
- Primitive and compound data types (`integer`, `real`, `string`, records, arrays, enumerations, databases)
- Operators and delimiters
- Control flow — `if/elsif/else`, `for` loops, `while` loops, `loop/exit`
- Subprograms — `procedure`, `function`, `handler`
- **String functions** — `Left$`, `Right$`, `Mid$`, `Len`, `Chr$`, `IntegerToString`, `RealToString`, and more
- **Math & bitwise** — `Sin`, `Cos`, `Sqrt`, `Log10`, `BitAnd`, `BitOr`, etc.
- **Scale API** — `GetGross`, `GetNet`, `AcquireTare`, `ClearTare`, accumulators
- **Display** — `DisplayStatus`, `PromptUser`, `GetEntry`
- **Serial I/O** — `Write`, `WriteLn`, streaming
- **Database operations** — `Add`, `Delete`, `FindFirst`, `Sort`, etc.
- **Timers** — up to 32 timers, `SetTimer`, `SetTimerMode`
- **Setpoints & batching** — `SetSPValue`, `EnableSP`, `StartBatch`, etc.
- **USB file I/O** — `USBFileOpen`, `USBFileClose`, `USBFileDelete`
- All `SysCode` return values
- All built-in enum types (`Units`, `Mode`, `BatchStatus`, etc.)
- All event handlers (`ProgramStartup`, `SP_x_Trip`, `Timer_x_Trip`, `Port_x_CharReceived`, key handlers, etc.)
- A complete working example program

---

## Installation

### Requirements
- [Claude Code](https://claude.ai/code) installed

### Steps

1. **Copy `irite.md` to your Claude Code global commands folder:**

   **Windows:**
   ```
   %USERPROFILE%\.claude\commands\
   ```
   Full path example: `C:\Users\YourName\.claude\commands\irite.md`

   **macOS / Linux:**
   ```
   ~/.claude/commands/
   ```

   Create the `commands` folder if it doesn't exist.

2. **Restart Claude Code** (or start a new session).

3. **Use the skill** by typing `/irite` at the start of any conversation:
   ```
   /irite
   ```
   Claude will confirm the reference is loaded and you're ready to write iRite code.

---

## Usage

```
/irite

Write me a handler that reads the gross weight from scale 1 and 
prints it to serial port 2 every time the PRINT key is pressed.
```

Claude will produce correctly structured iRite code using the proper syntax, built-in functions, and event handler patterns for the 920i.

---

## Example Output

```
handler PrintKeyPressed;
var
  rGross   : real;
  scResult : SysCode;
begin
  scResult := GetGross(1, Primary, rGross);
  if scResult = SysOK then
    WriteLn(2, "Gross: ", RealToString(rGross, 8, 3), " kg");
  end if;
end PrintKeyPressed;
```

---

## Source

Language reference compiled from:
- [iRite® Programming Language Programmer Manual (PN 67888)](https://www.ricelake.com/resources/manuals/irite-programmer-reference-manual/) — Rice Lake Weighing Systems
- [920i iRite Programming Reference](https://www.manualsdir.com/manuals/639145/rice-lake-irite-ide-920i-irite-programming-reference.html)

---

## License

MIT — free to use, share, and modify.
