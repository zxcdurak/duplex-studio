# Duplex Studio

**Design both sides. Align once. Print and cut.**

Editor version: **2.0**.

A lightweight browser-based editor for creating double-sided paper objects from independent images — tickets, passes, cards and custom silhouettes. Arrange objects on a physical sheet, inspect both sides in 3D, check registration and print a two-page duplex layout.

[Quick start](#quick-start) · [Features](#features) · [Batch layout & import](#batch-layout-and-import) · [Back-side bleed](#back-side-bleed) · [Duplex printing](#duplex-printing) · [Technical details](#technical-details) · [Русский](README.md)

![Duplex Studio editor showing two synchronized A4 sheets and a selected ticket](docs/assets/editor.png)

*Actual editor screenshot with the built-in demo; the UI is currently in Russian. The screenshot uses the CSS 3D fallback.*

## Why Duplex Studio?

When printing a custom shape on both sides of paper, placing two images at the same coordinates is not enough. The reverse side must account for how the sheet is flipped, while its artwork should remain readable. Duplex Studio keeps a single object model and derives the reverse layout automatically.

![How the front layout maps to the reverse page and the finished paper object](docs/assets/duplex-layout.svg)

## Features

- **Two independent faces** — import PNG, WebP or JPG artwork; use transparency to define non-rectangular shapes.
- **Linked sheet editing** — move objects on either page; the other page follows automatically. Duplicate, rotate and center objects in millimetres.
- **Physical dimensions** — A3, A4, A5, Letter and custom sheets, portrait or landscape, safety margins and optional 1 mm snapping.
- **Cut outlines and crop marks** — derive the cut contour from the front alpha channel; choose contour, corner marks, both or hidden, with optional printing on the front page.
- **Batch layout** — add copies with a configurable gap or fill available sheet space.
- **Smart snapping** — align edges and centres to other objects and sheet margins, with adjustable tolerance and guides; hold Alt to bypass snapping.
- **Bulk import and drag & drop** — assign backs individually, or replace artwork by double-clicking a face.
- **Back-side bleed** — extend edge colours by 0–5 mm beyond the cut contour to help compensate for registration drift.
- **3D preview** — orbit around the selected object, switch faces or enable automatic rotation. CSS 3D fallback when Three.js is unavailable.
- **Registration** — see both sides through the sheet, add alignment marks and a 20 mm calibration scale, adjust back-page X/Y offsets.
- **Output and projects** — print from the browser, export a two-page 300 DPI PDF with jsPDF, or save and reopen a JSON project containing images and settings.

## Quick start

1. Download [`duplex-studio.html`](duplex-studio.html) from this repository and open it in a modern browser. The built-in demo loads automatically.
2. Select **Чистый лист** (clear sheet), then **Новый объект** (new object).
3. Upload front and back artwork using the right-hand panel or drop image files onto the workspace. For asymmetrical shapes, design the back as it should look when viewed from the back.
4. Set the object's dimensions in millimetres, position and rotation. Drag it on either sheet.
5. Select the paper size and the duplex flip edge, inspect **На просвет** (see-through), then choose **Печать** (print) or **PDF**.

No npm install, build step or application server is required. For an optional local HTTP server, run from the repository root:

```sh
python -m http.server 8000
```

Open `http://localhost:8000/duplex-studio.html`. Three.js and jsPDF are loaded from jsDelivr and need network access unless already cached. Browser printing and the CSS 3D fallback can work without these libraries.

### Inspect both sides

![Actual CSS 3D preview screenshots showing the front and back of the demo ticket at an angle](docs/assets/preview-both.png)

3D preview is for visual inspection only; rotating the preview does not change the placement on the print sheet.

## Batch layout and import

![Six tickets with synchronized reverse artwork, crop marks and bleed](docs/assets/batch-layout.png)

*Actual six-instance layout, 1.5 mm bleed and 4 mm gap.*

- **Тираж…** (batch layout): select an object, enter the total instance count (including the original) and gap, or fill available space. The original stays in place; only copies that fit are added.
- **Прилипание** (smart snapping): enable snapping and set the tolerance in millimetres. Guides appear during dragging; hold Alt to bypass snapping temporarily.
- **Импорт…** (import) or drag & drop: select several image files, assign an optional back image to each front, set the maximum width and add them to the sheet. Backs can be assigned later. Dropping a single file onto an existing object on the back sheet replaces its back artwork.
- **Double-click** an object on either sheet to open the corresponding face's file picker.

## Back-side bleed

![How back-side bleed reduces white edges caused by registration drift](docs/assets/bleed.svg)

Select an object and set **Вылет оборота под обрезку, мм** (back-side bleed) to 0–5 mm. A 1–2 mm test setting is a reasonable starting point. The algorithm extends edge colours beyond the front-derived cut contour without changing the front size. The 3D preview shows the trimmed object.

Bleed reduces the chance of white edges but cannot guarantee registration. Use it together with back-page X/Y offsets and leave adequate spacing. Enabling bleed constrains the back to the front-derived silhouette plus bleed even if ordinary clipping is disabled.

## Duplex printing

![See-through mode showing the reflected reverse artwork superimposed on the front](docs/assets/alignment.png)

1. Choose the same paper size, orientation and flip edge in Duplex Studio and the printer driver.
2. Print at **100% / actual size**. Disable fit-to-page, browser headers and footers; use no extra browser margins where available.
3. Enable duplex printing. The generated document contains page 1 (front) and page 2 (back). For manual duplex, follow the printer's paper-reinsertion instructions.
4. Choose the desired cut-line mode and enable front-page cut printing if needed. Enable registration marks and print a test sheet. Verify the 20 mm scale with a ruler and compare the marks through the paper.
5. If the back is displaced, adjust **Δ X / Δ Y** (back-page coordinates) and repeat the test. A positive X moves the back artwork right, and a positive Y moves it down when looking at the back page.

> [!IMPORTANT]
> The app computes placement but cannot control your printer's duplex settings or eliminate its mechanical registration errors. Check non-printable margins, rotation, scale and alignment before printing a batch.

## Technical details

![Client-side architecture from source images to object model, SVG layout, 3D preview and output](docs/assets/architecture.svg)

| Component | Responsibility |
| --- | --- |
| HTML, CSS, JavaScript | Interface and single-file application state |
| SVG | Sheet layout in millimetres, transforms, contours, registration and browser print rendering |
| Canvas 2D | Alpha contour extraction, preview textures and raster PDF pages |
| [Three.js r160](https://threejs.org/) + OrbitControls | WebGL two-face preview |
| CSS 3D | Offline / unavailable-WebGL fallback |
| [jsPDF 3.0.4](https://github.com/parallax/jsPDF) | Two-page PDF export |

### Coordinate mapping

For a sheet of width `W` and height `H`, an object centre `(x, y)`, angle `a`, and back-page calibration offsets `dx`, `dy`:

| Flip axis | Back centre | Back rotation |
| --- | --- | --- |
| Vertical (portrait long edge / landscape short edge) | `(W - x + dx, y + dy)` | `-a` |
| Horizontal (portrait short edge / landscape long edge) | `(x + dx, H - y + dy)` | `180° - a` |

Coordinates are in millimetres from the top-left corner of the corresponding page. The back's physical outline is reflected; its artwork is not automatically mirrored. The explicit mirror option can be used when desired.

### Image resolution and limitations

- The displayed effective DPI is calculated separately for each face from its pixel dimensions and placed image size. Different values do not imply different physical sizes.
- The jsPDF export rasterizes each entire page at 300 DPI; browser printing follows the browser and printer pipeline instead. Neither output can recover detail absent from the source image.
- The alpha contour is estimated on a reduced-resolution image (up to 240 px along its longest dimension). Check fine outlines before cutting; this is not a precision vector cutting workflow.
- JPG has no transparency. Use PNG or WebP with alpha for custom silhouettes.
- Automatic placement uses conservative bounding boxes rather than exact contour nesting. Batch layout, bulk import and reopening saved projects are limited to 150 objects; leave extra room for crop marks.
- The app is a single-sheet (two-page) layout tool, not a multi-sheet imposition engine or a 3D model exporter.
- Images and project data are processed in the browser. The application has no upload backend; external library requests still go to the CDN. Save projects explicitly as JSON.

## Repository structure

```text
duplex-studio/
├── duplex-studio.html
├── README.md
├── README.en.md
└── docs/
    └── assets/
        ├── editor.png
        ├── alignment.png
        ├── preview-both.png
        ├── batch-layout.png
        ├── bleed.svg
        ├── duplex-layout.svg
        └── architecture.svg
```

All README artwork uses relative paths. Screenshots are captured from the actual demo in Chromium; the SVG diagrams are documentation illustrations.

## Verification

The v2.0 documentation capture was checked in Chromium using CSS 3D: demo rendering, both-side/see-through views, front/back preview, a six-instance batch with 1.5 mm bleed and 4 mm gap, and two-page A4 browser print output. Three.js, jsPDF export and physical printer registration were not verified in this documentation check.
