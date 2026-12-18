# NMEC Virtual Gallery: Egypt After Dark

An interactive 3D and AR museum website inspired by the **National Museum of Egyptian Civilization (NMEC)** in Cairo. Five real 3D scans of artifacts from Ancient, Coptic and Islamic Egypt float under a spotlight. You can turn them, read their stories, and place them in your own room with augmented reality.

**Live site:** [add your live URL here, e.g. https://yourdomain.com/nmec-gallery/]

> Student project. Not the official website of the museum.

## Pages

| Page | File | What it does |
|---|---|---|
| Home | `index.html` | Hero with the floating coffin of Sennedjem, about the museum, the three eras, featured objects, how AR works, FAQ, visit and newsletter |
| Showroom | `artifacts.html` | One object at a time under a spotlight, with arrows, thumbnails and a grid of every object |
| Artifact pages (×5) | `artifact-*.html` | Same template for every object: 3D viewer, key facts, story, why it matters, AR, credits, previous/next |

## How to use AR

AR works on phones and tablets only:

- **iPhone / iPad:** open the site in **Safari** (iOS 12 or later). Tap **View in your room** and the object opens in AR Quick Look.
- **Android:** open the site in **Chrome** on a phone that supports **Google Play Services for AR (ARCore)**. Tap **View in your room**.
- Allow camera access, point the camera at the floor or a table, and move slowly until the object appears. Objects are shown at roughly their real size (`ar-scale="fixed"`).
- On a laptop or desktop the AR button is hidden, but every model can still be turned and explored in 3D.

## Built with

- **HTML5** for structure
- **CSS3** for styling, with three breakpoints: mobile up to 767px, tablet from 768px to 1023px, and desktop from 1024px
- **Vanilla JavaScript** with no frameworks, written in `<script>` tags at the bottom of each page
- **[`<model-viewer>`](https://modelviewer.dev/)** for 3D and AR, using `ar`, `ar-modes="webxr scene-viewer quick-look"` and `camera-controls`. On Apple devices, the USDZ file is generated automatically.
- **Blender** to clean, scale and compress the scans, and to render the card images and the coffin film

## JavaScript features

- **Data-driven content:** all artifact data (name, era, material, origin, date, story, path to the 3D model) is stored in an array of objects called `ARTIFACTS`. The cards, the showroom and all five artifact pages are generated from it.
- **Showroom:** arrows, thumbnails and the keyboard arrow keys switch objects. The light dims while the next model loads.
- **3D viewer:** the models sway gently so their decorated side stays in view. You can turn the sway off or reset the camera.
- **UI interactions:**
  - Burger menu
  - FAQ accordion
  - "Read the full story" show/hide
  - AR guide modal popup
  - Newsletter form with validation
  - Scroll reveals
  - The Blender film plays only while it is on screen

## Folder structure

```
index.html, artifacts.html, artifact-*.html
css/style.css
assets/models/    .glb 3D models
assets/images/    cut-out renders of each model
assets/video/     Blender film of the coffin of Sennedjem
assets/icons/     favicon
```

## Viewing it locally

The 3D models only load when the site is served from a web server, not when `index.html` is opened directly. Use the **Live Server** extension in VS Code, or run `python3 -m http.server` in this folder and open `http://localhost:8000`.

## 3D model credits

All models come from Sketchfab and were cleaned, scaled to real size and compressed in Blender:

- **Outer Coffin of Sennedjem** by ARVR, CC BY-NC-SA 4.0
- **Baker NMEC** by pmanuelian, CC BY-NC-SA 4.0
- **Coptic Textile** by sfsheath, CC BY 4.0
- **Coptic Funerary Stela (EC519)** by TheEgyptCentre, CC BY 4.0
- **Door Panel, 14th century** by the Minneapolis Institute of Art, CC0

Fonts: Bodoni Moda and Manrope (Google Fonts).
# Museum
