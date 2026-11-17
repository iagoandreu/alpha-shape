# Alpha Shape

A Fusion 360 add-in that wraps the selected bodies — typically the margin cylinders
of screws and pins — in a **lofted solid**: sections perpendicular to a direction,
each one the outline of all the objects with the gaps between them closed, joined
by a loft.

## How to use

### Where the button is

Design workspace. The **Alpha Shape** button is placed in two panels:

- **Solid** tab > **Create** panel
- **Mesh** tab > **Create** panel

### Before you start

- You need the objects to wrap as bodies: solid, surface or mesh bodies. Typical
  objects are the margin cylinders around screws and pins of a guide.
- Optional: something that gives the direction of the sections - a planar face, a
  construction plane, a cylindrical face, a construction axis, a straight edge or a
  sketch line. Without it the tool uses the mean axis of the cylindrical faces of
  the selected solids, or, if there are none, the principal axis of the bodies.
- **External Python is required.** Fusion's own Python has no numpy, so the section
  maths runs in a separate Python 3 with **numpy** and **shapely**
  (`pip install numpy shapely`). The add-in uses the first interpreter that can
  `import numpy, shapely`, tried in this order:
  1. the path in the environment variable **`ALPHASHAPE_PYTHON`** (it must be set
     before Fusion starts);
  2. the path written in **`python_path.txt`** beside the installed add-in
     (`%APPDATA%\Autodesk\Autodesk Fusion 360\API\AddIns\AlphaShape\python_path.txt`),
     one line, the full path to `python.exe`;
  3. `%LOCALAPPDATA%\Programs\Python\Python310\python.exe`, then `Python311`,
     `Python312`, `Python313` in the same folder;
  4. `py -3.10`.

  If none works, Create and Preview stop with "No Python with numpy and shapely
  was found".

### Step by step

1. Click **Alpha Shape**.
2. **Bodies**: select every object to wrap (one or more).
3. **Direction** (optional): select a face, plane, axis, edge or sketch line. The
   sections are perpendicular to it. Leave it empty for the automatic direction.
4. Set **Closing radius**, **Planes** and **Range** (table below).
5. Tick **Preview** to see the section contours and the matching lines between
   them, drawn in blue, and a short report in the text box. The preview
   recomputes on every change, so it is off each time the dialog opens.
6. Adjust until the contours look right, then click **Create**.

| Input | Default | What it does |
|---|---|---|
| **Bodies** | none | The objects to wrap. Solid, surface or mesh bodies; one or more. |
| **Direction** | empty | Optional. Planar face or construction plane: its normal. Cylindrical face: its axis. Construction axis, straight edge or sketch line: its direction. Empty: mean axis of the cylinders among the bodies (principal axis of the bodies if there are no cylinders). |
| **Closing radius** | 3 mm (0 to 20, step 0.5) | In every section, gaps between the objects narrower than about twice this are filled with round arcs of this radius. 0 just unites the cuts. |
| **Planes** | 12 (2 to 400) | Number of section planes, evenly spaced along the range. |
| **Range** | Where every object is cut | **Where every object is cut**: only the stretch that every object crosses; parts that stick out stay outside the loft unless Join is on. **Whole extent of the objects**: end to end. |
| **Bottom offset** | 0 mm | Shortens the range at the low end. |
| **Top offset** | 0 mm | Shortens the range at the high end. |
| **Join the objects to the loft** | off | On: the selected solid bodies are joined to the loft (and kept as they are), so what sticks out of the range becomes part of one body. Surface and mesh bodies are not joined. |
| **Bridge planes that fall apart** | on | If a plane cuts objects that stay separate islands at the closing radius, that plane alone gets the smallest radius that joins it, plus 15 %. Off: Create refuses and tells you the radius that would join every plane. |
| **Preview** | off | Draws the contours and matching lines live and fills the text box. |
| **Hide the selected bodies afterwards** | off | Turns off the visibility of the selected bodies after Create. |

All values except Preview are remembered for the next time (`last_settings.json`
in the add-in folder).

### What you get

All in the **root component**:

- a hidden sketch **Alpha shape sections** with one closed fitted spline per
  section;
- a loft feature **Alpha shape loft**, which makes a new solid body named
  `Alpha shape r<radius> n<sections>`, for example `Alpha shape r3.00 n12`;
- with Join on: a combine feature **Alpha shape join**. The joined result keeps the
  loft body's name; the selected solids stay in the design.

The selected bodies are not changed (only hidden, if you asked for that).

### Checking the result

- The text box (with Preview on, and again the next time you open the dialog,
  headed `Last: "<body name>", <volume> mm3`) shows:
  - the direction used and why ("picked", "mean axis of the cylinders" or
    "principal axis of the bodies") with its vector;
  - the number of sections, the length they span in mm and the matching points
    per section;
  - how many mm of the objects lie outside the lofted range (and whether they
    were joined back in);
  - the smallest and largest section area in mm2;
  - warnings in bold: planes that cut nothing and were skipped, planes that fell
    apart and were bridged (with the radius each one got), and end planes that
    only grazed the objects and were dropped.
- Read the warnings. A bridged plane has a larger radius than the rest, so the
  envelope bulges there.
- Check the direction line. If the automatic direction is not the one you meant,
  pick one.
- Look at the loft from several sides for creases or twists, especially near the
  ends.
- Errors (loft refused, no Python, no shared range) appear in a message box.
  Unexpected errors are written to `AlphaShape.log` in the add-in folder.

### Where it fits

Use it once the planned screw and pin trajectories exist as margin cylinders:
it wraps them in one envelope solid. That envelope can then be
intersected with the bone (for example with Intersection Sketch) to get the guide
outline, or joined to a guide base before export for printing.

### Known limits

- Needs the external Python with numpy and shapely (see above).
- With **Where every object is cut**, the objects must share a stretch along the
  direction. If they do not, it stops with "no stretch of the direction cuts every
  object" - choose **Whole extent of the objects**.
- Over the whole extent, objects that end at different heights leave planes that
  cut only some of them. Those need large bridges and the loft can crease or fail.
- End planes that cut less than 5 % of the median section area are dropped; at
  least two planes must remain.
- Each section keeps only its outer contour. Holes inside a section are not kept.
- The result is a loft of splines: between planes it is smooth, not an exact
  envelope of the objects. More planes follow the objects more closely.
- The closing radius is capped at 20 mm.

## How

1. N planes perpendicular to the direction span the range.
2. Each plane cuts every body exactly (`TemporaryBRepManager.planeIntersection`; mesh
   bodies are sliced in the engine).
3. In each plane the cuts are united and **closed** with a disk of radius r (dilate
   r, erode r; shapely), and the outer contour is kept. Closing is the alpha hull
   of the cuts: it fills the gaps a disk of radius r cannot pass, with round arcs
   instead of the straight chords and corners of an alpha shape, so a spline through
   it does not ripple. Arcs are subdivided to a 0.002 mm chord error at any r.
4. Every contour is resampled to the same number of points by arc length, and each
   one is rotated to the cyclic shift that best matches the section below, so equal
   indices correspond and the loft does not twist.
5. The contours become closed fitted splines and a solid loft joins them; optionally
   the selected solids are joined in.

## Why "where every object is cut"

Objects that end at different heights leave planes that cut only some of them,
too far apart for the closing radius. On the margins of a distal radius case the three pins
(Ø 4 × 53 mm) run 13–20 mm past the screw margins (Ø 7.2 × 24–26 mm): over the
whole extent those planes needed 36 mm of bridging, the loft creased, and with 32
planes it failed outright. Over the 22.6 mm every margin crosses, the bridges
were 3.5–6 mm and 12 and 24 planes gave the same volume within 0.5 %; joining the
cylinders back in puts the protruding pins into the one body.

**Bridge planes that fall apart:** a plane whose cuts stay separate islands at the
closing radius gets its own radius — the least that joins it, plus 15 % so the
bridge is not a pinch — and the report lists them. Off, Create refuses and reports
the radius that would join every plane.

End planes that only graze a tilted cap (under 5 % of the median section area) are
dropped; the loft cannot use slivers.

## Measured

| | |
|---|---|
| two Ø 2.4 circles 6 mm apart | apart at r = 1; joined with a waist at r = 4; at r = 100, the hull less the waist's sag (0.36 mm²) |
| three test pins, one tilted 1.5° | solid of 3 faces after aligning the matching points (before: a crease where the start point jumped) |
| 12 margins of a distal radius case, shared range, 16 planes | one joined solid, 11 232 mm³; sections in 0.65 s |

## Fusion traps found here

- `planeIntersection` with a plane that misses the body **raises**
  (`InternalValidationError : result`), and the error stays pending and resurfaces
  on the next API call (`TemporaryBRepManager.get()` included). Only planes inside
  each body's own extent are asked for.
- `displayMeshes.bestMesh` raises `count > 0` on a body not drawn yet (hidden, or
  its document just activated); a coarse `createMeshCalculator` is used instead.
- `MeshBodies` has no `itemByName`; `BaseFeature.meshBodies` is a plain list.

## Install

```
powershell -ExecutionPolicy Bypass -File install.ps1
```

then in Fusion: Utilities › Add-Ins › Scripts and Add-Ins › Add-Ins › Alpha Shape ›
Run (tick *Run on Startup*). The engine needs a Python with numpy and shapely
(`pip install shapely`); the add-in looks for `ALPHASHAPE_PYTHON`, then
`python_path.txt` beside it, then the usual install folders, then `py -3.10`.

## Tests

```
py -3.10 tests/test_engine.py
```
