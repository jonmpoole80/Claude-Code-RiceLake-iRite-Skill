# iRite Language Reference — Rice Lake 920i & 1280 Enterprise Series

You are now loaded with full knowledge of iRite, Rice Lake Weighing Systems' proprietary programming language for its programmable indicators. Use this reference to write, review, and debug iRite programs. The core language and most built-in functions are shared across indicators; the **1280 Enterprise Series** is the newer, color-touchscreen successor to the **920i** and adds a large set of capabilities on top.

> **Platform differences convention:** Lines marked `> **1280:**` describe behavior, types, or APIs specific to (or expanded on) the 1280 Enterprise Series. Anything unmarked applies to the 920i and, unless noted, the 1280 as well. APIs and capacities here are drawn from the iRite Programmer Manual (PN 67888) and the 1280 Technical Manual (PN 167659).

---

## What is iRite?

iRite is a Pascal/Ada-flavored language with BASIC-style string manipulation, purpose-built for Rice Lake weight indicators. Programs are event-driven: the indicator's firmware manages the weigh loop, display, and I/O while iRite handlers respond to events.

- Source files: `.src` (program), `.iri` (include/library)
- Include with: `#include "file.iri"` before the program declaration
- Comments: `--` to end of line
- Identifiers: case-insensitive, max 100 chars, start with letter or underscore
- **920i:** compiled by iRev into a `.cod` file, downloaded to the indicator over RS-232.

> **1280:** Programs are written and compiled in the **Revolution** configuration utility (which has a built-in 1280 module/editor) or with the **Visual Studio Code iRite extension**, then sent to the indicator over RS-232, USB, or Ethernet — or imported from a USB flash drive or micro SD card. The 1280 exposes 150+ built-in functions, a color touchscreen widget system, networking (wired Ethernet, Wi-Fi, Wi-Fi Direct), an FTP server, email, and a USB/SD/FTP file system — all covered in the 1280-specific sections below.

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

### 1280-specific built-in types

> **1280:** The following types are added or expanded on the 1280:
>
> | Type | Values / definition | Notes |
> |------|---------------------|-------|
> | `BooleanType` | `BoolTrue`, `BoolFalse` | Used by newer 1280 APIs (e.g. `ChartSetAnimation`). |
> | `FileDevice` | `USB`, `SDCard`, `FTP` | Selects the storage target for the 1280 `File*` I/O APIs. |
> | `OnOffType` | `VOn`, `VOff` | Used for widget visibility and other on/off parameters. |
> | `DataArray` | `array[8000] of real` | 920i is `array[300] of real` — the 1280 holds far more data points. |
> | `HW_array_type` | `array[6] of HW_type` | The 1280 has **6 option-card slots** (the 920i has 14 of a different card set). |
> | `HW_type` | `NoCard, DualSerial, DualAtoD, SingleAtoD, AnalogOut, DigitalIO, Profibus, AnalogInput, DualAnalogOut, Relay` | 1280 option-card set. |
>
> Capacity differences: the 1280 supports **up to 8 scales** (analog, total, serial, or program scales in combination) and **100 configurable setpoints**.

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

## Display Widgets (1280 color touchscreen)

> **1280:** The 1280 drives a configurable color touchscreen built from **widgets** placed in Revolution. Widget types include scale, bitmap, bar graph, label, numeric, symbol, image, chart, line, and softkey widgets. iRite addresses each widget by its configured number `W` and updates it at runtime. All functions return `SysCode` — check against `SysOK`; an unknown widget returns `SysInvalidWidget`.

| Signature | Description |
|-----------|-------------|
| `SetBargraphLevel(W : Integer; Level : Integer) : SysCode` | Sets bar-graph widget W to a 0–100% level. |
| `SetLabelText(W : Integer; S : String) : SysCode` | Sets the text of label widget W. |
| `SetNumericValue(W : Integer; V : Real) : SysCode` | Sets the value of numeric widget W. |
| `SetSymbolState(W : Integer; S : Integer) : SysCode` | Sets symbol widget W to state S (most symbols have 2–3 states). |
| `SetWidgetVisibility(W : Integer; V : OnOffType) : SysCode` | Shows/hides widget W (`VOn` / `VOff`). |
| `SetWidgetColor(W : Integer; C : String) : SysCode` | Sets widget W color, HTML `#RRGGBB`. |
| `SetSymbolColor(W : Integer; C : Integer) : SysCode` | Sets symbol widget W color (VGA palette index 1–16). |
| `SetImageWidgetPath(W : Integer; C : String) : SysCode` | Points image widget W at a BMP/PNG: micro SD `sdimage` folder, an `http(s)://` URL, or a firmware stock image via `local://<file>.png`. |
| `SetMenuBarColor(C : String) : SysCode` | Sets the menu-bar color (HTML RGB). |
| `SetBGColor(C : String; T : String) : SysCode` | Sets background color C and text color T. |
| `SetScaleSymbols(C : String) : SysCode` | Sets the scale widget symbol color (black/white). |
| `GraphScale(graphic_no : Integer; x_min, x_max, y_min, y_max : Real) : SysCode` | Sets the axis range of a graph widget. |

**Charting (1280)** — plot data into a chart widget. Non-static charts support up to 200 points plus animation and live inserts; static charts support up to 8000 points but must be fully plotted before rendering.

| Signature | Description |
|-----------|-------------|
| `ChartInit(widget_no : Integer; fillColor, lineColor, pointColor : String; maxPoints : Integer) : SysCode` | Initialize a non-static chart (≤200 points). |
| `ChartInitStatic(widget_no : Integer; fillColor, lineColor, pointColor : String; maxPoints : Integer) : SysCode` | Initialize a static chart (≤8000 points). |
| `ChartPlot(widget_no : Integer; label : String; value : Real) : SysCode` | Add a point; call repeatedly before `ChartRender`. |
| `ChartInsertToExisting(widget_no : Integer; label : String; value : Real) : SysCode` | Add a point to an already-rendered non-static chart (drops the oldest if over max). |
| `ChartSetAnimation(widget_no : Integer; enabled : BooleanType) : SysCode` | Enable/disable render animation (non-static only). |
| `ChartSetPointSize(widget_no : Integer; size : Integer) : SysCode` | Set the data-point dot size. |
| `ChartRender(widget_no : Integer) : SysCode` | Render the chart to the display. |
| `ChartClear(widget_no : Integer) : SysCode` | Clear the chart's data. |

---

## Networking, Email & FTP (1280)

> **1280:** The 1280 has wired Ethernet, Wi-Fi, and Wi-Fi Direct, plus an optional CompactCom fieldbus card (EtherNet/IP, DeviceNet, PROFINET, Profibus DP, Modbus TCP, EtherCAT). These iRite APIs are 1280-only:

| Signature | Description |
|-----------|-------------|
| `GetMACAddress : String` | Returns the indicator's MAC address. |
| `StartFTPServer : SysCode` | Starts the onboard FTP server (lets external tools read/write its files). Entering setup stops it — restart on return. |
| `StopFTPServer : SysCode` | Stops the FTP server. |
| `SendEmail(TO : String; FROM : String; SUBJECT : String; BODY : String) : SysCode` | Sends email via the configured mail server. Returns `SysInvalidNetworkConfig` if email isn't set up. |
| `SendEmailFormat(TO : String; FROM : String; SUBJECT : String; PF : PrintFormat) : SysCode` | Same, but the generated print format becomes the email body. |

---

## Serial I/O

Port numbers are integers (1, 2, …). `<arg-list>` accepts mixed strings, integers, and reals.

> **1280:** The CPU board has two communication ports (each switchable RS-232 / RS-422 / RS-485), expandable with dual-channel serial option cards. `Write`/`WriteLn` can also target USB and Ethernet destinations configured in setup. The same `Port_x_CharReceived` handler model applies across the larger port set.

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

> **1280:** The 1280 adds device-targeted file APIs that work against a USB drive, the micro SD card, **or** the FTP server, selected with a `FileDevice` value (`USB`, `SDCard`, `FTP`). These mirror the `USBFile*` calls but take an extra `device` parameter:
>
> | Signature | Description |
> |-----------|-------------|
> | `FileOpen(filename : String; device : FileDevice; mode : FileAccessMode) : SysCode` | Open a file on the chosen device. |
> | `FileClose : SysCode` | Close the open file (close before removing media). |
> | `FileDelete(filename : String; device : FileDevice) : SysCode` | Delete a file on the chosen device. |
> | `FileExists(filename : String; device : FileDevice) : SysCode` | Test whether a file exists on the chosen device. |
>
> ```
> FileOpen("Testing.txt", SDCard, FileCreate);   -- new file on the micro SD card
> FileOpen("Testing.txt", SDCard, FileAppend);   -- append to it
> FileClose;
> ```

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
| `WidgetClicked` | **1280:** any touchscreen widget is touched. Call `EventWidget` inside the handler to get the number of the widget that was clicked. |
| `UIReset` | **1280:** a new browser/display connects or refreshes the screen. Use globals to track prompt text/mode and re-prompt if needed. |

> **1280:** Inside `SoftKeyPressed` / key handlers use `EventKey` to find which key fired; inside `WidgetClicked` use `EventWidget` to find which widget fired.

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

iRite projects are plain text files editable in any editor (VS Code, Notepad++, etc.). On the **920i**, iRev is needed to compile (`.src` → `.cod`) and download to the device.

> **1280:** Build and load with the **Revolution** configuration utility (built-in 1280 editor) or the **Visual Studio Code iRite extension**. Send to the indicator over RS-232, USB, or Ethernet, or import the compiled program from a USB flash drive or micro SD card. Widget layouts and screens are configured in Revolution and addressed from iRite by widget number.

```
MyProject/
├── main.src          -- main program entry point
├── types.iri         -- shared record and enum type definitions
├── handlers.iri      -- all event handler subprograms
└── utilities.iri     -- helper functions and procedures
```
