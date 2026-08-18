# Computer Graphics — Complete Exam Cheat Sheet (Chapters 1–5)
**Textbook:** *Computer Graphics with OpenGL* (4th Ed.) — Hearn, Baker & Carithers
**Covers:** Ch.1 Hardware · Ch.2 Software · Ch.3 Output Primitives · Ch.4 Attributes · Ch.5 Implementation Algorithms

**Priority key:** 🔴 Very High · 🟠 High · 🟡 Medium · 🟢 Low

---

## MASTER TABLE OF CONTENTS

- **CHAPTER 1 — HARDWARE**
  - 1. CRT Basics 🔴
  - 2. Raster vs Random-Scan 🔴🔴
  - 3. Color CRT Monitors 🔴
  - 4. Flat-Panel Displays 🔴
  - 5. 3D / Stereoscopic / VR 🟠
  - 6. Raster System Architecture 🔴
  - 7. Workstations & Viewing Systems 🟢
  - 8. Input Devices 🔴
  - 9. Hard-Copy Devices 🟠
  - 10. Networks & Internet 🟠
- **CHAPTER 2 — SOFTWARE**
  - 0. Two Classes of Software 🔴
  - 1. Coordinates & Viewing Pipeline 🔴🔴
  - 2. Graphics Function Categories 🔴
  - 3. Software Standards 🔴
  - 4. Other Graphics Packages 🟡
  - 5. OpenGL 🔴
- **🧠 MNEMONICS MASTER LIST (Chapters 1–2)**
- **🚩 TOP MCQ TRAPS (Chapters 1–2)**
- **⚡ RAPID-FIRE RECAP (Chapters 1–2)**
- **🔢 FORMULAS & NUMBERS TO MEMORIZE (Chapters 1–2)**
- **CHAPTER 3 — OUTPUT PRIMITIVES**
  - 3.1 Coordinate Frames & setPixel 🟠
  - 3.2 2D World Frame in OpenGL 🔴
  - 3.3 Points & Lines 🔴
  - 3.4 Curve Functions 🟡
  - 3.5 Fill Areas & Polygons 🔴
  - 3.6 Convex/Concave & Inside-Outside Tests 🔴
  - 3.7 OpenGL Polygon Fill Functions 🔴
  - 3.8 Vertex Arrays, Pixel Arrays, Characters 🟡
  - 3.9 Display Lists & Reshape 🟡
- **CHAPTER 4 — ATTRIBUTES**
  - 4.1 Attributes & the State Machine 🔴
  - 4.2 Color & Grayscale 🔴
  - 4.3 OpenGL Color Functions & Blending 🔴
  - 4.4 Point, Line & Fill Attributes 🔴
  - 4.5 Character Attributes 🟡
  - 4.6 Antialiasing 🔴🔴
  - 4.7 Query Functions & Attribute Groups 🟢
- **CHAPTER 5 — IMPLEMENTATION ALGORITHMS**
  - 5.1 DDA Line Algorithm 🔴
  - 5.2 Bresenham's Line Algorithm 🔴🔴
  - 5.3 Midpoint Circle Algorithm 🔴🔴
  - 5.4 Midpoint Ellipse Algorithm 🔴
  - 5.5 Conics & Pixel Addressing 🟡
  - 5.6 Scan-Line Polygon Fill 🔴
  - 5.7 Boundary Fill & Flood Fill 🔴
  - 5.8 Antialiasing Implementation 🟠
- **🔢 KEY FORMULAS — MEMORIZE (Chapters 3–5)**
- **🚩 TOP MCQ TRAPS (Chapters 3–5)**
- **⚡ RAPID-FIRE RECAP (Chapters 3–5)**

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

# 🧠 MNEMONICS MASTER LIST (Chapters 1–2)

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

# 🚩 TOP MCQ TRAPS (Chapters 1–2)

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

# ⚡ RAPID-FIRE RECAP (Chapters 1–2)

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

# 🔢 FORMULAS & NUMBERS TO MEMORIZE (Chapters 1–2)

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

---

# CHAPTER 3 — OUTPUT PRIMITIVES

## 3.1 Coordinate Frames & setPixel 🟠

- **Graphics output primitives (primitives):** functions describing picture components. Those describing geometry = **geometric primitives**. Simplest = **point positions and straight-line segments**.
- **World-coordinate reference frame:** Cartesian system (2D/3D) chosen to describe a picture. Line = 2 endpoints; polygon = set of vertices.
- **Coordinate extents:** min & max x, y, z of an object. A set of extents = **bounding box** (3D) / **bounding rectangle** (2D).
- **Screen coordinates:** integer pixel positions. y = scan-line number, x = column. **Hardware refresh addresses from TOP-LEFT** (y=0 top → ymax bottom); software can set origin **lower-left**.
- Assume each integer screen position = **center of a pixel**.
- `setPixel(x, y)` — store current color into frame buffer at (x,y). `getPixel(x, y, color)` — retrieve RGB code.
- 3D scenes store depth as 3rd value; **2D scenes → all depth = 0**.
- **Absolute coordinates** = actual positions. **Relative coordinates** = offset from the **current position** (last referenced). Example: current (3,8) + relative (2,−1) = absolute **(5,7)**. Used for pen plotters, paint/publishing.

## 3.2 2D World Frame in OpenGL 🔴

```c
glMatrixMode (GL_PROJECTION);
glLoadIdentity ();
gluOrtho2D (xmin, xmax, ymin, ymax);
```
- Window: **(xmin,ymin) = lower-left**, **(xmax,ymax) = upper-right**.
- `gluOrtho2D` = **orthogonal (orthographic) projection** → must be in the **projection matrix** (`glMatrixMode(GL_PROJECTION)`).
- `glLoadIdentity()` loads identity so new values **aren't accumulated** with old projection values.
- Parts outside the range are **clipped**.

## 3.3 Points & Lines 🔴

**Defaults:** primitive color = **white**; point size = **1 pixel**.

**Point:**
```c
glBegin (GL_POINTS);
   glVertex* ();
glEnd ();
```
- `glVertex*` suffix codes (3 kinds):
  - **Dimension:** 2, 3, or 4. (4 = **homogeneous coords**, 4th param **h = scale factor**.)
  - **Data type:** `i` int, `s` short, `f` float, `d` double.
  - **Vector:** append `v` for array form (e.g., `glVertex2iv`).
- OpenGL treats 2D as special case of 3D: (x,y) → (x,y,0); internally 4D → **(x,y,0,1)**.

**Line constants (default = solid white):**
| Constant | Result |
|---|---|
| `GL_LINES` | Segment between each **successive PAIR**. Unconnected. 1 endpoint → nothing; **odd count → last endpoint ignored**. |
| `GL_LINE_STRIP` | **Polyline** (connected, first→last). Needs ≥2 points. |
| `GL_LINE_LOOP` | **Closed polyline** (strip + line from last back to first). |

- Lines are "connected" only if they **share a vertex**; crossing without a shared vertex = unconnected.

## 3.4 Curve Functions 🟡

- **Circles/ellipses NOT in OpenGL core** as primitives.
- **Core** has **Bézier splines** (polynomials from a discrete point set).
- **GLU** has **3D quadrics** (spheres, cylinders) + **rational B-splines** (general class incl. Bézier; can draw circles/ellipses/2D quadrics).
- **GLUT** has some 3D quadrics (spheres, cones).
- **Polyline approximation:** more segments → smoother curve.

## 3.5 Fill Areas & Polygons 🔴

- **Fill area:** region filled with solid color/pattern. Usually planar **polygons** (boundaries = **linear equations** → efficient).
- **Surface tessellation:** approximating a curved surface with polygon facets = **polygon mesh**. Edges-only view = **wire-frame**.
- **Polygon:** plane figure, **≥3 vertices** connected by edges, **no edge crossings**, all vertices coplanar. **Simple/standard polygon** = no crossings.
- **Degenerate polygon:** collinear vertices (→ line) or repeated vertices or <3 vertices.
- Graphics systems usually **leave degenerate/nonplanar checks to the programmer**.
- **OpenGL requires all fill polygons to be CONVEX.**

**Polygon geometry tables (three lists):**
1. **Vertex table** — coordinates per vertex.
2. **Edge table** — pointers into vertex table (which vertices per edge).
3. **Surface-facet table** — pointers into edge table (which edges per polygon).

**Plane equation:** `Ax + By + Cz + D = 0`. Normal vector **N = (A, B, C)**, points **back-face → front-face**.
- Point test: **`Ax+By+Cz+D < 0` → behind (inside)**; **`> 0` → in front (outside)**. (Right-handed, CCW vertices.)
- `N = (V2−V1) × (V3−V1)` (3 CCW vertices).

## 3.6 Convex/Concave & Inside-Outside Tests 🔴

**Convex vs concave:**
- **Convex:** all interior angles **≤ 180°**; interior entirely on one side of any edge's extension line; segment between any 2 interior points stays interior.
- **Concave:** at least one interior angle **> 180°**.
- **Cross-product test:** edge vectors `Ek = Vk+1 − Vk`; cross-products of adjacent edges. **All same sign → convex; mixed signs → concave.** (z-component sign.)
- **Splitting concave:** vector method (split along edge whose cross-product z is negative) or rotational method. Then can split convex into triangles (pick 3 consecutive vertices, delete middle, repeat).

**Inside-Outside tests (🔴🔴):**
| Rule | Procedure | Interior if |
|---|---|---|
| **Odd-Even (odd-parity)** | Draw line from P to distant outside point; count edge crossings | **Odd** count |
| **Nonzero Winding-Number** | Count directional windings (+1 right→left, −1 left→right) | **Nonzero** winding number |
- **Same result for simple shapes.** For self-intersecting shapes they **differ** — winding-number classifies **more area as interior** (more flexible, handles multiple boundaries/nested regions).
- Directional test: perpendicular to line `u=(ux,uy)` is **(−uy, ux)**; dot with edge vector: positive → right-to-left → +1.

## 3.7 OpenGL Polygon Fill Functions 🔴

- All fill polygons must be **convex, ≥3 vertices, no crossings, interior angles <180°**.
- **One vertex list → no holes** (use two overlapping polygons for a hole).
- **Front face = vertices listed COUNTERCLOCKWISE** when viewed from outside (default `GL_CCW`).

| Constant | Behavior | Triangle/Quad count |
|---|---|---|
| `glRect*(x1,y1,x2,y2)` | Rectangle in xy plane (2 opposite corners) | default CW order |
| `GL_POLYGON` | Single convex polygon (≥3 verts) | — |
| `GL_TRIANGLES` | Separate triangles (each 3 verts) | extras (not ×3) ignored |
| `GL_TRIANGLE_STRIP` | Connected strip | **N−2** triangles |
| `GL_TRIANGLE_FAN` | All share first vertex | **N−2** triangles |
| `GL_QUADS` | Separate quads (each 4 verts) | extras (not ×4) ignored |
| `GL_QUAD_STRIP` | Connected quad mesh | **(N/2)−1** quads |

- Triangle-strip vertex order: n odd → (n, n+1, n+2); n even → (n+1, n, n+2).
- Triangle-fan order: (1, n+1, n+2). Quad-strip order: (2n−1, 2n, 2n+2, 2n+1).
- `glFrontFace(GL_CCW / GL_CW)`; `glPolygonMode(face, GL_FILL/GL_LINE/GL_POINT)`.
- GLU provides **tessellation** to split concave polygons into triangles.

## 3.8 Vertex Arrays, Pixel Arrays, Characters 🟡

**Vertex arrays** (reduce function calls):
```c
glEnableClientState (GL_VERTEX_ARRAY);
glVertexPointer (size, type, stride, array);   // stride 0 = tightly packed
glDrawElements (prim, num, type, indexArray);  // type = GL_UNSIGNED_BYTE, etc.
```

**Pixel arrays:**
- **Pixmap** = array of color values. **Bitmap** = array of 0/1 (a **mask**).
- `glBitmap(w, h, x0, y0, xOff, yOff, bitShape)` — 1=draw pixel in preset color; origin placed at **current raster position**; offsets update raster pos after. Rows stored in **multiples of 8 bits**, **bottom row first**.
- `glRasterPos*()` — set current raster position (default **(0,0,0)**). **Bitmap color = color in effect when glRasterPos called** (later color changes don't affect it).
- `glDrawPixels(w,h,format,type,pixMap)` — lower-left mapped to raster pos. Formats: `GL_RGB`, `GL_BGR`, `GL_DEPTH_COMPONENT`, `GL_STENCIL_INDEX`...
- `glReadPixels`, `glCopyPixels`, `glDrawBuffer`. **Block transfer** = bitblt (bilevel) / pixblt (multilevel).
- Logic ops: `glEnable(GL_COLOR_LOGIC_OP)` + `glLogicOp(GL_AND/GL_OR/GL_XOR...)`; default **GL_COPY**.

**Characters:**
- **Typeface** = design family; **Font** = typeface + size + style. **72 points ≈ 1 inch (2.54 cm)**.
- **Serif** (accents; more readable in blocks) vs **Sans serif** (more legible for labels). **Monospace** vs **proportional**.
- **Bitmap font:** grid of bits; more storage; scales only in **integer pixel multiples**; jagged when enlarged.
- **Outline/stroke font:** lines & curves; scalable without distortion; less storage; **slower** (must scan-convert).
- GLUT: `glutBitmapCharacter(font, char)` (e.g., `GLUT_BITMAP_9_BY_15`) via glBitmap; `glutStrokeCharacter(font, char)` (`GLUT_STROKE_ROMAN`) via GL_LINE_STRIP.

## 3.9 Display Lists & Reshape 🟡

- **Display list:** named sequence of OpenGL commands; **stored on server** (network-efficient); good for hierarchical modeling.
```c
listID = glGenLists (1);              // returns unused positive int (0 = error)
glNewList (listID, GL_COMPILE);       // or GL_COMPILE_AND_EXECUTE
   ...commands...
glEndList ();
glCallList (listID);
```
- Values are **evaluated & frozen at creation** — later parameter changes have no effect. **Vertex arrays cannot go in a display list.**
- `glutReshapeFunc(fcn)` — called whenever window is resized; resizing can change **aspect ratio** and distort shapes.

---

# CHAPTER 4 — ATTRIBUTES

## 4.1 Attributes & the State Machine 🔴

- **Attribute parameter:** a parameter that affects how a primitive is displayed.
- Two ways to incorporate: (1) extend each primitive's parameter list, or (2) **maintain a list of current attribute values** — OpenGL uses the second (**state machine**).
- **State system / state machine:** maintains current attribute values (**state variables/parameters**). A set value **stays in effect until changed**.
- 🔴 **CRITICAL RULE:** an attribute change affects **ONLY primitives specified AFTER** the change. Earlier primitives keep their attributes.

## 4.2 Color & Grayscale 🔴

**Two frame-buffer storage methods:**
1. **Direct:** store RGB codes at each pixel.
2. **Indexed:** store **index** referencing a **color lookup table (color map)**.

**Bit depth ↔ colors (memorize):**
| Bits/pixel | Per gun | Colors |
|---|---|---|
| 3 | 1 | **8** |
| 6 | 2 | **64** |
| 8 (indexed) | — | 256 table entries |
| 24 (full/true color) | 8 | **~16.7 million** |

- 3-bit RGB order: leftmost=**R**, middle=**G**, right=**B** (000=black … 111=white; 110=yellow, 101=magenta, 011=cyan).
- **Color lookup table:** 8-bit index → 256 simultaneous colors from a palette of ~17M; changing a table entry instantly recolors all pixels with that index. Table size always a **power of 2**.
- **Grayscale:** equal R=G=B. **Intensity** = physical light energy; **luminance** = perceived brightness.

## 4.3 OpenGL Color Functions & Blending 🔴

- `glColor*(...)` — 3 (RGB) or 4 (RGBA); types `b,i,s,f,d` (+unsigned `ub,ui`), optional `v`. Floats **0.0–1.0**.
- **Default color = (1,1,1,1)** white. `glColor3*` → alpha auto **1.0**.
- `glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB)`; use **`GLUT_INDEX`** for color-index mode.
- `glIndex*(i)` — color-table index. `glutSetColor(index, r, g, b)` loads table (GLUT).
- `glClearColor(r,g,b,a)` — **default (0,0,0,0) black**; `glClearIndex(i)` for index mode.
- `glShadeModel(GL_SMOOTH)` (**default**, interpolates) vs `GL_FLAT` (uses **last/2nd endpoint's color**).

**Blending (RGB/RGBA only):**
```c
glEnable (GL_BLEND);
glBlendFunc (sFactor, dFactor);   // default GL_ONE, GL_ZERO → source replaces dest
```
- Blend: `(Sr·Rs + Dr·Rd, ...)` clamped to [0,1]. Factors: `GL_ZERO`, `GL_ONE`, `GL_SRC_ALPHA`, `GL_ONE_MINUS_SRC_ALPHA`, `GL_DST_ALPHA`...
- **Source** = incoming color; **Destination** = current frame-buffer color.

## 4.4 Point, Line & Fill Attributes 🔴

**Point:** `glPointSize(size)` — default **1.0**; point = **square block** (2.0 → 2×2).

**Line:**
- `glLineWidth(width)` — rounds to nearest int; **rounds to 0 → width 1.0** (default). Thick lines = pixels on adjacent parallel paths.
- `glLineStipple(repeatFactor, pattern)` — `pattern` = **16-bit** (1=on, 0=off), **low-order bits first**; default **0xFFFF** (solid); `repeatFactor` default **1**.
- **Must `glEnable(GL_LINE_STIPPLE)`.** Pattern applies **continuously across a polyline** (not restarted per segment).
- Example `0x00FF` → 8 on then 8 off.

**Fill styles:** hollow (boundary), solid, patterned.
- `glPolygonStipple(pattern)` — **32×32 bit mask**, specified **bottom row first**, tiled from **lower-left window corner**; `glEnable(GL_POLYGON_STIPPLE)`.
- `glPolygonMode(face, GL_LINE/GL_POINT/GL_FILL)`; **GL_FILL default**.
- `glEdgeFlag(GL_TRUE/GL_FALSE)` — hide interior edges of triangulated concave polygons.
- **Stitching** (3D): gaps along filled-polygon edges; fix with `glEnable(GL_POLYGON_OFFSET_FILL)` + `glPolygonOffset(f1,f2)`.
- **Soft/tint fill:** blend fill color with background via transparency factor `t`; `P = t·F + (1−t)·B`.

## 4.5 Character Attributes 🟡

- Attributes: **font, size, color, orientation**.
- Size in **points**: 1 point ≈ **1/72 inch** ≈ 0.035 cm.
- **Character up vector** sets orientation (e.g., 45° → slanted). **Text path**: up/down/left/right. **Alignment** relative to reference position. **Precision**: low-precision ignores some attributes (faster).
- Terms: **kern** (part extending beyond body), **descenders** (g,j,p,q,y below baseline), character height = baseline→capline.
- GLUT stroke fonts obey `glLineWidth`/`glLineStipple`; color from current color state.

## 4.6 Antialiasing 🔴🔴

- **Aliasing:** distortion from **undersampling (low-frequency sampling)** → jagged/**staircase** ("jaggies").
- **Nyquist sampling frequency:** `fs = 2·fmax` — sample at ≥ twice the highest frequency.
- **Nyquist sampling interval:** `Δxs = Δxcycle / 2` (half the smallest detail interval).

**Two strategies (🔴):**
| Method | Also called | How |
|---|---|---|
| **Supersampling** | **Postfiltering** | Sample at **higher resolution**, then average/combine subpixels down. Count subpixels inside primitive; intensity ∝ count. |
| **Area sampling** | **Prefiltering** | Compute intensity **analytically from fraction of pixel area covered** by the primitive. |

- **Pixel-weighting mask:** subpixel weights (e.g. 3×3: center 4, edges 2, corners 1 → /16). **Filter functions:** box, cone, **Gaussian** (best).
- **Pixel phasing:** micro-shift beam by ¼/½/¾ pixel.
- **OpenGL:** `glEnable(GL_POINT_SMOOTH / GL_LINE_SMOOTH / GL_POLYGON_SMOOTH)` + `glEnable(GL_BLEND)` + `glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA)`. Color-table method needs a **color ramp**.

## 4.7 Query Functions & Attribute Groups 🟢

- `glGetBooleanv / glGetIntegerv / glGetFloatv / glGetDoublev(name, array)`; `glIsEnabled(cap)`.
- E.g. `glGetFloatv(GL_CURRENT_COLOR, vals)`, `GL_RED_BITS`, `GL_POINT_SIZE`, `GL_LINE_WIDTH`.
- `glPushAttrib(group)` / `glPopAttrib()` (no args) — save/restore state groups (`GL_POINT_BIT`, `GL_LINE_BIT`, `GL_POLYGON_BIT`, `GL_CURRENT_BIT`, `GL_ALL_ATTRIB_BITS`). ~20 groups.

---

# CHAPTER 5 — IMPLEMENTATION ALGORITHMS

**Setup:** line `y = m·x + b`; `m = (yend−y0)/(xend−x0)`; `b = y0 − m·x0`. **Scan conversion / rasterization** = converting a primitive to integer pixels. **Jaggies** = stair-step from rounding.

## 5.1 DDA Line Algorithm 🔴

Digital Differential Analyzer — sample at unit steps in one axis, round the other.
- **|m| ≤ 1** (step x): `x_{k+1} = x_k + 1`, `y_{k+1} = y_k + m`
- **|m| > 1** (step y): `y_{k+1} = y_k + 1`, `x_{k+1} = x_k + 1/m`
- Right→left: use `−1` and `−m` / `−1/m`.

**Pros:** faster than direct `y=mx+b` (no per-pixel multiply).
**Cons:** uses **floating point + rounding** (slow); **round-off error accumulates** → pixels **drift** from true line on long segments.

## 5.2 Bresenham's Line Algorithm 🔴🔴

Integer-only incremental algorithm. Tests **sign of integer decision parameter** `p_k`.

**For |m| < 1 (memorize):**
- **Initial:** `p_0 = 2Δy − Δx`
- **If `p_k < 0`:** plot `(x_k+1, y_k)`; `p_{k+1} = p_k + 2Δy`
- **Else:** plot `(x_k+1, y_k+1)`; `p_{k+1} = p_k + 2Δy − 2Δx`
- **Precomputed constants:** `2Δy` and `2Δy − 2Δx`.
- For **|m| > 1**, swap roles of x and y.

**Worked example (20,10)→(30,18):** Δx=10, Δy=8, m=0.8. p₀=2(8)−10=**6**. Constants 2Δy=16, 2Δy−2Δx=−4.
p: 6→(21,11); 2→(22,12); −2→(23,12); 14→(24,13); 10→(25,14); 6→(26,15); 2→(27,16); −2→(28,16); 14→(29,17); 10→(30,18).

**Bresenham > DDA:** integer add/subtract only, no floating point, **no round-off drift**, accurate & fast, generalizes to circles.

## 5.3 Midpoint Circle Algorithm 🔴🔴

- Circle function: `f(x,y) = x² + y² − r²` (<0 inside, =0 on, >0 outside).
- **Eight-way symmetry (octants):** compute x=0→x=y; reflect to (±x,±y),(±y,±x).
- Test midpoint `(x_k+1, y_k − ½)`:
- **Initial:** `p_0 = 5/4 − r` (**`= 1 − r` for integer radius**).
- **If `p_k < 0`:** plot `(x_k+1, y_k)`; `p_{k+1} = p_k + 2x_{k+1} + 1`
- **Else:** plot `(x_k+1, y_k−1)`; `p_{k+1} = p_k + 2x_{k+1} + 1 − 2y_{k+1}`
- `2x_{k+1} = 2x_k+2`, `2y_{k+1} = 2y_k−2`. Loop until **x ≥ y**.
- **Same pixels as Bresenham circle** for integer radius.

**Worked example r=10:** p₀=1−10=**−9**, start (0,10).
p: −9→(1,10); −6→(2,10); −1→(3,10); 6→(4,9); −3→(5,9); 8→(6,8); 5→(7,7). Stop (x≥y).

## 5.4 Midpoint Ellipse Algorithm 🔴

- Ellipse function: `f(x,y) = ry²·x² + rx²·y² − rx²·ry²` (<0 in, >0 out).
- **Four-way symmetry** (compute whole first quadrant — NOT octant-symmetric).
- Two regions; slope = −1 boundary. **Move region 1 → region 2 when `2ry²·x ≥ 2rx²·y`.**

**Region 1** (start (0, ry), step +x), midpoint `(x_k+1, y_k−½)`:
- `p1_0 = ry² − rx²·ry + ¼rx²`
- If `p1_k < 0`: `(x_k+1, y_k)`; `p1 += 2ry²·x_{k+1} + ry²`
- Else: `(x_k+1, y_k−1)`; `p1 += 2ry²·x_{k+1} − 2rx²·y_{k+1} + ry²`

**Region 2** (start = last region-1 point, step −y), midpoint `(x_k+½, y_k−1)`:
- `p2_0 = ry²(x0+½)² + rx²(y0−1)² − rx²ry²`
- If `p2_k > 0`: `(x_k, y_k−1)`; `p2 += −2rx²·y_{k+1} + rx²`
- Else: `(x_k+1, y_k−1)`; `p2 += 2ry²·x_{k+1} − 2rx²·y_{k+1} + rx²`

**Worked example rx=8, ry=6:** p1₀ = 36 − 64·6 + ¼·64 = **−332**. Region 1: (1,6)(2,6)(3,6)(4,5)(5,5)(6,4)(7,3). Switch (2ry²x>2rx²y). Region 2 p2₀=−151: (8,2)(8,1)(8,0).

## 5.5 Conics & Pixel Addressing 🟡

- General conic `Ax²+By²+Cxy+Dx+Ey+F=0`. **Discriminant `B²−4AC`:** **<0 ellipse, =0 parabola, >0 hyperbola**.
- **Screen grid coordinates (OpenGL):** integers reference **grid intersections**; pixel address = **lower-left corner**; pixel (x,y) covers unit square to (x+1,y+1). Preserves true geometry (plot interior pixels only).

## 5.6 Scan-Line Polygon Fill 🔴

- For each scan line, find **edge intersections**, **sort left→right**, fill between **intersection pairs** (odd-even rule).
- **Vertex handling:** if the two edges at a vertex are on **opposite sides** of the scan line (pass-through) → count **1**; if **same side** (local min/max) → count **2**.
- **Edge coherence:** `x_{k+1} = x_k + 1/m` between scan lines (integer: add Δx, when ≥Δy do x++ and subtract Δy).
- Structures: **Sorted Edge Table (SET)** (bucket-sorted by min y; stores max y, x at lower vertex, 1/m; nonhorizontal only) + **Active Edge List (AEL)**.
- **Triangles are easiest** — each scan line crosses exactly **2 edges**.

## 5.7 Boundary Fill & Flood Fill 🔴

| | Boundary Fill | Flood Fill |
|---|---|---|
| Stops at | a specified **border color** | when the **specified interior color** is replaced |
| Use when | region enclosed by **one** boundary color | region enclosed by **multiple** colors |
| Action | fill until border color reached | replace a specific interior color |

- **4-connected:** N, S, E, W neighbors. **8-connected:** + 4 diagonals (needed for pinched/complex regions).
- Both are recursive; span-based versions reduce stack use.

## 5.8 Antialiasing Implementation 🟠

- **Supersampling (postfiltering):** subpixels; intensity ∝ subpixels covered. Finite-width line = polygon; subpixel "inside" if **lower-left corner inside**.
- **Area sampling (prefiltering):** intensity ∝ **overlap area** of pixel with line.
- **Subpixel weighting masks** (center weighted most); **filter functions** (box/cone/Gaussian, volume=1).
- **Pixel phasing:** micro-shift beam.
- **Pitteway-Watkinson:** midpoint decision parameter doubles as **% area coverage**.
- Nyquist: `fs = 2·fmax`; `Δxs = Δxcycle/2`.

---

# 🔢 KEY FORMULAS — MEMORIZE (Chapters 3–5)

| Algorithm | Initial parameter | If p<0 (or noted) | Else | Constants / notes |
|---|---|---|---|---|
| **Bresenham line** (\|m\|<1) | `p₀ = 2Δy − Δx` | plot (x+1,y); `p += 2Δy` | plot (x+1,y+1); `p += 2Δy−2Δx` | `2Δy`, `2Δy−2Δx` |
| **Midpoint circle** | `p₀ = 5/4 − r` (or `1−r`) | (x+1,y); `p += 2x_{k+1}+1` | (x+1,y−1); `p += 2x_{k+1}+1−2y_{k+1}` | 8-way; loop until x≥y |
| **Midpoint ellipse R1** | `p1₀ = ry²−rx²ry+¼rx²` | (x+1,y); `+=2ry²x+ry²` | (x+1,y−1); `+=2ry²x−2rx²y+ry²` | step x |
| **Midpoint ellipse R2** | `p2₀ = ry²(x0+½)²+rx²(y0−1)²−rx²ry²` | if p>0: (x,y−1); `+=−2rx²y+rx²` | (x+1,y−1); `+=2ry²x−2rx²y+rx²` | step y |
| **DDA** \|m\|≤1 | — | `x+=1, y+=m` | (\|m\|>1: `y+=1, x+=1/m`) | float + round |

- **Region switch (ellipse):** `2ry²·x ≥ 2rx²·y`.
- **Conic discriminant:** `B²−4AC` (<0 ellipse, =0 parabola, >0 hyperbola).
- **Nyquist:** `fs = 2·fmax`; `Δxs = Δxcycle/2`.
- **Plane test:** `Ax+By+Cz+D` <0 behind/inside, >0 front/outside.
- **Bit depth:** 3→8, 6→64, 24→~16.7M colors.
- **Relative→absolute:** current(3,8)+(2,−1)=(5,7).

---

# 🚩 TOP MCQ TRAPS (Chapters 3–5)

1. **Bresenham `p₀ = 2Δy − Δx`** (not 2Δx−Δy). Update constants `2Δy` and `2Δy−2Δx`.
2. **Midpoint circle `p₀ = 1 − r`** (integer radius); loop until **x ≥ y**.
3. **DDA = floating point + drift**; **Bresenham = integer, no drift**.
4. **Midpoint circle = Bresenham circle** for integer radius.
5. Circle = **8-way** symmetry; **ellipse = 4-way** (not octant-symmetric).
6. **Ellipse region switch when `2ry²x ≥ 2rx²y`.**
7. **Discriminant B²−4AC:** <0 ellipse, =0 parabola, >0 hyperbola.
8. **Boundary fill** stops at border color; **flood fill** replaces interior color.
9. **4-connected = N/S/E/W; 8-connected = + diagonals.**
10. **Odd-even vs winding-number:** differ for self-intersecting shapes; winding = more interior.
11. **OpenGL fill polygons must be CONVEX** (CCW = front face).
12. `GL_LINES` odd count → **last endpoint ignored**.
13. Triangle strip/fan = **N−2**; quad strip = **(N/2)−1**.
14. **Attribute change affects only LATER primitives.**
15. **`GL_FLAT` uses the LAST (2nd) vertex color**; `GL_SMOOTH` (default) interpolates.
16. **Line stipple continuous across polyline**; low-order bits first; default 0xFFFF; must `glEnable`.
17. **Polygon stipple = 32×32**, bottom row first, tiled from lower-left.
18. **3-bit = 8 colors, 24-bit = full color**; color table index size = power of 2.
19. **Supersampling = postfiltering; area sampling = prefiltering.** Nyquist fs = 2·fmax.
20. **Homogeneous 4th coord h = scale factor**; OpenGL internal vertex (x,y,0,1).
21. **Default point size 1.0, default color white, default clear color black, default raster pos (0,0,0).**
22. **glLineWidth rounds to 0 → 1.0** (standard width).
23. **Vertex arrays cannot go in a display list.**
24. Scan-line vertex: opposite sides → count 1; same side (extremum) → count 2.
25. `gluOrtho2D` = orthographic; lower-left (xmin,ymin), upper-right (xmax,ymax).

---

# ⚡ RAPID-FIRE RECAP (Chapters 3–5)

- **Ch3:** primitives via `glVertex` in `glBegin/glEnd`; GL_LINES/LINE_STRIP/LINE_LOOP; convex polygons only; odd-even vs winding-number; front face = CCW; N=(A,B,C); Ax+By+Cz+D <0 inside; bitmap vs stroke fonts; display lists frozen at creation.
- **Ch4:** state machine — changes affect later primitives only; RGB direct vs indexed (color table); 3/6/24-bit = 8/64/16.7M; glColor default white, glClearColor default black; GL_SMOOTH default (FLAT = last color); blending RGB only (default GL_ONE/GL_ZERO); glPointSize default 1.0; glLineWidth rounds to 0→1.0; glLineStipple 16-bit, 0xFFFF default, continuous; glPolygonStipple 32×32; aliasing = undersampling; supersample=postfilter, area sample=prefilter; Nyquist fs=2fmax.
- **Ch5:** DDA float/drift vs Bresenham integer; Bresenham p₀=2Δy−Δx; midpoint circle p₀=1−r, 8-way, loop x≥y, =Bresenham circle; midpoint ellipse 4-way, 2 regions, switch 2ry²x≥2rx²y; discriminant B²−4AC; scan-line fill (SET+AEL, vertex 1 or 2, x+=1/m); boundary fill (border color) vs flood fill (interior color); 4- vs 8-connected; supersampling/area sampling/Pitteway-Watkinson.

---

*End of Chapters 3–5 cheat sheet — algorithm formulas verified against the textbook. Good luck!*

