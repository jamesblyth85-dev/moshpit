# Mosh Pit v1.0

**IPWEA stormwater pits and manholes as ACIS 3D solids, straight into CAD.**

Mosh Pit is a single-page tool that builds Queensland IPWEA stormwater pits and manholes
as **ACIS 3D solids in DXF** (R2010) for AutoCAD, Civil 3D and BricsCAD.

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
local council's requirements before relying on it. Not affiliated with or endorsed by IPWEA.

## Third-party

The geometry kernel is [manifold-3d](https://github.com/elalish/manifold) 3.5.5,
Apache License 2.0 (see `LICENSE-manifold-3d.txt`), bundled inside `index.html`.

---

Created by James Blyth using Claude.
