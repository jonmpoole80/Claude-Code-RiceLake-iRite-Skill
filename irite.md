# iRite Language Reference — Rice Lake 920i

You are now loaded with full knowledge of iRite, Rice Lake Weighing Systems' proprietary programming language for the 920i programmable indicator. Use this reference to write, review, and debug iRite programs.

---

## What is iRite?

iRite is a Pascal/Ada-flavored language with BASIC-style string manipulation, purpose-built for the Rice Lake 920i weight indicator. Programs are event-driven: the indicator's firmware manages the weigh loop, display, and I/O while iRite handlers respond to events.

- Source files: `.src` (program), `.iri` (include/library)
- Include with: `#include "file.iri"` before the program declaration
- Comments: `--` to end of line
- Identifiers: case-insensitive, max 100 chars, start with letter or underscore
- Compiled by iRev into a `.cod` file, downloaded to the indicator over RS232

---

## Program Structure

```
#include "mylib.iri"   -- optional include files

program ProgramName;

-- Type declarations
type MyRec is record
  Field1 : string;
  Field2 : real;
end record;

-- Variable declarations
var
  iCount  : integer;
  rWeight : real;
  sLabel  : string;

-- Constants
MaxItems : constant integer := 100;
AppName  : constant string  := "My App";

-- Stored (persistent) database
stored database MyRec ProductDB;

-- Procedures and functions declared here

begin
  -- ProgramStartup code (runs at power-up or setup exit)
  DisplayStatus("Ready");
end ProgramName;
```

---

## Reserved Keywords (34)

`and` `array` `begin` `builtin` `constant` `database` `else` `elsif` `end` `exit` `for` `function` `handler` `if` `integer` `is` `loop` `mod` `not` `of` `or` `procedure` `program` `real` `record` `return` `step` `stored` `string` `then` `to` `type` `var` `while`

---

## Data Types

### Primitives
| Type | Description |
|------|-------------|
| `integer` | 32-bit signed whole number (0 to 2³¹–1). Silently truncates on overflow. |
| `real` | IEEE-754 double-precision float. Literals require both sides: `3.14`, `0.5` |
| `string` | Up to 1,000 characters. Concatenate with `+`. |

### Compound Types
```
-- Enumeration
type TrafficLight is (Red, Yellow, Green);

-- Record
type ProductRec is record
  Name   : string;
  Weight : real;
  Code   : integer;
end record;

-- Array (multi-dimensional)
type Grid is array [8, 8] of integer;
var aiRow : array [10] of integer;

-- Constant
Pi : constant real := 3.14159;

-- Stored database (persists across power cycles)
stored database ProductRec ProductDB;
```

---

## Operators

| Symbol | Use |
|--------|-----|
| `:=` | Assignment |
| `+` `-` `*` `/` | Arithmetic (also `+` for string concat) |
| `mod` | Integer modulus |
| `=` `<>` `<` `>` `<=` `>=` | Comparison |
| `and` `or` `not` | Boolean logic |
| `;` | Statement terminator |
| `:` | Type separator in declarations |
| `( )` | Grouping / function parameters |
| `[ ]` | Array subscript |
| `,` | Argument separator |

---

## Control Flow

### If / Elsif / Else
```
if rWeight > 100.0 then
  DisplayStatus("OVERLOAD");
elsif rWeight > 50.0 then
  DisplayStatus("Heavy");
else
  DisplayStatus("OK");
end if;
```

### For Loop (step optional, defaults to 1)
```
for iCount := 1 to 10
loop
  WriteLn(2, IntegerToString(iCount, 2));
end loop;

-- Decrement
for iCount := 10 to 0 step -1
loop
  sMsg := IntegerToString(iCount, 2);
end loop;
```

### While Loop
```
while iCount < 10
loop
  iCount := iCount + 1;
end loop;
```

### Unconditional Loop / Exit
```
loop
  if iDone = 1 then
    exit;
  end if;
end loop;
```

> **Warning:** Infinite loops block all queued events. Always ensure a reachable exit.

---

## Subprograms

### Procedure (no return value)
```
procedure PrintLabel(sText : string; iPort : integer);
begin
  WriteLn(iPort, sText);
end PrintLabel;
```

### Function (returns a value)
```
function CircleArea(rRadius : real) : real;
var
  rPi : real := 3.14159;
begin
  return rPi * rRadius * rRadius;
end CircleArea;
```

### Handler (triggered by system event)
```
handler ProgramStartup;
begin
  DisplayStatus("App started");
end ProgramStartup;
```

### Parameters
- Declared as `name : type`, separated by semicolons
- Pass by reference (out parameter): prefix with `var`
  ```
  procedure GetData(var rResult : real; var iCode : integer);
  ```

---

## String Functions

| Signature | Returns | Description |
|-----------|---------|-------------|
| `Asc(S)` | integer | ASCII value of first character. 0 for empty string. |
| `Chr$(I)` | string | One-character string for ASCII code I. |
| `Hex$(I)` | string | 8-character hex string of I. |
| `Oct$(I)` | string | 11-character octal string of I. |
| `LCase$(S)` | string | S converted to lowercase. |
| `UCase$(S)` | string | S converted to uppercase. |
| `Len(S)` | integer | Number of characters in S. |
| `Left$(S, I)` | string | Leftmost I characters of S. |
| `Right$(S, I)` | string | Rightmost I characters of S. |
| `Mid$(S, start, length)` | string | Substring of S from position start for length chars. |
| `Space$(N)` | integer | String of N space characters. |
| `IntegerToString(I, W)` | string | Integer as string, padded to width W (0–100). |
| `RealToString(R, W, P)` | string | Real as string, width W, P decimal places (0–20). |
| `StringToInteger(S)` | integer | Parse S as integer. Returns 0 on failure. |
| `StringToReal(S)` | real | Parse S as real. Returns 0.0 on failure. |

---

## Math & Bitwise Functions

| Signature | Returns | Description |
|-----------|---------|-------------|
| `Sin(x)` | real | Sine of x (radians). |
| `Cos(x)` | real | Cosine of x (radians). |
| `Tan(x)` | real | Tangent of x (radians). |
| `Sqrt(x)` | real | Square root of x. |
| `Log10(x)` | real | Base-10 logarithm of x. |
| `Sign(x)` | integer | –1 if x < 0, else 1. |
| `BitAnd(X, Y)` | integer | Bitwise AND. |
| `BitOr(X, Y)` | integer | Bitwise OR. |
| `BitXor(X, Y)` | integer | Bitwise XOR. |
| `BitNot(X)` | integer | Bitwise NOT (one's complement). |

---

## Scale API

Most functions take a scale number `S` (integer) and a `Units` value (Primary, Secondary, Tertiary). Functions return `SysCode` — always check against `SysOK`.

| Signature | Returns | Description |
|-----------|---------|-------------|
| `GetGross(S, U, var W)` | SysCode | Current gross weight → W. |
| `GetNet(S, U, var W)` | SysCode | Current net weight → W. |
| `AcquireTare(S, U, var T)` | SysCode | Acquires tare → T. |
| `ClearTare(S)` | SysCode | Removes tare from scale S. |
| `CurrentScale()` | integer | Currently selected scale number. |
| `GetAccum(S, U, var A)` | SysCode | Accumulated weight total → A. |
| `ClearAccum(S)` | SysCode | Clears accumulator for scale S. |
| `GetAccumCount(S, var C)` | SysCode | Number of accumulations → C. |
| `GetRawCount(S, var C)` | SysCode | Raw A/D load cell count → C. |
| `KeyPress(K)` | SysCode | Programmatically triggers key K. |
| `LockKey(K)` | SysCode | Disables front-panel key K. |
| `ProgramDelay(D)` | — | Pauses D × 0.01 seconds. 200 = 2 s. |

---

## Display Functions

| Signature | Returns | Description |
|-----------|---------|-------------|
| `DisplayStatus(msg)` | — | Shows msg in front-panel status area. |
| `PromptUser(msg)` | SysCode | Opens alpha-entry box with prompt msg. |
| `GetEntry(var S)` | SysCode | Retrieves what user typed into open prompt → S. |
| `ClosePrompt()` | SysCode | Closes the open prompt box. |
| `SelectScreen(N)` | SysCode | Switches display to configured screen N. |

---

## Serial I/O

Port numbers are integers (1, 2, …). `<arg-list>` accepts mixed strings, integers, and reals.

| Signature | Description |
|-----------|-------------|
| `Write(P, <arg-list>)` | Output to port P, no trailing CR/LF. |
| `WriteLn(P, <arg-list>)` | Output to port P with CR/LF. |
| `StartStreaming(P)` | Begin continuous data streaming on port P. |
| `StopStreaming(P)` | Stop streaming on port P. |

```
WriteLn(2, "Weight: ", rWeight, " kg");
```

---

## Database Operations

Declared as `stored database RecordType MyDB;`. Access fields directly on the database variable. All methods return `SysCode`.

| Method | Description |
|--------|-------------|
| `DB.Add` | Appends current field values as a new record. Invalidates sort. |
| `DB.Clear` | Removes all records. |
| `DB.Delete` | Deletes the current record. |
| `DB.Update` | Saves field changes to the current record. |
| `DB.GetFirst` | Moves cursor to first record. |
| `DB.GetLast` | Moves cursor to last record. |
| `DB.GetNext` | Advances cursor one record. |
| `DB.GetPrev` | Moves cursor back one record. |
| `DB.FindFirst(I)` | Finds first record where column I matches current field value. |
| `DB.FindLast(I)` | Finds last matching record for column I. |
| `DB.FindNext(I)` | Next matching record for column I. |
| `DB.FindPrev(I)` | Previous matching record for column I. |
| `DB.Sort(I)` | Sorts database by column I. |

```
ProductDB.Name   := sName;
ProductDB.Weight := rWeight;
scResult := ProductDB.Add;
```

---

## Timer Functions

Up to 32 timers. Timer trip fires the `Timer_x_Trip` handler.

| Signature | Returns | Description |
|-----------|---------|-------------|
| `SetTimer(T, D)` | SysCode | Sets timer T to fire after D intervals. |
| `SetTimerMode(T, M)` | SysCode | Mode: one-shot, continuous, or digital-output. |
| `SetTimerDigout(T, D)` | SysCode | Controls digital output on timer trip. |

---

## Setpoints & Batching

Up to 100 setpoints. Setpoint trip fires the `SP_x_Trip` handler.

| Signature | Returns | Description |
|-----------|---------|-------------|
| `GetSPValue(SP, var V)` | SysCode | Gets setpoint SP threshold → V. |
| `SetSPValue(SP, V)` | SysCode | Sets setpoint SP threshold to V. |
| `EnableSP(SP)` | SysCode | Activates setpoint SP. |
| `DisableSP(SP)` | SysCode | Deactivates setpoint SP. |
| `GetBatchStatus(var B)` | SysCode | Current batch state → B. |
| `StartBatch()` | SysCode | Begins batching sequence. |
| `StopBatch()` | SysCode | Stops current batch. |
| `PauseBatch()` | SysCode | Pauses current batch. |
| `ResetBatch()` | SysCode | Resets batch to starting state. |

---

## USB File I/O

One file open at a time. To overwrite: delete first, then open with `FileCreate`.

| Signature | Returns | Description |
|-----------|---------|-------------|
| `USBFileOpen(filename, mode)` | SysCode | Opens file. Modes: FileCreate, FileAppend, FileRead. |
| `USBFileClose()` | SysCode | Closes the open file. |
| `USBFileDelete(filename)` | SysCode | Deletes file from USB drive. |

---

## Built-in Enum Types

| Type | Values |
|------|--------|
| `Units` | Primary, Secondary, Tertiary |
| `Mode` | GrossMode, NetMode, TareMode |
| `TareType` | NoTare, PushButtonTare, KeyedTare |
| `BatchingMode` | Off, Auto, Manual |
| `BatchStatus` | BatchComplete, BatchStopped, BatchRunning, BatchPaused |
| `FileAccessMode` | FileCreate, FileAppend, FileRead |
| `PrintFormat` | GrossFmt, NetFmt, AuxFmt, TrWInFmt, TrRegFmt, TrWOutFmt, SPFmt, AccumFmt, AlertFmt |

---

## SysCode Return Values

`SysOK` — success. All others indicate a specific failure condition.

`SysLFTViolation` `SysOutOfRange` `SysPermissionDenied` `SysInvalidScale` `SysBatchRunning` `SysBatchNotRunning` `SysNoTare` `SysInvalidPort` `SysQFull` `SysInvalidUnits` `SysInvalidSetpoint` `SysInvalidRequest` `SysInvalidMode` `SysRequestFailed` `SysInvalidKey` `SysInvalidWidget` `SysInvalidState` `SysInvalidTimer` `SysNoSuchDatabase` `SysNoSuchRecord` `SysDatabaseFull` `SysNoSuchColumn` `SysInvalidCounter` `SysDeviceError` `SysInvalidChecksum` `SysNoFileSystemFound` `SysPortBusy` `SysFileNotFound` `SysDirectoryNotFound` `SysFileExists` `SysInvalidFileFormat` `SysBadFilename` `SysMediaChanged` `SysNoFileOpen` `SysEndOfFile`

---

## Event Handlers

Declare with `handler HandlerName;`. Control at runtime with `EnableHandler(name)` / `DisableHandler(name)`.

| Handler | Fires when… |
|---------|-------------|
| `ProgramStartup` | Power-up or exit from setup mode |
| `KeyPressed` | Any front-panel key pressed |
| `NumericKeyPressed` | Any numeric key (0–9) pressed |
| `N_x_KeyPressed` / `N_x_KeyReleased` | Specific numeric key x (0–9) |
| `SoftKeyPressed` | Any softkey pressed |
| `Soft_x_KeyPressed` / `Soft_x_KeyReleased` | Softkey x (1–5) |
| `TareKeyPressed` | TARE key pressed |
| `UnitsKeyPressed` | UNITS key pressed |
| `PrintKeyPressed` | PRINT key pressed |
| `ZeroKeyPressed` | ZERO key pressed |
| `User_x_KeyPressed` / `User_x_KeyReleased` | User-defined key x (1–10) |
| `Port_x_CharReceived` | Character received on serial port x (1–32) |
| `UserEntry` | User presses ENTER or Cancel in PromptUser |
| `PrintFmt_x_` | Custom print format event x triggered |
| `Timer_x_Trip` | Timer x fires (1–32) |
| `SP_x_Trip` | Setpoint x trips (1–100) |

---

## Complete Example — Batch Fill Logger

```
program BatchLogger;

type LogRec is record
  Product : string;
  Weight  : real;
  Count   : integer;
end record;

stored database LogRec BatchLog;

iBatchCount : integer := 0;
sProduct    : string;
rGross      : real;
scResult    : SysCode;

PrinterPort : constant integer := 2;
ScaleNum    : constant integer := 1;

procedure LogBatch(sName : string; rWeight : real; iBatch : integer);
begin
  BatchLog.Product := sName;
  BatchLog.Weight  := rWeight;
  BatchLog.Count   := iBatch;
  scResult := BatchLog.Add;
  WriteLn(PrinterPort,
    "Batch #", iBatch, "  ", sName,
    "  Weight: ", RealToString(rWeight, 8, 3), " kg");
end LogBatch;

handler ProgramStartup;
begin
  DisplayStatus("Enter product name");
  scResult := PromptUser("Product:");
end ProgramStartup;

handler UserEntry;
begin
  scResult := GetEntry(sProduct);
  if scResult = SysOK then
    DisplayStatus("Product: " + sProduct);
    scResult := SetSPValue(1, 50.0);
    scResult := EnableSP(1);
  end if;
end UserEntry;

handler SP_1_Trip;
begin
  scResult := GetGross(ScaleNum, Primary, rGross);
  if scResult = SysOK then
    iBatchCount := iBatchCount + 1;
    LogBatch(sProduct, rGross, iBatchCount);
    DisplayStatus("Batch " + IntegerToString(iBatchCount, 3) + " complete");
    scResult := ClearTare(ScaleNum);
  end if;
end SP_1_Trip;

begin
  DisplayStatus("Batch Logger v1.0");
end BatchLogger;
```

---

## Project File Layout

iRite projects are plain text files editable in any editor (VS Code, Notepad++, etc.). iRev is only needed to compile (`.src` → `.cod`) and download to the device.

```
MyProject/
├── main.src          -- main program entry point
├── types.iri         -- shared record and enum type definitions
├── handlers.iri      -- all event handler subprograms
└── utilities.iri     -- helper functions and procedures
```
