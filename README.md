# Mosh Pit v1.2

**IPWEA stormwater pits and manholes, and Civilmart headwalls, as ACIS 3D solids, straight into CAD.**

Mosh Pit is a single-page tool that builds Queensland IPWEA stormwater pits and manholes,
and Civilmart precast headwalls, as **ACIS 3D solids in DXF** (R2010) for AutoCAD, Civil 3D
and BricsCAD.

**Live tool:** open `index.html` (on GitHub Pages it is the page at this folder's URL).
Everything runs in the browser: nothing is uploaded anywhere, it works offline once
loaded, and your last settings are remembered in the browser.

## What it builds

- Kerb inlet gully, lip in line (DS-063) with the DS-061 lintel and DS-062 grate & frame
- Kerb inlet gully, kerb in line (DS-060)
- Anti-ponding gully (DS-068)
- Field inlet pit (DS-050 style)
- Access chambers: circular (DS-010 table) and rectangular, with roof slab and access opening
- Optional circular or rectangular chamber under gully pits
- RS-080 kerb & channel transitions (barrier, semi-mountable, mountable)
- Pipe holes on any wall (square or skewed), pipe stubs, invert points
- Export as hollow concrete structure or solid envelope, in mm or m, as a block or
  plain solids at given coordinates, plus a 3DFACE mesh fallback
- Optional 2D plan view: the visible edges seen from straight above, as LINEs on their own
  layer in a `<block>_PLAN` block, inserted at elevation 0 whatever the level of the model
- Every 3D layer in the exported DXF is set not to plot; only the plan view layer plots

## Headwalls (Civilmart)

Switch the panel to **Headwalls** to build Civilmart precast headwalls (catalogue pp.30–31):

- **Q-Seal** HWQS-37C to HWQS-10C and the TMR unit HWP1-12C-TMR, from the catalogue
  A–G dimensions: double back wall with a 250 pour void, splayed wings, apron
- **Pipe headwalls** HWP1 (heavy duty) and HWPL1 (light duty): the catalogue gives only the
  pipe size and cut-out, so the body is the same-size Q-Seal envelope with a single back wall
  and these are marked indicative
- Optional pipe stub sitting on the cut-out invert, snap points at the pipe invert, cut-out
  invert and apron top, base point at the pipe invert or the underside on the back face

## Rebuilding from source

The sources are in `src/`. With Node and Python 3:

```
cd src
npm install
python3 build.py      # writes ../index.html
```

## Notes

Dimensions follow the IPWEA Queensland standard drawings as interpreted for this tool.
Check the output against the current standard drawings, the project drawings and the
local council's requirements before relying on it. Not affiliated with or endorsed by IPWEA or Civilmart.

## Third-party

The geometry kernel is [manifold-3d](https://github.com/elalish/manifold) 3.5.5,
Apache License 2.0 (see `LICENSE-manifold-3d.txt`), bundled inside `index.html`.

---

Created by James Blyth using Claude.
