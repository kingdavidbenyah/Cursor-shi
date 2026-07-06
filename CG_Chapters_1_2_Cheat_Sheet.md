# Computer Graphics — Chapters 1 & 2 Exam Cheat Sheet
**Textbook:** *Computer Graphics with OpenGL* (4th Ed.) — Hearn, Baker & Carithers
**Covers:** Ch.1 Hardware + Ch.2 Software · **Format:** 60 MCQs

**Priority key:** 🔴 Very High · 🟠 High · 🟡 Medium · 🟢 Low

---

## TABLE OF CONTENTS
- [CHAPTER 1 — HARDWARE](#chapter-1--hardware)
  - [1. CRT Basics](#1-crt-basics-)
  - [2. Raster vs Random-Scan](#2-raster-vs-random-scan-)
  - [3. Color CRT Monitors](#3-color-crt-monitors-)
  - [4. Flat-Panel Displays](#4-flat-panel-displays-)
  - [5. 3D / Stereoscopic / VR](#5-3d--stereoscopic--vr-)
  - [6. Raster System Architecture](#6-raster-system-architecture-)
  - [7. Workstations & Viewing Systems](#7-workstations--viewing-systems-)
  - [8. Input Devices](#8-input-devices-)
  - [9. Hard-Copy Devices](#9-hard-copy-devices-)
  - [10. Networks & Internet](#10-networks--internet-)
- [CHAPTER 2 — SOFTWARE](#chapter-2--software)
  - [0. Two Classes of Software](#0-two-classes-of-software-)
  - [1. Coordinates & Viewing Pipeline](#1-coordinates--viewing-pipeline-)
  - [2. Graphics Function Categories](#2-graphics-function-categories-)
  - [3. Software Standards](#3-software-standards-)
  - [4. Other Graphics Packages](#4-other-graphics-packages-)
  - [5. OpenGL](#5-opengl-)
- [MNEMONICS](#-mnemonics-master-list)
- [TOP MCQ TRAPS](#-top-mcq-traps)
- [RAPID-FIRE RECAP](#-rapid-fire-recap-last-hour-sheet)
- [FORMULAS](#-formulas--numbers-to-memorize)

---

# CHAPTER 1 — HARDWARE

## 1. CRT Basics 🔴

**Flow:** Electron gun → focusing system → deflection system → phosphor-coated screen → glowing spot (fades → must **refresh**).

| Component | Job |
|---|---|
| Heated cathode + **filament** | Boils off electrons |
| **Control grid** | Controls **INTENSITY/brightness** (negative voltage) 🔴 |
| **Accelerating anode** | Accelerates beam (+ voltage) |
| **Focusing system** | Converges beam to small spot (electrostatic/magnetic; **magnetic = smallest spot**) |
| **Deflection system** | Positions beam (magnetic coils *outside* / electrostatic plates *inside*) |

**Refresh CRT** = redraws picture repeatedly. **Refresh rate** = how often redrawn (Hz).

**Phosphor & Persistence**
- Beam energy → electrons jump to high energy → fall back → emit **photons**. Color ∝ energy difference.
- **Persistence** = time for light to decay to **1/10 (10%)** of original intensity.
- **Low persistence** → high refresh needed → **animation**.
- **High persistence** → **static complex images**.
- Typical: **10–60 microseconds**.

**Resolution & Spot**
- **Resolution** = max points displayable **without overlap** (points per cm, or total each direction).
- Spot intensity = **Gaussian** (brightest center).
- Two spots distinguishable when separation > diameter at **60%** intensity.
- Spot size **increases with intensity**.
- Depends on: **phosphor type, intensity, focusing/deflection systems**.
- Typical high quality = **1280×1024**. Physical size = **screen diagonal** (12–27 in).

**ASCII:**
```
[Filament→Cathode→Control Grid→Focus→Anode] → e⁻ beam → [Deflection] → ===Phosphor Screen===
   boil off      INTENSITY    sharpen  accel                 position        glowing spot (fades)
```

**Traps:** Control grid = intensity (NOT anode). Focusing = sharpness; Deflection = position. Persistence = **1/10**, spot = **60%** (different numbers). Magnetic *focusing* = smallest spot (not deflection).

---

## 2. Raster vs Random-Scan 🔴🔴

| Feature | **Raster-Scan** | **Random-Scan (Vector)** |
|---|---|---|
| Basis | TV technology | Calligraphic/stroke-writing |
| How drawn | Row by row (**scan lines**), whole screen | Only along line paths, any order |
| Stored in | **Frame/refresh/color buffer** (color per pixel) | **Display list** (= refresh display file / vector file / display program) |
| Best for | Realistic shaded/color scenes | Line drawings (CAD, engineering) |
| Line quality | Jagged/staircase | Smooth |
| Resolution | Lower | Higher |
| Refresh | Fixed whole screen (60–80 Hz) | Depends on # of lines (30–60×/s, up to 100k lines) |
| Status | **Dominant** | **Abandoned** |
| Aliases | pixel/pel = picture element | vector/stroke/calligraphic display |

**Raster details**
- **Bits per pixel** = depth / # bit planes. 1 bit = **bitmap** (B&W); multiple = **pixmap**. Up to **24 bpp**.
- Flicker below **24 fps**. Silent film 16 fps; sound film 24 fps. Old raster 30 fps; modern **60–80** (up to 120).
- Refresh unit = **Hz** (1 cycle = 1 frame).
- **Horizontal retrace** = beam → left after each **scan line**.
- **Vertical retrace** = beam → top-left after each **frame**.
- **Interlacing** = even lines pass 1, odd lines pass 2 (two passes) → reduces flicker; needs similar adjacent-line info.

**ASCII:**
```
RASTER: ───►  RANDOM/VECTOR:  ▲   ┌──┐
        ───►                   \ /   │   (beam jumps between line endpoints)
        ───►  (every pixel)     X →──┘
```

**Traps:** frame buffer = raster / display list = vector. Pixel = "picture element." Raster jagged but dominant (flexibility + shading). Horizontal (scan line) vs vertical (frame) retrace.

---

## 3. Color CRT Monitors 🔴

**Beam-Penetration** (random-scan) 🟠
- 2 phosphor layers: **red (outer), green (inner)**.
- Slow e⁻ → red; fast e⁻ → green; intermediate → orange/yellow.
- Controlled by **beam acceleration voltage**. Cheap, ~4 colors, low quality.

**Shadow-Mask** (raster/TV) 🔴
- **RGB model**: 3 phosphor dots + 3 electron guns + shadow-mask grid.
- **Delta-delta** = triangular arrangement. **In-line** = aligned on one scan line (easier alignment, high-res).
- Color by varying 3 beam intensities.

| Mix | Result |
|---|---|
| R + G | **Yellow** |
| R + B | **Magenta** |
| G + B | **Cyan** |
| R + G + B | **White** |

- Guns on/off only → **8 colors**. Intermediate → millions.

**Connection quality (best→worst):** **RGB monitor** (direct, best) > **Composite** (combined signal, no carrier) > **RF modulator** (broadcast carrier, worst).
- **True/full-color** = **24 bpp** → 256 levels/gun → **~16.7 million** colors.

**Traps:** beam-penetration = random/few colors/2 layers; shadow-mask = raster/RGB/3 guns. Print uses CMY; monitor uses RGB.

---

## 4. Flat-Panel Displays 🔴

**Advantages:** reduced volume, weight, power; **thin**.

| Category | Definition | Examples |
|---|---|---|
| **Emissive** (emitters) | Convert **electricity → light directly** | **Plasma**, **thin-film electroluminescent**, **LED**, flat CRT |
| **Nonemissive** (nonemitters) | Use **optical effects** on existing light | **LCD** |

- **Plasma panel** (gas-discharge): gas (**neon**) between plates; firing voltage → glowing plasma. Historically monochrome.
- **Thin-film electroluminescent:** phosphor (**ZnS doped with manganese**) instead of gas; more power, harder color.
- **LED:** matrix of diodes; refresh buffer drives voltages.
- **LCD** (nonemissive): polarized light + **nematic** (threadlike) liquid crystal that twists (on) or blocks (off) light.
  - **Passive-matrix:** refresh buffer, ~60 fps.
  - **Active-matrix:** **TFT (thin-film transistor) at each pixel** → better quality, prevents charge leak.

**ASCII (LCD shutter):**
```
ON:  Polarizer→ LC twists 90° → passes 2nd polarizer → BRIGHT
OFF: Polarizer→ voltage: LC straight → blocked → DARK
```

**Traps:** **LCD = NONemissive** (#1 trap). Plasma/EL/LED = emissive. Active-matrix = TFT per pixel. Plasma = gas; electroluminescent = phosphor.

---

## 5. 3D / Stereoscopic / VR 🟠

- **Varifocal mirror:** vibrating flexible mirror **changes focal length**, synced with CRT → maps points to depth. Shows 2D cross-section slices (medical CAT/ultrasound, seismic, molecular).
- **Stereoscopic:** *3D effect, not true 3D*; **different view to each eye** (stereo camera pair or 2 computed views). Raster: alternate refresh cycles + **shutter glasses** (LC shutters + IR emitter).
- **VR:** headset generates stereo views + **head/position tracking**; data gloves + projector walls; or monitor + stereo glasses + head-tracker.

**Trap:** stereoscopic = effect only; varifocal = changing focal length via vibration.

---

## 6. Raster System Architecture 🔴

**Video Controller** (a.k.a. display controller) 🔴
- Special processor that **refreshes the screen** by accessing the frame buffer.
- Often a **fixed area of system memory** reserved for frame buffer (direct access).
- Coordinates: **Cartesian**; software often **lower-left** origin; **hardware refresh = top-left**.
- Refresh: x/y registers scan top scan line → increment x → next line down → bottom → repeat.
- Extras: **multiple frame buffers → animation**; **lookup table → fast color change**; block transforms (enlarge/move); mix with camera input.

**Display Processor** (a.k.a. graphics controller / display coprocessor) 🔴
- Purpose: **free the CPU** from graphics chores; may have own memory.
- **Main task = SCAN CONVERSION** = **digitizing picture definition → pixel values** in frame buffer 🔴🔴.
- Characters: **rectangular pixel grid** (5×7 to 9×12) or **outline shapes**.
- Also: line styles, color areas, transforms, input interfacing.

**Encoding (memory reduction)** 🟠
- **Run-length encoding (RLE):** pairs of (color value, run length of adjacent same-color pixels). Best for long single-color runs.
- **Cell encoding:** rectangular areas.
- Cons: hard to record color changes; storage grows as runs shorten; hard to process many short runs.

**ASCII:**
```
Simple:  CPU ─ Bus ─ System Memory(frame buffer) ─ Video Controller ─ Monitor
w/ DP:   CPU ─ Bus ─ Display Processor ─ DP Memory / Frame Buffer ─ Video Controller ─ Monitor
```

**Traps:** Scan conversion = display processor (digitize→pixels). Video controller = refresh. Multiple buffers→animation; lookup table→fast color. Hardware refresh origin = top-left.

---

## 7. Workstations & Viewing Systems 🟢
- Most monitors today = **raster** (CRT or flat-panel).
- PC res ~640×480 to 1280×1024; graphics workstation 1280×1024 to 1600×1200; **high-def up to 2560×2048** (medical, air-traffic, simulation, CAD).
- Multi-panel "wall-sized"; curved screens (edge blending, distortion correction, color balancing).

---

## 8. Input Devices 🔴

| Device | Key facts |
|---|---|
| **Keyboard** | Text/commands/menus; **function keys** (single-keystroke ops), cursor-control keys |
| **Buttons/switches** | Input **predefined functions** |
| **Dials** | Input **scalar values**; **potentiometer** measures rotation |
| **Mouse** | **Relative** cursor movement (lift & reposition ok); rollers/optical sensor |
| **Trackball** | Ball rotated by hand; **2D**; **potentiometers**; on laptops |
| **Spaceball** | **6 degrees of freedom**; does NOT move; **strain gauges** (pressure); 3D/VR/CAD 🔴 |
| **Joystick** | Lever; movement/pressure; potentiometers + springs. **Isometric** = non-movable, strain gauges |
| **Data glove** | Sensors + **electromagnetic coupling** (antennas) for hand position; grasp virtual objects |
| **Digitizer / graphics tablet** | Input **coordinates** via **stylus** or **hand cursor** (crosshairs); wire-grid or **acoustic/sonic** |
| **Image scanner** | Store picture as array (grayscale/color); handheld/drum/flatbed |
| **Touch panel** | **Optical** (IR LEDs+detectors), **Electrical** (resistive, 2 plates), **Acoustical** (sound) |
| **Light pen** | Detects **light from CRT phosphor**; **CAN'T select in black areas**; hand obscures; fatigue |
| **Voice system** | Match speech to **dictionary** of frequency patterns; **separate dict per operator** |

**Measurement:** potentiometer = rotation/movement; **strain gauge = pressure**.

**Traps:** Spaceball = 6 DOF, doesn't move, strain gauges (vs trackball 2D). Light pen can't work on black. Dials→scalars, buttons→functions. Electrical touch = resistive.

---

## 9. Hard-Copy Devices 🟠

- Quality depends on **dot size** & **dots/lines per inch**; high-quality overlaps dots.

| Type | Examples / Method |
|---|---|
| **Impact** | Press typeface against **inked ribbon**. **Line printer**; dot-matrix (**wire pins**) |
| **Nonimpact** | **Laser** (charge on **selenium** drum + toner), **ink-jet** (charged ink deflected), **electrostatic** (charged paper + toner), **electrothermal** (heat + heat-sensitive paper) |

- **Color = CMY** (cyan, magenta, yellow). Laser/electrostatic = separate passes; ink-jet = single pass.
- **Pen plotter:** pens on carriage/crossbar; drafting/engineering.

**Traps:** line printer = impact; laser/ink-jet = nonimpact. Print color = **CMY** (not RGB). Laser drum = selenium.

---

## 10. Networks & Internet 🟠

**Networks** 🔴 (terminology is REVERSED)
- **Server** = the **graphics monitor/display** (+ input if it has keyboard/mouse).
- **Client** = the computer **running the graphics application**; output shows on server.
- Workstation can be both. Instructions sent in **packets**.

**Internet** 🟠
- **TCP/IP** protocol. **WWW** = hypertext system.
- **URL** = 2 parts: (1) **protocol** (http, ftp) + (2) **server**/location.
- **HTML** = describes text/graphics/hyperlinks; **limited** graphics.
- History: NCSA **Mosaic** → **Netscape Navigator** → **Mozilla/Firefox**.

**Trap:** client = runs app; server = display (reversed from intuition). URL = protocol + server.

---

# CHAPTER 2 — SOFTWARE

## 0. Two Classes of Software 🔴

| Class | For | Interface | Examples |
|---|---|---|---|
| **Special-purpose** | **Nonprogrammers** | **Menus** | Paint programs, CAD |
| **General programming** | **Programmers** | **Library/API** | GL, OpenGL, VRML, Java 2D/3D |

- **CG API** = set of graphics functions = software interface between **language and hardware**.

---

## 1. Coordinates & Viewing Pipeline 🔴🔴

- Objects need **geometric descriptions** (box = corners/vertices; sphere = center + radius).
- Packages require **right-handed Cartesian** input; other frames converted first.

**PIPELINE ORDER (memorize):**
```
Modeling → World → Viewing → Projection → Normalized → Device
(local)   (scene)  (camera)   (2D proj)   (−1..1/0..1) (screen ints)
```
Symbolic: (xmc,ymc,zmc)→(xwc,ywc,zwc)→(xvc,yvc,zvc)→(xpc,ypc,zpc)→(xnc,ync,znc)→(xdc,ydc)

| Coordinate system | Meaning |
|---|---|
| **Modeling** (local/master) | Each object in its OWN frame |
| **World** | All objects assembled into the scene |
| **Viewing** | Based on hypothetical **camera** position/orientation |
| **Projection** | Object → **2D projection** |
| **Normalized (NDC)** | Range **−1 to 1** or **0 to 1** → **device independence** 🔴 |
| **Device / screen** | Integer coords (0,0)→(xmax,ymax); via **device drivers** |

- Modeling/world = **right-handed**; normalized/screen often **left-handed** (depth into screen).
- Pipeline also: identify **visible surfaces**, **clip**, then **scan-convert** into refresh buffer.
- Example: **bicycle** parts in modeling coords → assembled in world coords.

**Mnemonic:** *"**M**y **W**orld **V**iew **P**rojects **N**icely to **D**evices."*

**Traps:** Modeling (one object) vs World (whole scene). NDC = −1..1/0..1, purpose = device independence. Cartesian right-handed input required.

---

## 2. Graphics Function Categories 🔴

| Category | What it does | Example |
|---|---|---|
| **Output primitives** | Building blocks (**WHAT** you draw) | points, lines, curves, **polygons**, char strings, pixel arrays |
| **Attributes** | **HOW** a primitive looks | color, **line style**, text style, fill pattern |
| **Geometric transforms** | Change object size/position/orientation | scale, translate, rotate |
| **Modeling transforms** | Build scene from local objects (**tree/hierarchy**) | bicycle, circuit |
| **Viewing transforms** | Select **view**, projection, screen location | + visible surfaces, lighting |
| **Input functions** | Process interactive device data | mouse, tablet, joystick |
| **Picture subdivision/structuring** | Name & manipulate picture parts | — |
| **Control operations** | Housekeeping | **clear screen**, initialize |

**Mnemonic:** Primitive = WHAT; Attribute = HOW.

**Traps:** line/polygon = primitive; color/style = attribute. Geometric (change object) vs Viewing (choose view). Control = clear/init.

---

## 3. Software Standards 🔴

**Goal of standards = PORTABILITY** 🔴

**Order (memorize):**
```
GKS → PHIGS → PHIGS+ → GL → OpenGL
```

| Standard | Facts |
|---|---|
| **GKS** (Graphical Kernel System) | **FIRST** standard, **1984**, adopted by **ISO & ANSI**, originally **2D** (3D GKS later) |
| **PHIGS** (Programmer's Hierarchical Interactive Graphics System) | **2nd**, extends GKS; adds **hierarchical modeling**, color, surface rendering |
| **PHIGS+** | Extends PHIGS with **3D surface rendering** |
| **GL** (Graphics Library) | From **SGI (Silicon Graphics)**; fast real-time; **de facto** standard |
| **OpenGL** | **Hardware-independent** version of GL (early **1990s**); maintained by **OpenGL Architecture Review Board (ARB)**; efficient **3D** (2D as special case, z=0) |

- **Language binding** = syntax for accessing functions from a specific language (ISO sets specs). OpenGL **C & C++ bindings identical**; also Java, Python.

**Mnemonic:** *"**G**ood **P**rogrammers **P**refer **G**raphics **O**penly."*

**Traps:** GKS first, PHIGS second (extends GKS). OpenGL = HW-independent GL. Portability = the goal.

---

## 4. Other Graphics Packages 🟡

| Package | Facts |
|---|---|
| **Open Inventor** | **Object-oriented**, renders via OpenGL calls (C++) |
| **VRML** | Began as **subset of Open Inventor**; **3D virtual worlds on Internet** |
| **Java 2D / Java 3D** | 2D applets / 3D web displays |
| **RenderMan** (Pixar) | Variety of **lighting models** |
| **Mathematica / MatLab / Maple** | Provide graphics functions |

---

## 5. OpenGL 🔴

- Hardware-independent → **omits input/output & window management** (auxiliary libs handle these).

**Naming conventions** 🔴

| Item | Convention | Example |
|---|---|---|
| Core functions | prefix **`gl`** + capitalized words | `glBegin`, `glClear`, `glPolygonMode` |
| Constants | prefix **`GL_`** + caps + underscores | `GL_RGB`, `GL_POLYGON`, `GL_2D` |
| Data types | **`GL`** + lowercase type | `GLfloat`, `GLint`, `GLbyte`, `GLboolean` |

- **Suffix** = # of args + type: `glColor3f` = 3 floats; `glVertex2i` = 2 ints. (`i`=int, `f`=float)

**Library layers** 🔴

| Library | Prefix | Role |
|---|---|---|
| Core OpenGL | `gl` | Primitives, attributes, transforms, viewing |
| **GLU** (Utility) | `glu` | Projection matrices, quadrics, B-splines; **in every implementation** |
| **GLUT** (Utility Toolkit) | `glut` | **Window management**, device-independence, some 3D shapes |
| Open Inventor | — | OO toolkit on OpenGL (C++) |

**Window-system interfaces:** `glX` (X Window), `agl` (Apple), `wgl` (MS Windows), `pgl` (IBM OS/2).

**Headers** 🟠
- Core: `<GL/gl.h>`; Utility: `<GL/glu.h>`.
- Windows: `<windows.h>` **BEFORE** GL headers.
- Using GLUT: just `<GL/glut.h>` (auto-includes gl.h & glu.h). Apple: `<GLUT/glut.h>`.

**GLUT setup order** 🔴 (`glutInit` first, `glutMainLoop` LAST)
```c
glutInit(&argc, argv);                          // 1. initialize (first)
glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB);    // 2. options (OR-combined; defaults)
glutInitWindowPosition(50, 100);                // 3. upper-left (origin = screen top-left)
glutInitWindowSize(400, 300);                   // 4. width x height
glutCreateWindow("An Example OpenGL Program");  // 5. create + title
glutDisplayFunc(lineSegment);                   // 6. register DISPLAY CALLBACK
glutMainLoop();                                 // 7. display + event loop (LAST)
```

**Complete example program**
```c
#include <GL/glut.h>

void init(void) {
   glClearColor(1.0, 1.0, 1.0, 0.0);   // SET background white (R,G,B,alpha)
   glMatrixMode(GL_PROJECTION);
   gluOrtho2D(0.0, 200.0, 0.0, 150.0); // 2D ortho projection; origin lower-left of window
}
void lineSegment(void) {               // DISPLAY CALLBACK
   glClear(GL_COLOR_BUFFER_BIT);       // APPLY clear color to color buffer
   glColor3f(0.0, 0.4, 0.2);           // dark green (3 floats)
   glBegin(GL_LINES);
      glVertex2i(180, 15);
      glVertex2i(10, 145);
   glEnd();
   glFlush();                          // force execution of buffered commands
}
void main(int argc, char** argv) {
   glutInit(&argc, argv);
   glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB);
   glutInitWindowPosition(50, 100);
   glutInitWindowSize(400, 300);
   glutCreateWindow("An Example OpenGL Program");
   init();
   glutDisplayFunc(lineSegment);
   glutMainLoop();                     // MUST be last
}
```

**Key line meanings** 🔴
- `glClearColor(r,g,b,alpha)` = **SET** background (all 1.0=white, 0.0=black, equal mid=gray). **Alpha: 0.0 transparent, 1.0 opaque.**
- `glClear(GL_COLOR_BUFFER_BIT)` = **APPLY** clear to color (refresh) buffer.
- `glColor3f(...)` = drawing color (floats 0.0–1.0).
- `gluOrtho2D(xmin,xmax,ymin,ymax)` = 2D ortho projection; outside range = clipped; origin lower-left.
- `glBegin/glVertex/glEnd` = geometry.
- `glFlush()` = **force buffered commands to execute** (important on busy networks).
- **Display callback** = function registered by `glutDisplayFunc`, invoked whenever window redisplays (e.g., moved).

**Error handling** 🟠
- One error stored at a time; offending routine ignored.
- `code = glGetError();` = returns current code **and clears** flag. `GL_NO_ERROR` = fine.
- Codes: `GL_INVALID_ENUM`, `GL_INVALID_VALUE`, `GL_INVALID_OPERATION`, `GL_STACK_OVERFLOW`, `GL_STACK_UNDERFLOW`, `GL_OUT_OF_MEMORY`.
- `gluErrorString(code)` = descriptive string (const; don't modify/free).

**Traps:** `glClearColor` SETS / `glClear` APPLIES. `glutMainLoop` LAST. GLUT auto-includes gl.h/glu.h. `windows.h` before GL headers. OpenGL 2D = special case of 3D. `glGetError` returns+clears, one at a time. `gl`/`glu`/`glut` prefixes.

---

# 🧠 MNEMONICS MASTER LIST

- **Persistence** = how long light "persists"; low→animation, high→static.
- **PEL emits** = **P**lasma, **E**lectroluminescent, **L**ED are emissive; **LCD** ≠ light source → nonemissive.
- **Additive mixes:** "Your Magic Cat" = **Y**ellow(R+G), **M**agenta(R+B), **C**yan(G+B); all three = White.
- **Spaceball = Six** DOF (and doesn't move).
- **Potentiometer** = rotation; **strain gauge** = pressure.
- **Raster = Rows + Realistic**; **Vector = smooth lines + CAD** (calligraphic).
- **Pipeline:** "**M**y **W**orld **V**iew **P**rojects **N**icely to **D**evices."
- **Standards:** "**G**ood **P**rogrammers **P**refer **G**raphics **O**penly" (GKS→PHIGS→PHIGS+→GL→OpenGL).
- **Primitive = WHAT; Attribute = HOW.**
- **`glClearColor` decides; `glClear` applies; `glFlush` flushes the pipes.**
- **`glutInit` first, `glutMainLoop` last.**
- **Print = CMY; Monitor = RGB.**
- **Client runs the app; Server is the display** (network reversal).

---

# 🚩 TOP MCQ TRAPS

1. Control grid = intensity (NOT anode).
2. Persistence = 1/10; spot distinguishable = 60%.
3. Frame buffer = raster; display list = vector.
4. Horizontal retrace (scan line) vs vertical retrace (frame).
5. Interlacing = even then odd, two passes.
6. Beam-penetration (random, 2 layers) vs shadow-mask (raster, RGB, 3 guns).
7. **LCD = nonemissive**; Plasma/EL/LED = emissive.
8. Active-matrix = TFT per pixel.
9. Spaceball = 6 DOF / strain gauges / doesn't move; trackball = 2D / potentiometers.
10. Light pen can't select in black areas.
11. Scan conversion (display processor) vs refresh (video controller).
12. Impact = line printer; nonimpact = laser/ink-jet. Print color = CMY.
13. **Network: client = app, server = display** (reversed).
14. Modeling (one object) vs World (scene).
15. NDC = −1..1/0..1 → device independence.
16. Primitive vs Attribute.
17. GKS = first standard; PHIGS extends GKS.
18. `glClearColor` sets / `glClear` applies.
19. `glutMainLoop` must be last.
20. OpenGL treats 2D as special case of 3D (z=0); omits I/O & windowing.

---

# ⚡ RAPID-FIRE RECAP (Last-Hour Sheet)

- Control grid→intensity · anode→accelerate · focus→converge · deflect→position.
- Persistence=1/10 · spot=60% · Gaussian intensity · magnetic focus=smallest spot.
- Pixel=picture element · frame/refresh/color buffer=raster · display list=vector.
- Frame buffer = **W × H × bpp ÷ 8**; 24bpp@1024×1024 = 3MB.
- Raster=rows/shading/jagged/dominant; Vector=smooth/high-res/CAD/abandoned.
- H-retrace=end scan line; V-retrace=end frame; interlace=even then odd.
- Beam-penetration=random/red-green; shadow-mask=raster/RGB/3 guns; in-line easier align.
- R+G=Y, R+B=M, G+B=C, RGB=White; true color=24bpp≈16.7M.
- Emissive=Plasma/EL/LED; **LCD=nonemissive (nematic)**; active-matrix=TFT.
- Spaceball=6DOF/strain gauge; trackball=2D/potentiometer; light pen can't do black.
- Scan conversion=digitize→pixels (display processor); video controller=refresh; multi-buffer→animation; lookup table→fast color.
- Impact=line printer; nonimpact=laser(selenium)/ink-jet/electrostatic/electrothermal; print=CMY.
- Network: client=app, server=display; URL=protocol+server; TCP/IP; HTML limited.
- Pipeline: Modeling→World→Viewing→Projection→Normalized→Device; NDC=−1..1/0..1=device independence.
- Primitive=WHAT (points/lines/polygons); Attribute=HOW (color/style/fill).
- Standards for portability: GKS(1984,first,ISO/ANSI,2D)→PHIGS→PHIGS+→GL(SGI)→OpenGL(HW-indep,ARB,1990s,3D).
- OpenGL: gl=core, glu=utility, glut=toolkit/windows; GL_=constants; GL+lc=types.
- glutInit first, glutMainLoop last; glClearColor sets, glClear applies; glFlush forces; suffix=#args+type; alpha 0=transparent/1=opaque; glGetError returns+clears; windows.h before GL headers; GLUT auto-includes gl.h/glu.h.

---

# 🔢 FORMULAS & NUMBERS TO MEMORIZE

| Quantity | Formula / Value |
|---|---|
| **Frame buffer size (bytes)** | width × height × (bits per pixel) ÷ 8 |
| Example: 24 bpp @ 1024×1024 | = 3 MB |
| **Persistence** | decay to **1/10** original intensity |
| **Spot distinguishable** | separation > diameter at **60%** intensity |
| Persistence range (typical) | 10–60 microseconds |
| Flicker threshold | below ~24 fps |
| Modern refresh rate | 60–80 fps (up to 120) |
| True-color depth | 24 bits/pixel → ~16.7 million colors |
| Levels per gun (24 bpp) | 256 (8 bits each) |
| Typical high-quality res | 1280×1024 |
| High-definition res | up to 2560×2048 |
| Refresh rate unit | Hz (1 cycle = 1 frame) |
| NDC range | −1 to 1, or 0 to 1 |
| Character grid sizes | 5×7 to 9×12+ |

---

*End of cheat sheet — covers every section of Chapters 1 & 2. Good luck!*
