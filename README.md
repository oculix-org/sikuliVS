<p align="center">
  <img src="https://github.com/user-attachments/assets/1cf62832-8dac-4345-b599-0f2453d79e64" width="900"
       alt="SikuliVS: the OculiX gecko reaches out of a VS Code editor, picks an image out of the code and finds it on screen">
</p>

<p align="center">
  <a href="https://github.com/oculix-org/sikuliVS/releases"><img src="https://img.shields.io/github/v/release/oculix-org/sikuliVS" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/VS%20Code-1.75%2B-007ACC" alt="VS Code 1.75 or newer">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT license"></a>
  <a href="https://github.com/oculix-org/Oculix"><img src="https://img.shields.io/badge/part%20of-OculiX-1e90ff" alt="Part of OculiX"></a>
</p>

# sikuliVS

A VS Code / VSCodium extension that brings the SikuliX IDE's visual automation tools into
your normal editor, so a `.sikuli` script can be written, run and debugged without leaving
it.

*Note: this extension is in **early** development.*

## Which SikuliX

SikuliX now continues as [OculiX](https://github.com/oculix-org/Oculix), which is the one to
choose unless you have a reason to stay on
[SikuliX](https://github.com/oculix-org/SikuliX1) 2.0.5. Both work.

| | Jar to take | Java |
|---|---|---|
| OculiX 4.0.0 | `oculixide-<version>-<platform>.jar`. Its API jar is just a library now and cannot run scripts. | 17 or newer |
| SikuliX 2.0.5 | `sikulixapi-<version>-<platform>.jar` or `sikulixide-<version>-<platform>.jar`. Either works. | |

OculiX has been tried on Linux and on Windows 10. On Windows 10 the image hover and the
links above a line with an image also work in a plain `.py` that imports `oculix`, outside
a `.sikuli` bundle.

## Features

Every tool acts on the line your cursor is on and writes its result back there. Image paths
get a hover preview, and existing `Location(...)` and `Region(...)` calls get a **Retake**
link above them that reopens the picker on the values already in the script.

### Location and region

| Command | What it does |
|---|---|
| **Pick Location** | Click anywhere on screen to insert `Location(x, y)`. A magnifier follows the pointer, a click pins the point, the arrow keys walk it a pixel at a time, a right click unpins it, Enter commits. |
| **Show Location** | Points out your Location on screen. |
| **Create Region** | Click and drag to insert `Region(x, y, w, h)`. |
| **Highlight Region** | Flashes the region's bounds on screen, dimmed inside a green border, for two seconds. |

### Images

| Command | What it does |
|---|---|
| **Capture Image** | Snapshots part of the screen and names the file after the variable being assigned on the current line, as `script_variable.png`, falling back to `script_timestamp.png`. |
| **Set Target Offset** | Finds the image on screen and opens a crosshair over it, so a mouse `[dx, dy]` can be aimed and written back into the line. |
| **Preview Matches** | Matches the image against the screen with OpenCV at the similarity from your line, boxing and scoring every hit, the strongest in green. Tune the value and it is written back on exit. |

*Preview Matches shows the strongest match (highest similarity score), SikuliX does not necessarily return the
strongest match. The preview is for tuning similarity, not for predicting which hit a script will act on.*

### Run and debug

| Feature | What it does |
|---|---|
| **Run** | The ▶ button in the editor title bar hands the enclosing `.sikuli` bundle to SikuliX and streams its output into the **SikuliVS** output channel. It becomes ⏹ while a script runs. SikuliX's own **Alt+Shift+C** aborts a script that has taken over the mouse. |
| **Errors** | A failure is parsed out of SikuliX's output, underlined on the reported line and listed in the Problems panel. |
| **Breakpoints** | Set in the gutter on the script or any `.py` beside it, with conditions and hit counts. One on a blank line or a comment moves to the next line that runs. |
| **Stepping** | In, over and out of your own functions. Never descends into SikuliX, so `wait`, `click` and `find` each run as a single step. |
| **Variables** | Locals and module level names, with SikuliX's hundreds of exported names filtered out. `Region`, `Match`, `Location`, `Screen` and `Pattern` show a fixed set of fields, fixed deliberately because some Jython properties, `Region.image` among them, take a screenshot when read. Right click one to highlight it on screen or copy it as `Region(...)`. |
| **Watch and hover** | Evaluated in the selected frame, calls into SikuliX included: `reg.find("x.png")` really does search the screen. |
| **Debug panel** | A filmstrip of the screen through the run. On a `FindFailed` the search is re-run at similarity 0.05 both inside the region the script searched and across the whole screen, and both are drawn on the screenshot. Seeing the two boxes apart is usually the whole explanation. |
| **Interactive Console** | Opens a SikuliX interpreter already stopped in a fully initialised namespace, images resolving against the bundle you have open, with no script to write first. |

## Platform support

| Platform | Status |
|---|---|
| Linux, X11 | Tested |
| Windows 10 | Tested |
| Linux, Wayland | Authoring only; run and debug cannot work |
| macOS | Implemented, never run |

SikuliX drives the screen through `java.awt.Robot`, which emulates input through XTEST.
XTEST reaches the XWayland server and nothing past it, so on a Wayland session a script
captures the screen through the desktop portal, finds its image, then acts on nothing. The
JDK has no other route; input emulation on Wayland is unimplemented upstream and waits on
libei. The visual tools emulate no input, so authoring on Wayland is fine and only running
needs an X server.

## Install

Search for **sikuliVS** in the Extensions view. VSCodium installs it from
[Open VSX](https://open-vsx.org/extension/tyson-01/sikulivs) and VS Code from the
[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=tyson-01.sikulivs),
and both keep it up to date.

Every release is also a `.vsix` on the
[Releases page](https://github.com/oculix-org/sikuliVS/releases), for an editor that can
reach neither:

```bash
codium --install-extension sikulivs-<version>.vsix
```

The Extensions view does the same job through its **...** menu, **Install from VSIX**.

Then open a script inside a `.sikuli` bundle. The extension offers once to walk the three
things it cannot supply for itself, and **SikuliVS: Set Up** does the same on demand. Each
step can be skipped.

| What | For | If skipped |
|---|---|---|
| OculiX or SikuliX jar | Running and debugging | You are asked on your first run |
| Python with opencv, numpy, pillow | The visual tools | You are asked the first time a tool needs it |
| API stub | Completion, so `Region` is not undefined | Nothing asks again; run **SikuliVS: Set Up Script Completion** when you want it |

The jar cannot be fetched for you, since each platform has its own build. See
[Which SikuliX](#which-sikulix) for which one to take, then drop it in a workspace root or set
`sikuliVS.jarPath`.

The Python environment is built on request, in the extension's own storage rather than your
system Python or your project. One limit: `tkinter` cannot be installed by pip, so on Linux
a system package may still be needed, `python3-tk` on Debian and Ubuntu or `python3-tkinter`
on Fedora, which the extension names rather than installs. To use an environment of your own
instead, install `opencv-python numpy pillow` into it and point `sikuliVS.pythonPath` at its
interpreter.

Java is found automatically if a headful runtime is installed. Nothing is installed or
written without being asked, and everything the extension installs for itself lives in one
folder that VS Code removes when the extension is uninstalled.

## Settings

| Setting | Default | Description |
|---|---|---|
| `sikuliVS.jarPath` | *(empty)* | The OculiX or SikuliX jar, which is platform specific. When empty, an `oculixide*.jar` or else a `sikulix*.jar` in a workspace root is used; failing that you are prompted once and the choice is saved. |
| `sikuliVS.javaPath` | *(empty)* | Java runtime used to launch SikuliX. It has to be headful, since a headless JRE cannot reach the screen at all. When empty, `JAVA_HOME` is tried, then `java` on `PATH`, then wherever this platform installs JVMs. |
| `sikuliVS.pythonPath` | *(empty)* | Interpreter for the visual tools. When empty, a `.venv` beside the extension is tried, then the one **Set Up** built, then a `.venv` in a workspace root, then `python3` on `PATH` (`python` on Windows); the first that can import `cv2`, `numpy`, `PIL` and `tkinter` wins. It has to be an interpreter, not a `.cmd` or `.bat` wrapper. |
| `sikuliVS.debugLevel` | `0` | SikuliX's `-d` level. `0` omits the option; `3` logs everything, including where startup fails. OculiX's startup lines only appear above `0`. |
| `sikuliVS.jvmArgs` | `[]` | Extra JVM arguments, e.g. `--enable-native-access=ALL-UNNAMED`. SikuliX 2.0.5 restarts Java on startup, so on that version only a `-Dsun.java2d.uiScale` here reaches the JVM running your script; set `JAVA_TOOL_OPTIONS` in the environment for anything else. Nothing is added automatically except `-Dsun.java2d.uiScale=1`, which keeps Java's coordinates in the same pixels the visual tools use on a scaled display. |
| `sikuliVS.debug.captureMode` | `actions` | When a debugged script has its screen photographed. `actions` after every line that did something and at every stop, `stops` only when it stops, `off` never. |

## Notes

**Where output goes.** Script output lands in the **SikuliVS** channel of the OUTPUT panel,
which you pick from its dropdown. It is not the Terminal, since java is spawned directly
rather than through a shell.

**Logging from a script.** `print` and `Debug.user(...)` are visible by default.
`Debug.log(...)` is gated on SikuliX's `Settings.DebugLogs` and shows up only once
`sikuliVS.debugLevel` is 1 or above, so `Debug.user` is the one to reach for.

**Templated image names.** Dynamic names resolve to every file they could stand for, so
hover, Set Target Offset and Preview Matches all work on them. Preview Matches overlays
every variant at once, colour coded with a hit count per file, and `[` `]` step through
them one at a time.

| Style | Example | Resolves |
|---|---|---|
| `%` | `"btn_%s.png" % state`, `"btn_%(name)s.png" % d` | any suffix |
| `.format()` | `"btn_{}.png".format(state)` | any suffix |
| f-string | `f"btn_{state}.png"` | any suffix |

An integer conversion narrows the search to digits, so `btn_%d.png` will not pick up
`btn_cancel.png`. `%%`, `{{` and `}}` are treated as literals. Jython 2.7 has no f-strings,
so use `%` or `.format()` in scripts you actually run.

## Limitations

* Setting a variable's value from the VARIABLES pane is not supported; Jython offers no way
  to write back into a function's locals.
* Only the main script thread is traced, and tracing costs time per line. Image searching
  dominates a typical script so this rarely shows, but a tight pure Python loop runs slower
  under the debugger. **Pause** stops at the next line of your code and cannot interrupt a
  `wait()` that is already running.

## Bugs
* **???**: Probably a bunch of them

## From source

```bash
git clone https://github.com/oculix-org/sikuliVS.git
cd sikuliVS
npm install

python3 -m venv .venv
./.venv/bin/pip install -r requirements.txt
```

On Windows the last two become `py -m venv .venv` and
`.venv\Scripts\pip install -r requirements.txt`. The interpreter is looked for at `./.venv`
first, so nothing needs configuring.

Drop the jar for your machine in the repo root. Only one, since a workspace root's first
`oculixide*.jar`, or failing that its first `sikulix*.jar`, wins and a jar for the wrong
platform will not run. Then open the folder and press **F5** to launch an Extension Development Host,
and work on your automation scripts in that second window.

## Credits

sikuliVS is the work of Tyson S ([@tyson-01](https://github.com/tyson-01)), who designed
and wrote all of it on his own.

What he built goes well past a set of shortcuts. There is a real debugger for Jython
scripts, with breakpoints, conditions and stepping that never descends into SikuliX, so a
`wait` or a `click` stays one step. There is a filmstrip of the screen through the run, so
a failure can be looked at instead of guessed. And when an image is not found, the search
is run again inside the region and across the whole screen, and both results are drawn on
the screenshot: most `FindFailed` questions answer themselves right there. The pickers,
the match preview that writes the tuned similarity back into the line, the resolution of
templated image names and the test suite all come from the same hand.

It is also carefully honest work. The README says what was tested and what was not, why
Wayland cannot run a script, and that Preview Matches is a tuning aid and not a prediction.
That is the kind of tool people can rely on.

In November 2026 the repository moved into the
[OculiX organisation](https://github.com/oculix-org), so that people looking for OculiX
tooling find it. Nothing else changed: Tyson is its author and its maintainer, and he
decides where it goes.

## Acknowledgement

All hail RaiMan and the 🦎/julien.

And a standing ovation for Tyson, for an insane amount of work.
