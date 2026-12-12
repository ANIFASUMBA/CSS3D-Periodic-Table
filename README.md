# 3D Interactive Periodic Table

An interactive 3D periodic table of all 118 chemical elements built with Three.js (`CSS3DRenderer` and `CSS3DObject`), Tween.js animations, and `TrackballControls`.

## Features

* **All 118 Elements:** Displays each element's atomic number, symbol, name, atomic mass, and category-tinted styling.
* **Four Morphing Layouts:** Smoothly transition between **table**, **sphere**, **helix**, and **grid** views using the top navigation bar.
* **Interactive 3D Camera & Auto-Rotation:** Drag to orbit, scroll to zoom, and enjoy gentle horizontal rotation when viewing the **sphere**, **helix**, or **grid** layouts.
* **Responsive Viewport:** Automatically adjusts camera aspect ratio and renderer dimensions when the window is resized.

## How to Run

1. Save the code as an `.html` file (for example, `index.html` or `codeme.html`).
2. Open the file in a modern web browser or serve it with a local server such as VS Code's **Live Server**.
3. Drag to rotate, scroll to zoom, and click **table**, **sphere**, **helix**, or **grid** to switch arrangements.

## Customization

* **Element data & group colors:** Update entries in the `table` array or tweak `categoryColors` in the `<script type="module">` block.
* **Layout spacing & radius:** Adjust the coordinates in `targets.table`, `targets.sphere` (`850` radius), `targets.helix` (`900` radius and vertical spacing), or `targets.grid`.
* **Transition speed & rotation:** Modify the duration passed to `transform(...)` or change `rootGroup.rotation.y += 0.004` inside `animate()`.

## Built With

* HTML5 & CSS3
* JavaScript (ES Modules)
* [Three.js](https://threejs.org/) (`CSS3DRenderer`, `CSS3DObject`, `TrackballControls`)
* [Tween.js](https://github.com/tweenjs/tween.js)
