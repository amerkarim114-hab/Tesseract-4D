<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# TESSERACT — four-dimensional shapes you can turn

Three regular polytopes rotating in four dimensions and projected into three: the 8-cell
(tesseract), the 5-cell and the 16-cell. Each rotation plane has its own live control, so you
can turn the shape through the fourth direction and watch the shadow fold through itself.

**Live:** https://amerkarim114-hab.github.io/Tesseract-4D/

## How it works

- A rotation in 4D happens in a plane, not around an axis: the sliders are named by pairs
  (XY, XW, YW, ZW) and each one applies its own 2×2 rotation matrix to that pair of coordinates.
- Projection is a perspective divide in the fourth coordinate: `scale = d / (d − w)`, applied to
  x, y and z. The 4D eye distance is a slider.
- Vertices are coloured by their w coordinate, so the parts nearest the 4D eye are drawn in cyan
  and the far parts in magenta.
- Geometry is generated, not loaded: the tesseract from the 16 sign combinations with edges
  between vertices differing in one coordinate; the 16-cell from the eight axis vertices with
  every non-antipodal pair joined; the 5-cell built recursively so every pair of vertices is the
  same distance apart.

## Stack

JavaScript (ES modules, no build step), Three.js r160, plain CSS custom properties for the two
themes, bilingual English / Arabic interface with a full right-to-left switch.

## Run it

Open `index.html`. The only network request is the Three.js module from unpkg.

---

Built by Amer Karim.
