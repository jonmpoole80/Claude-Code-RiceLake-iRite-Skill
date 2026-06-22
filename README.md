# Claude Code — iRite Skill for Rice Lake 920i & 1280

A [Claude Code](https://claude.ai/code) custom **skill** that loads a complete reference for
**iRite**, Rice Lake Weighing Systems' proprietary programming language for its programmable
indicators — both the **920i** and the newer color-touchscreen **1280 Enterprise Series**. Once
installed, Claude Code becomes a fully language-aware assistant that can write, review, and debug
iRite programs — and will load the reference automatically whenever you work on `.src` / `.iri`
files, or on demand via `/irite`.

---

## What is iRite?

iRite is a Pascal/Ada-flavored, event-driven language built specifically for Rice Lake weight
indicators. Programs respond to hardware events — key presses, screen/widget touches, scale
readings crossing setpoints, serial port data, timer trips — while the indicator's firmware manages
the weigh loop and display in the background.

Source files are plain text (`.src` programs, `.iri` includes) and can be written in any editor.
On the **920i**, iRev compiles (`.src` → `.cod`) and downloads to the device; on the **1280**, you
build and load with **Revolution** or the **VS Code iRite extension** over serial, USB, or Ethernet.

---

## What This Skill Covers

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
- **1280 Enterprise Series additions** — color touchscreen widgets (`SetWidgetColor`, `SetLabelText`,
  `SetBargraphLevel`, `SetImageWidgetPath`, symbol widgets), charting (`ChartInit`/`ChartPlot`/`ChartRender`),
  networking & Wi-Fi (`GetMACAddress`), FTP server (`StartFTPServer`/`StopFTPServer`), email
  (`SendEmail`/`SendEmailFormat`), the device-targeted file API (`FileOpen`/`FileClose`/`FileDelete` over
  USB / micro SD / FTP), the `WidgetClicked` handler, and expanded capacities (up to 8 scales, 100 setpoints)
- All `SysCode` return values
- All built-in enum types (`Units`, `Mode`, `BatchStatus`, etc.)
- All event handlers (`ProgramStartup`, `SP_x_Trip`, `Timer_x_Trip`, `Port_x_CharReceived`, key handlers, etc.)
- A complete working example program

---

## Repository Layout

```
Claude-Code-RiceLake-iRite-Skill/
├── SKILL.md      -- skill manifest (YAML frontmatter + usage); what Claude Code loads
├── irite.md      -- the full iRite language reference
└── README.md     -- this file
```

---

## Installation

### Requirements
- [Claude Code](https://claude.ai/code) installed

### Option A — Clone directly into your skills folder (recommended)

Personal skills live in a per-user `skills` directory. The folder name becomes the skill name, so
clone the repo into a folder named `irite`.

**macOS / Linux:**
```bash
git clone https://github.com/jonmpoole80/Claude-Code-RiceLake-iRite-Skill.git ~/.claude/skills/irite
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/jonmpoole80/Claude-Code-RiceLake-iRite-Skill.git "$env:USERPROFILE\.claude\skills\irite"
```

### Option B — Download and copy

1. Download the repo (Code ▸ Download ZIP) and extract it.
2. Copy the extracted files into a folder named `irite` inside your skills directory so the layout is:
   - **macOS / Linux:** `~/.claude/skills/irite/SKILL.md`
   - **Windows:** `%USERPROFILE%\.claude\skills\irite\SKILL.md`

   `SKILL.md` and `irite.md` must sit together in that `irite` folder.

### Project-scoped install (optional)

To make the skill available to everyone working in a specific repo, place it under that project
instead and commit it:
```
<your-project>/.claude/skills/irite/
```

### Finishing up

Restart Claude Code (or start a new session). Confirm it loaded with `/skills` or just type `/irite`.

---

## Usage

The skill activates automatically when Claude Code detects you're working with iRite (for example,
editing `.src` / `.iri` files), or you can invoke it explicitly:

```
/irite

Write me a handler that reads the gross weight from scale 1 and
prints it to serial port 2 every time the PRINT key is pressed.
```

Claude will produce correctly structured iRite code using the proper syntax, built-in functions,
and event-handler patterns for the target indicator (920i or 1280).

### Example output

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
- [iRite® Programming Language Programmer Manual (PN 67888)](https://www.ricelake.com/resources/manuals/irite-programmer-reference-manual/) — Rice Lake Weighing Systems (covers both 920i and 1280)
- [1280 Enterprise Series™ Color Touchscreen Indicator Technical Manual (PN 167659)](https://www.ricelake.com/resources/) — Rice Lake Weighing Systems
- [920i iRite Programming Reference](https://www.manualsdir.com/manuals/639145/rice-lake-irite-ide-920i-irite-programming-reference.html)

> Not affiliated with or endorsed by Rice Lake Weighing Systems. "iRite", "920i", and "iRev" are
> trademarks of their respective owner and are used here only to describe compatibility.

---

## License

MIT — free to use, share, and modify.
