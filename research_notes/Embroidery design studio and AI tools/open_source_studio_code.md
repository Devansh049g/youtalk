# Open-source and developer libraries for a browser garment design studio (hoodie, tee, kurti, shirt) with embroidery-style decoration

Research date: 14 Dec 2026. Version, date and licence data for npm packages come straight from the npm registry (registry.npmjs.org), read live on 14 Dec 2026. Other facts come from web search results; their snippets are cited.

Access limits during this research (they affect confidence):
- The GitHub API was blocked in this session, so **GitHub star counts and last-commit dates could not be read directly**. npm "last publish" dates are used as the maintenance signal instead.
- These sites could not be fetched directly (blocked by the session network): polotno.com, pqina.nl, tldraw.dev, img.ly and cdn.jsdelivr.net. Their prices come from search-result snippets of the official pages and from aggregators. Where those disagree, it is flagged.
- Code snippets below are my own illustrative syntheses of the documented APIs, not copied from a source. They are labelled as inferences.

## 1. 2D canvas editors: maintenance, licence, price, features, CDN use

### Takeaway
Fabric.js 7.x (MIT) remains the best drop-in upgrade for a single-file HTML studio:
- It has text-on-path (still marked beta), custom fonts through CSS @font-face, image upload, object layers, and native SVG and PNG export.
- Konva 10.x (MIT, updated weekly) is the main free alternative. It has a TextPath shape but weaker SVG export.

The commercial SDKs differ in how they are bought and what they need:
- Polotno: about $249–$899+/month, quote-based.
- IMG.LY CE.SDK: sales-quoted.
- tldraw: $6,000 for teams under 10 people, otherwise a watermark is required.
- Polotno, CE.SDK and tldraw all expect React or a framework and a bundler.
- Pintura is an image editor, not a layout editor (about $179/yr personal).

### Cited Findings

**Live npm registry data (read 14 Dec 2026)**

| Package | Latest version | Published | Licence field |
|---|---|---|---|
| `fabric` | 7.4.0 | 2026-05-18 | MIT |
| `konva` | 10.14.0 | 2026-12-09 | MIT |
| `react-konva` | 19.3.2 | 2026-10-15 | MIT |
| `paper` (Paper.js) | 0.17.0 | 2026-11-03 | MIT |
| `tldraw` | 5.7.0 | 2026-12-02 | "SEE LICENSE IN LICENSE.md" (proprietary SDK licence) |
| `polotno` | 4.26.0 | 2026-12-07 | "SEE LICENSE IN LICENSE.md" (commercial) |
| `@cesdk/cesdk-js` (IMG.LY CreativeEditor SDK) | 1.88.0 | 2026-12-08 | "SEE LICENSE IN LICENSE.md" (commercial) |
| `@pqina/pintura` | 8.101.1 | 2026-11-17 | points to pqina.nl/pintura/license (commercial) |
| `@excalidraw/excalidraw` | 0.18.1 | 2026-04-20 | MIT |

Sources: https://registry.npmjs.org/fabric, https://registry.npmjs.org/konva, https://registry.npmjs.org/react-konva, https://registry.npmjs.org/paper, https://registry.npmjs.org/tldraw, https://registry.npmjs.org/polotno, https://registry.npmjs.org/@cesdk/cesdk-js, https://registry.npmjs.org/@pqina/pintura, https://registry.npmjs.org/@excalidraw/excalidraw

**Package entry points and peer dependencies (npm `latest` manifests)**
- `polotno` main entry is `polotno-app.js`. Its peer dependencies are `react`, `react-dom` and `@blueprintjs/core/icons/select`, so it is a React app.
- `tldraw` peer dependencies are `react` and `react-dom`.
- `@cesdk/cesdk-js` has optional peer dependencies on vue, react and @angular, and its unpacked package size is about 147 MB (WASM engine plus assets).
- `@pqina/pintura` has no peer dependencies and a `browser` entry of `pintura.js`.
- `fabric` ships an ES module `./dist/index.mjs` and has no peer dependencies.
- `konva` main entry is `./lib/index.js` and its peer dependencies are Node-canvas only.
- `paper` main entry is `dist/paper-full.js`.

Sources: https://registry.npmjs.org/polotno/latest, https://registry.npmjs.org/tldraw/latest, https://registry.npmjs.org/@cesdk/cesdk-js/latest, https://registry.npmjs.org/@pqina/pintura/latest, https://registry.npmjs.org/fabric/latest, https://registry.npmjs.org/konva/latest, https://registry.npmjs.org/paper/latest

**Fabric.js text on path and SVG export**
- Fabric has an official "Text on path" demo, but the demo page calls text on path an unfinished feature — [fabricjs.com demo](https://fabricjs.com/demos/text-on-path)
- The fabric 7.4.0 source comment marks path text as "BETA", including SVG import/export — [fabric@7.4.0 Text.ts](https://cdn.jsdelivr.net/npm/fabric@7.4.0/src/shapes/Text/Text.ts)
- Changelog fixes:
  - 6.6.x fixed "Svg export for text on a path #10284" — [fabric 6.7.1 CHANGELOG](https://unpkg.com/fabric@6.7.1/CHANGELOG.md)
  - 7.2.0 fixed "Double offset when exporting SVG after setting deltaY in Text" — [fabric 7.4.0 CHANGELOG](https://cdn.jsdelivr.net/npm/fabric@7.4.0/CHANGELOG.md)
  - A 7.3.1 spec test sets `text.path` and asserts that `toSVG()` output changes, so path-text SVG export is under test in v7 — [fabric 7.3.1 Text.spec.ts](https://cdn.jsdelivr.net/npm/fabric@7.3.1/src/shapes/Text/Text.spec.ts)
- FabricText API reference — [fabricjs.com API](https://fabricjs.com/api/classes/fabrictext/)
- Community 3D clothes configurators pair a Fabric.js canvas (the design surface, with drag, scale and rotate controls) with a three.js T-shirt mesh — [three.js forum: 3D clothes configurator](https://discourse.threejs.org/t/3d-clothes-configurator/60156.md); [three.js forum: Fabric.js texture areas for T-shirt customization](https://discourse.threejs.org/t/how-to-map-pre-defined-texture-areas-on-a-3d-mesh-using-fabric-js-for-t-shirt-customization/70017)

**Polotno pricing**
The official page is quote-based. It says pricing depends on scope and volume, "from low hundreds to 20-30k+ for enterprise." Third-party listings disagree with each other:

| Source | Figure | Note |
|---|---|---|
| [Slashdot](https://slashdot.org/software/p/Polotno-SDK/) | "Grass Roots" licence $249/month for qualifying small teams; self-serve from $899/month | |
| [xpay.sh](https://www.xpay.sh/saas-pricing/polotno-tool/) | $249/mo | dated 2026-05-09 |
| [Toolradar](https://toolradar.com/tools/polotno/pricing) | $199–$399/month | low confidence, possibly outdated |
| [SaaSworthy](https://www.saasworthy.com/product/polotno-tool/pricing) | $100 and $200/month | |

Official pricing page: [Polotno pricing](https://polotno.com/pricing); see also [Polotno pricing update](https://polotno.com/sdk/pricing-update).

Trial length is also contested: 100 days according to Toolradar, 30 days according to Starter Story (2023 data) — [Starter Story](https://www.starterstory.com/businesses/polotno/monetization).

**IMG.LY CreativeEditor SDK (CE.SDK)**
- No published price. Pricing is custom and runs through "Contact Sales" — [IMG.LY pricing](https://www.img.ly/pricing); [Spotsaas](https://www.spotsaas.com/product/creativeeditor-sdk/pricing)
- An xpay audit (2026-05-06) found that every path routes to sales, with no self-serve checkout — [xpay](https://www.xpay.sh/saas-pricing/creativeeditor-sdk/)
- IMG.LY markets a print-on-demand use case — [img.ly print-on-demand](https://img.ly/use-cases/ai-editor/print-on-demand.md)

**tldraw licence**
- The "Made with tldraw" watermark must stay visible under the free licence, and that licence can be used commercially — [tldraw community license](https://tldraw.dev/community/license)
- Licence types: a 100-day trial, a commercial licence (no watermark), and a discretionary hobby licence (watermark stays) — [tldraw license key docs](https://tldraw.dev/sdk-features/license-key)
- Production use needs a licence key — [tldraw FAQ](https://tldraw.dev/faq)
- Price: a fixed $6,000 for teams of fewer than 10 people; otherwise it varies — [tldraw plans](https://tldraw.dev/get-a-license/plans)

**Pintura (PQINA)**
- Personal licence: $179/yr for a single domain; $249/yr with video editing.
- Developer licence: from $749/yr.
- Development Team licence: a store page shows $850/yr for 5 developers up to $4,750/yr for 40. The same page also shows an unlabelled $1,250 figure, so the 5-developer price is ambiguous.
- Enterprise: custom pricing.
- If the subscription lapses you keep using the editor but get no updates.

Sources: [Pintura pricing](https://pqina.nl/doka/pricing/); [Pintura store](https://store.pqina.nl/buy/f5015cd8-63ad-46ab-ae99-716fcff775db); [Pintura licence](https://pqina.nl/pintura/license/)

### Inferences

**Rough comparison for this use case** (my assessment from the facts above; feature claims for Konva and Paper.js come from my general knowledge of their documented APIs, not verified in this session):

| Library | Licence / cost | Text on path | Custom fonts | Image upload | Layers / z-order | Undo | SVG export | PNG export | No-build CDN use |
|---|---|---|---|---|---|---|---|---|---|
| Fabric.js 7.4 | MIT, free | Yes (beta) | Yes (@font-face, then render) | Yes (`FabricImage.fromURL`) | Yes (object stack) | DIY (JSON snapshots) | Yes, native `toSVG()` | Yes | Yes (UMD/ESM build; not verified this session) |
| Konva 10.14 | MIT, free | Yes (`Konva.TextPath`) | Yes | Yes | Yes (Layer/Group) | DIY | Weak or none (raster-first) | Yes | Yes (single `konva.min.js`) |
| Paper.js 0.17 | MIT, free | DIY (place glyphs along a path) | Limited | Yes (Raster) | Yes | DIY | Yes, strong (`exportSVG`) | Yes | Yes (`paper-full.js`) |
| Polotno 4.26 | Commercial, ~$249–$899+/mo, quote | Yes (curved text) | Yes | Yes | Yes | Built-in | Yes | Yes | Needs React/bundler (peer deps) |
| IMG.LY CE.SDK 1.88 | Commercial, sales quote | Yes | Yes | Yes | Yes | Built-in | PDF/PNG mainly | Yes | Large (~147 MB package); framework or ESM |
| Pintura 8.101 | Commercial, $179/yr personal | No (image annotation only) | Limited | Yes | Annotation layer only | Yes | No | Yes | Yes (no peer deps) |
| tldraw 5.7 | Watermark or $6k+ | No | Limited | Yes | Yes | Built-in | Yes | Yes | React only |

- For a small label with an existing single-file SVG studio, Fabric.js 7 is the lowest-friction step up. It can import the existing SVG garments (`loadSVGFromString`), export customer designs back to SVG for production, and needs no licence fees.
- Konva is the stronger pick if the team moves to React (react-konva 19 tracks React 19).
- Paper.js is attractive because its vector maths (boolean ops, offsetting) could generate satin columns or stitch paths. It is not a ready-made customer editor.
- Polotno and CE.SDK only pay off if the label wants a Canva-like full editor and can afford roughly $3,000–$11,000+/yr. At an assumed ₹88 per USD (my assumption, not sourced), $249/mo is about ₹21,900/mo and $899/mo is about ₹79,000/mo. Pintura personal ($179) is about ₹15,750/yr.
- tldraw and Excalidraw are whiteboard tools and a poor fit for product decoration.

### Gaps
- GitHub stars and last-commit dates for fabric.js, konva, paper.js, tldraw and polotno-studio could not be read (GitHub API blocked). npm publish dates above are the substitute.
- Official CDN paths (e.g. `fabric/dist/index.min.js`, `konva/konva.min.js`) could not be HTTP-checked because jsdelivr was blocked.
- Whether Polotno still ships a no-React standalone bundle (historically `polotno.bundle.js` with `createPolotnoApp`) could not be verified. The npm manifest only shows the React entry.
- No official INR pricing was found for any SDK.
- Polotno's actual 2026 price list was not verifiable (official page fetch blocked, aggregators conflict).

## 2. 3D garment configurators: engines, decals and canvas textures, normal maps, minimal example, phone limits

### Takeaway
Two engines fit a no-build page:
- **three.js r187** loaded through an ES-module importmap is the most flexible.
- **Google `<model-viewer>` 4.4** is the simplest: one script tag, with texture swapping through `createTexture`/`setTexture`.

React projects use react-three-fiber 9 with drei 10 (`<Decal>`, `useGLTF`), but that requires React and a bundler.

There are two ways to put a design on a hoodie:
- **CanvasTexture on a UV-mapped garment**: draw the 2D design into the garment's UV print zone. This is better for sleeves and curved parts.
- **DecalGeometry/drei Decal**: a planar projection that stretches on curves.

On phones, keep the scene to roughly 100–200 draw calls and textures at 2K (about 16 MB VRAM each, versus 64 MB at 4K).

### Cited Findings

**Live npm registry data**

| Package | Latest version | Published | Licence |
|---|---|---|---|
| `three` | 0.187.0 (r187) | 2026-10-30 | MIT |
| `@react-three/fiber` | 9.8.2 | 2026-10-14 | MIT |
| `@react-three/drei` | 10.7.9 | 2026-09-25 | MIT |
| `@babylonjs/core` | 9.40.0 | 2026-12-14 | Apache-2.0 |
| `@google/model-viewer` | 4.4.0 | 2026-10-09 | Apache-2.0 |
| `playcanvas` | 2.24.4 | 2026-12-09 | MIT |

- drei's peer dependencies are `react`, `react-dom`, `three` and `@react-three/fiber`.
- model-viewer's main entry is `dist/model-viewer.min.js` and it lists `three` as a peer dependency.
- The `babylonjs` UMD package ships `babylon.js`.

Sources: https://registry.npmjs.org/three, https://registry.npmjs.org/@react-three/fiber, https://registry.npmjs.org/@react-three/drei, https://registry.npmjs.org/@babylonjs/core, https://registry.npmjs.org/@google/model-viewer, https://registry.npmjs.org/playcanvas, https://registry.npmjs.org/babylonjs/latest

**Decal vs canvas texture**
- The official three.js "decal splatter" example is the standard reference for projecting decals. A September 2025 community tutorial covers DecalGeometry with raycasting on a GLTF model — [three.js forum: Painting with Decals](https://discourse.threejs.org/t/three-js-tutorial-painting-with-decals/87204)
- The recommended way to put text or images on a model is to draw onto a 2D canvas, wrap it in `CanvasTexture`, and use that as the decal or material map (set `needsUpdate` after redraws) — [three.js forum](https://discourse.threejs.org/t/what-is-the-best-approach-for-adding-text-images-to-an-object/13997.md); [three.js forum: apply text over a mesh](https://discourse.threejs.org/t/apply-text-over-a-mesh/13257); [three.js forum: canvas texture for configurator materials](https://discourse.threejs.org/t/use-canvas-texture-for-3d-configurator-materials/63400)
- DecalGeometry projects in a plane, so it stretches on curved garment areas such as sleeves. Users ask for UV-based projection instead — [three.js forum: decal projection on clothes](https://discourse.threejs.org/t/image-projection-by-decal-geometry-on-clothes-3d-model-uv-projection/61806). The algorithm has not been substantially updated to avoid this distortion — [three.js forum: distorted decal texture](https://discourse.threejs.org/t/distorted-decal-texture/18442)
- One forum thread is about keeping a 3D shirt in sync with the 2D template while editing — [three.js forum: 3d shirt configurator issues](https://discourse.threejs.org/t/3d-shirt-configurator-issues-dynamic-change-in-3d-model-as-changes-in-2d-template/70131)
- Exporting DecalGeometry to glTF can throw errors — [three.js forum](https://discourse.threejs.org/t/export-decalgeometry-to-gltf-file-get-error/53112)

**drei `<Decal>`**
- The official docs show a `Decal` placed as a child of a mesh, or given a `mesh` ref — [drei docs: Decal](https://drei.docs.pmnd.rs/abstractions/decal)
- Community shirt components load a baked GLB with `useGLTF`, take the shirt `nodes`/`materials`, and render `<Decal>` with a `useTexture` logo — [three.js forum: Pivot controls](https://discourse.threejs.org/t/pivot-controls-displacing-model/65666); [three.js forum: images and text on model](https://discourse.threejs.org/t/best-way-to-render-images-text-on-model-textures-decals-etc/48608)
- There is a forum thread on adding drag, scale and rotate controls to decals — [three.js forum](https://discourse.threejs.org/t/adding-draggable-controls-to-adjust-decal-position-scale-and-rotation-in-three-js/65462)

**model-viewer textures**
- You cannot construct a Texture yourself. You must create one with `createTexture` (or reuse one from another TextureInfo) — [model-viewer 4.2.0 api.d.ts](https://cdn.jsdelivr.net/npm/@google/model-viewer@4.2.0/lib/features/scene-graph/api.d.ts)
- The pattern used in the test suite is `element.createTexture(url)`, then `model.materials[0].pbrMetallicRoughness.baseColorTexture.setTexture(texture)` — [texture-info spec](https://cdn.jsdelivr.net/npm/@google/model-viewer@4.2.0/src/test/features/scene-graph/texture-info-spec.ts)
- Official example of swapping variants and materials — [modelviewer.dev scenegraph examples](https://modelviewer.dev/examples/scenegraph/)
- A third-party summary mentions a `createCanvasTexture()` method. This is **unverified** in official docs — [Tessl summary](https://tessl.io/registry/tessl/npm-google--model-viewer/files/docs/scene-graph.md)

**Mobile performance**
- PlayCanvas suggests 100–200 draw calls as a rough target for low-end mobile — [PlayCanvas optimisation guidelines](https://developer.playcanvas.com/user-manual/optimization/guidelines/)
- Threekit cites about 6,000 draw calls per second on some mobiles, which is about 200 per frame at 30 fps. Textures are decoded to full resolution on the GPU whatever their download size — [Threekit performance guidelines](https://community.threekit.com/learn/workflows/best-practices/performance-considerations)
- A 4096² texture uses about 64 MB of uncompressed VRAM; a 2K texture uses about 16 MB (secondary source) — [threejs-graphics-optimizer skill page](https://skills.sh/ovachiever/droid-tings/threejs-graphics-optimizer)
- For configurators, join meshes and use fewer unique materials to cut draw calls — [Soft8Soft docs](https://soft8soft.com/docs/manual/en/introduction/Optimizing-WebGL-performance.html)
- Anecdotal case study: merging meshes cut draw calls from 387 to 42 and mobile frame rate rose from about 10 to about 30 fps — [Hyperyond blog](https://hyperyond-website.pages.dev/blog/webgl-performance-optimization-2025)
- Threads on mobile performance and texture memory — [three.js forum: mobile performance](https://discourse.threejs.org/t/problems-with-performance-on-mobile-devices/23734); [three.js forum: texture performance](https://discourse.threejs.org/t/texture-performance/24297)

### Inferences

**Recommended route for a no-build single HTML file:** three.js through an importmap, a UV-mapped hoodie GLB, and the existing studio's SVG/Fabric canvas used as a live `CanvasTexture`. Illustrative snippet, synthesised from the documented APIs above, not copied:

```html
<canvas id="design" width="2048" height="2048" hidden></canvas>
<script type="importmap">
{ "imports": {
  "three": "https://cdn.jsdelivr.net/npm/three@0.187.0/build/three.module.js",
  "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.187.0/examples/jsm/" } }
</script>
<script type="module">
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));   // cap for phones
renderer.setSize(innerWidth, innerHeight);
document.body.appendChild(renderer.domElement);
const scene = new THREE.Scene();
scene.environment = new THREE.PMREMGenerator(renderer).fromScene(new RoomEnvironment()).texture;
const camera = new THREE.PerspectiveCamera(35, innerWidth/innerHeight, 0.1, 50);
camera.position.set(0, 0.2, 2.4);
new OrbitControls(camera, renderer.domElement);

// 2D design surface (Fabric/Konva/your SVG rasterised here), laid out in the GLB's UV space
const designCanvas = document.getElementById('design');
const designTex = new THREE.CanvasTexture(designCanvas);
designTex.flipY = false;                       // glTF UV convention
designTex.colorSpace = THREE.SRGBColorSpace;

new GLTFLoader().load('hoodie.glb', (gltf) => {
  gltf.scene.traverse((o) => {
    if (o.isMesh && o.name === 'Body') {       // mesh name depends on the model
      o.material.map = designTex;              // base fabric colour + artwork baked into one canvas
      o.material.normalMap ??= null;           // add a knit/embroidery normal map here (section 5)
    }
  });
  scene.add(gltf.scene);
});

// call after every edit in the 2D editor, e.g. fabricCanvas.on('after:render', ...)
window.refreshGarment = () => { designTex.needsUpdate = true; };
renderer.setAnimationLoop(() => renderer.render(scene, camera));
</script>
```

**Decal alternative** for logos at a clicked point:
```js
import { DecalGeometry } from 'three/addons/geometries/DecalGeometry.js';
const geo  = new DecalGeometry(hoodieMesh, hit.point, orientation, new THREE.Vector3(0.2, 0.2, 0.2));
const mat  = new THREE.MeshStandardMaterial({ map: logoCanvasTex, normalMap: stitchNormal,
             transparent: true, polygonOffset: true, polygonOffsetFactor: -4, depthWrite: false });
scene.add(new THREE.Mesh(geo, mat));
```

**React route (needs Vite or similar):**
```jsx
const { nodes, materials } = useGLTF('/hoodie.glb');
const logo = useTexture('/logo.png');
<mesh geometry={nodes.Body.geometry} material={materials.Fabric}>
  <Decal position={[0, 0.04, 0.15]} rotation={[0,0,0]} scale={0.15} map={logo} />
</mesh>
```

- **model-viewer** is the lowest-effort "spin the hoodie" upgrade. It is one `<script type="module">` tag plus a `<model-viewer src="hoodie.glb" ar>` element. Re-skin it by exporting the 2D canvas to a data URL, then calling `createTexture` and `setTexture`. It is less suited to per-frame live editing because each change re-uploads an image. Its AR (Scene Viewer / Quick Look) is a bonus for mobile shoppers.
- **Babylon.js 9** (Apache-2.0, `babylon.js` UMD) and **PlayCanvas 2.24** (MIT) are capable and CDN-loadable, but bring no specific advantage for garments over three.js. PlayCanvas's hosted editor is a separate commercial product.
- **Phone budget for a hoodie scene:**
  - 1 garment mesh, about 20–60k triangles
  - 1–3 materials
  - 2048² design canvas and a 2048² normal map; avoid 4096² on phones
  - `setPixelRatio` capped at 2
  - KTX2/Draco compression on the GLB

### Gaps
- No official three.js or pmndrs hoodie-specific example was found. The pmndrs "shirt configurator" sandbox exists, but its URL was not confirmed in this session.
- No authoritative per-device texture or VRAM ceiling was found. Numbers above are rules of thumb; test with `renderer.info.render.calls`.
- Whether model-viewer 4.4 has a first-class canvas-texture API was not confirmed.

## 3. Open-source example repos and tutorials for 3D T-shirt and hoodie customisers

### Takeaway
Almost all open-source "3D shirt customiser" repos are forks or variants of the JavaScript Mastery `project_threejs_ai` pattern: React, R3F, drei Decal, Valtio and OpenAI/DALL·E logos. It has about 960–984 stars and **no clear licence**, so it is a learning reference, not code to copy into a commercial product. No maintained, permissively licensed hoodie or kurti configurator was found.

### Cited Findings
- `adrianhajdin/project_threejs_ai`: SourcePulse lists 984 stars and says the README states no explicit licence — [SourcePulse](https://www.sourcepulse.org/projects/1849631). Ecosyste.ms lists 960 stars, 291 forks and 46 open issues in a snapshot about five months old — [ecosyste.ms](https://awesome.ecosyste.ms/projects/github.com%2Fadrianhajdin%2Fproject_threejs_ai)
- `xosnrdev/threejs-shirt-customizer`: React-Fiber, Valtio, Three.js, Framer Motion and Canvas, with a real-time 3D preview — [GitHub](https://github.com/xosnrdev/threejs-shirt-customizer)
- `Bodykudo/Fabriqo`: R3F and Framer Motion, with a Node/Express and OpenAI back end — [GitHub](https://github.com/Bodykudo/Fabriqo)
- `paul-daniel/react-shirt-sculpt`: React, TypeScript, Tailwind and Three.js, with an Express AI back end and a live demo — [GitHub](https://github.com/paul-daniel/react-shirt-sculpt)
- `AxelothLeohryn/react-ai-shirt-designer`: R3F, drei, Valtio and Express; supports uploads and AI logos and textures — [GitHub](https://github.com/AxelothLeohryn/react-ai-shirt-designer)
- `Footprintarts/ThreeJS-Kit-Customizer`: football kit customiser on R3F and drei. Its README says "educational and personal use only", which conflicts with its "open-source" claim — [GitHub](https://github.com/Footprintarts/ThreeJS-Kit-Customizer)
- Other variants found:
  - [accodes21/tshirt3d](https://github.com/accodes21/tshirt3d)
  - [GoingGenius/Tshirtthree](https://github.com/GoingGenius/Tshirtthree)
  - [yoseflakew25/3d-tshirt-customizer](https://github.com/yoseflakew25/3d-tshirt-customizer)
  - [RikasMRM/Tee3D.ai](https://github.com/RikasMRM/Tee3D.ai)
  - [mahmudhmh/3DShirty-threejs-DALL.E](https://github.com/mahmudhmh/3DShirty-threejs-DALL.E)
  - [Ulrich-Tonmoy 3d-t-shirt-customizer](https://github.com/Ulrich-Tonmoy/react-web-apps/blob/main/3d-t-shirt-customizer)
  - [shubhojit-mitra-dev/tshirt-customizer](https://awesome.ecosyste.ms/projects/github.com%2Fshubhojit-mitra-dev%2Ftshirt-customizer)
  - [basedhound/3d-tshirts_app_react](https://awesome.ecosyste.ms/projects/github.com%2Fbasedhound%2F3d-tshirts_app_react)
- Tutorials and threads:
  - three.js forum "Painting with Decals" (Sep 2025) — [link](https://discourse.threejs.org/t/three-js-tutorial-painting-with-decals/87204)
  - "3D clothes configurator" (Fabric.js with three.js) — [link](https://discourse.threejs.org/t/3d-clothes-configurator/60156.md)
  - Fabric.js texture areas for T-shirt customisation — [link](https://discourse.threejs.org/t/how-to-map-pre-defined-texture-areas-on-a-3d-mesh-using-fabric-js-for-t-shirt-customization/70017)

### Inferences
- Treat these repos as architecture references: the Valtio state shape, the decal-on-`shirt_baked.glb` approach, and the colour picker. Write VARJO_PRIVÉ's own implementation rather than copying code, because none of them has a verified OSI licence.
- The JS Mastery shirt model (`shirt_baked.glb`) has unclear provenance. Do not ship it commercially.

### Gaps
- Live star counts, licence files and last-commit dates for every repo above could not be checked (GitHub API blocked). Verify on each GitHub page before use.
- No open-source kurti or hoodie configurator repo was found in the search results.

## 4. Licensed 3D hoodie, tee and kurti models (glTF/GLB) and commercial web-use terms

### Takeaway
There are three practical sources:
- **Sketchfab CC-BY** (commercial use allowed, attribution required).
- **Sketchfab Store "Standard" licence** (commercial use, no credit), but check each model page because Sketchfab's help pages conflict.
- **The label's own CLO3D or Marvelous Designer exports**, which give full ownership and accurate pattern UVs, and are the best fit for kurtis.

TurboSquid and CGTrader royalty-free licences bar redistributing models in a form that can be extracted. A public web configurator serves the GLB to every browser, so get written confirmation before using them.

### Cited Findings

**Sketchfab**
- Free downloadable models carry a Creative Commons licence. CC BY allows commercial use but requires credit to the author and to Sketchfab — [Sketchfab licenses](https://sketchfab.com/licenses); [Sketchfab: intro to CC licences](https://sketchfab.com/blogs/community/an-introduction-to-creative-commons-licenses); [crediting help](https://help.sketchfab.com/en/articles/16152215-crediting-users-for-3d-model-downloads)
- The Sketchfab Standard Licence allows worldwide use in all media, commercial or not, in derivative works, with no credit needed — [Sketchfab licenses](https://sketchfab.com/licenses)
- **Conflict:** one Sketchfab help page describes a store licence limited to "newsworthy or public-interest events" with no commercial use. This looks like an Editorial licence, but it contradicts the other pages — [Store license usage FAQ](https://help.sketchfab.com/en/articles/16152225-store-license-usage-faq)
- Sketchfab now offers a NoAI tag that restricts generative-AI use of free and paid models — [Sketchfab blog](https://sketchfab.com/blogs/community/restricting-generative-ai-use-of-free-models)
- Licence filters exist for downloadable model search — [Sketchfab blog](https://sketchfab.com/blogs/community/refine-downloadable-model-searches-with-new-license-filters)

**TurboSquid**
- Models are royalty-free unless noted. Uses not on the licence list need confirmation from Support — [TurboSquid Royalty Free License](https://www.turbosquid.com/help/en/articles/9937422-royalty-free-license); [FAQ](https://www.turbosquid.com/help/en/articles/9937423-royalty-free-license-faq); [TurboSquid licensing](https://www.turbosquid.com/licensing)
- Models may not be redistributed in a form that lets the original be extracted. Making models available to end users is prohibited in game contexts. Closed MMOs and virtual worlds are allowed; open import/export worlds are not — [licenseorg comparison](https://licenseorg.com/compare/cgtrader-vs-turbosquid); [TurboSquid licence tiers](https://www.turbosquid.com/turbosquid-license-tiers)
- Editorial and IP-depicting models carry extra restrictions — [licenseorg guide](https://licenseorg.com/guide/3d-assets/turbosquid)

**CGTrader**
- Its full licence text was not retrieved. Only the comparison site was available — [licenseorg CGTrader vs TurboSquid](https://licenseorg.com/compare/cgtrader-vs-turbosquid)

**CLO3D and Marvelous Designer exports**
- CLO exports glTF 2.0 from File > Export > glTF 2.0. Options include colourways (one file or several), embedded textures, and metres as the default unit — [CLO support: glTF 2.0](https://support.clo3d.com/hc/en-us/articles/360051525034-glTF-2-0-GLTF-GLB-File)
- Marvelous Designer 2026.0 adds glTF options for thick/thin, unified UV coordinates and garment animation — [MD 2026.0 release notes](https://support.marvelousdesigner.com/hc/en-us/articles/55686813557913/)
- Sketchfab's CLO guide recommends thick mode, unified UVs and 4096 px PNG textures, and warns that complex garments get large — [Sketchfab help: CLO](https://help.sketchfab.com/en/articles/16152834-clo)
- Known problems:
  - Opacity maps were lost in GLTF/GLB exports (CLO 7.3) — [CLO community](https://support.clo3d.com/hc/en-us/community/posts/35249154925593-Opacity-Maps-Not-Exporting)
  - Colourway export issues — [CLO community](https://support.clo3d.com/hc/ja/community/posts/4406129596185-Export-GLB-colorways)
  - Cloth simulation must be baked before export — [Babylon forum](https://forum.babylonjs.com/t/3ds-max-fbx-animation-to-glb-not-working/16170)
- Suggested workflow: CLO to FBX, then Blender, then GLB, for cleaner three.js results. Use double-sided materials if artefacts appear — [CLO community: CLO3D > Blender > Three.js](https://support.clo3d.com/hc/es/community/posts/4417190359449-CLO3D-Blender-Three-js-workflow); [three.js forum: rendering artefacts](https://discourse.threejs.org/t/rendering-artifacts/40108)

### Inferences
- For a label that sells kurtis (an uncommon 3D asset) and wants hoodies that look true to its own fit, the most defensible path is to commission or build its own garments in CLO3D or Marvelous Designer and export GLB with unified UVs. Lay the UVs out so each print or embroidery zone (chest, back, sleeve, yoke, kurti neckline) is a clean, unwarped island. The 2D editor's canvas then maps 1:1 onto that zone.
- Sketchfab CC-BY hoodies and tees are fine for prototyping and production with an on-site credit line. Avoid "Editorial" and NoAI-tagged items if you plan any AI texture generation.
- Poly Haven: from my general knowledge it is CC0, but it focuses on HDRIs, textures and props, with essentially no clothing. Its CC0 **fabric textures and HDRIs** are still useful for lighting and the base knit look. This is not verified in this session.

### Gaps
- No CGTrader licence text was retrieved, and no TurboSquid or CGTrader statement specifically about web configurators was found.
- No price data for ready-made hoodie or kurti GLBs on CGTrader or TurboSquid was gathered.
- CLO3D and Marvelous Designer subscription prices were not researched in this pass.
- No Poly Haven source was retrieved.

## 5. Realistic thread and embroidery rendering in the browser

### Takeaway
There is no standard open-source "embroidery shader" library. Working approaches all do the same thing: generate a per-stitch normal or height map that follows thread direction (satin columns, fill rows), then light it with a raking light. This is either baked into textures or done in a fragment shader.

Thread Text and the "Embroidered Word Patches" WebGL effect are the closest live demos. Stitzi (WebGL2 with a Rust→WASM stitch engine) and the academic "automatic embroidery texture synthesis" work show the full pipeline.

### Cited Findings
- **Thread Text**
  - Renders text as satin stitch in the browser.
  - Thousands of pre-shaded thread sprites are laid along the flow direction.
  - The sprites are lifted into 3D by a dome-shade normal map, so each strand has its own light response.
  - [threadtext.com](https://www.threadtext.com/)
- **Embroidered Word Patches**
  - A WebGL fragment-shader component.
  - The weave and the bevel tilt the normal, and a fixed 73° raking light shades the result.
  - [21st.dev component](https://21st.dev/@arlanoska/components/embroidered-word-patches); related skill [ui-skills folder-embroidery](https://www.ui-skills.com/skills/arla6ka/folder-embroidery)
- **Stitzi:** a browser machine-embroidery digitiser with a WebGL2 3D stitch renderer and a Rust→WebAssembly stitch engine — [GitHub rimi-singha/stitzi](https://github.com/rimi-singha/stitzi)
- **Stitch Lab:** a Hugging Face Space for experimenting with embroidery — [HF Space](https://huggingface.co/spaces/bizhi-1024/embroidery-lab)
- **Academic paper:** "Automatic embroidery texture synthesis for garment design and online display" generates normal maps of embroidery results to improve appearance — [ResearchGate](https://www.researchgate.net/publication/354418961_Automatic_embroidery_texture_synthesis_for_garment_design_and_online_display)
- **Patent WO2012060907A2** (embroidery image rendering by parametric texture mapping): computes shading coefficients from the stitch image pixel by pixel, unlike bump-mapping from surface normals; uses a Phong-style model — [Google Patents](https://patents.google.com/patent/WO2012060907A2/en)
- **html5-embroidery:** a JavaScript viewer for machine-embroidery files in the browser — [GitHub OSUblake/html5-embroidery](https://www.github.com/OSUblake/html5-embroidery)
- **TurtleStitch:** browser-based, AGPL; exports DST and EXP — [Embroidery software overview](https://edutechwiki.unige.ch/en/Embroidery_software); [TurtleStitch](https://redirect.github.com/backface/turtlestitch)
- **Embroidermodder:** desktop, reads 45+ formats; PES and DST support listed as "unstable" — [Wikipedia](https://Www.wikipedia.org/wiki/Embroidermodder)
- **pyembroidery:** Python embroidery file I/O library, version 1.5.1 on PyPI; the licence field is empty in PyPI metadata — [PyPI JSON](https://pypi.org/pypi/pyembroidery/json)
- **DAZ "Embroidery Shaders Merchant Resource":** commercial offline shaders, not web — [DAZ](https://www.daz3d.com/embroidery-shaders-merchant-resource)

### Inferences
**Practical recipe for VARJO_PRIVÉ** (my synthesis, built from the techniques above):

1. **Stitch-direction field.**
   - Each motif piece in the existing SVG studio already has vector outlines.
   - For satin, sample the outline into columns: a pair of rails, with stitches perpendicular to the column spine.
   - For fill (tatami), use parallel rows at a chosen angle, offset per row.
   - Paper.js or plain SVG path maths (`getPointAtLength`) can produce these. pyembroidery or Ink/Stitch can do it offline on the server, and the same stitch list can later become a real DST/PES for the machine.
2. **Bake height, normal and colour maps on a 2D canvas.**
   - Draw each stitch as a short capsule: a gradient stroke from dark edges to a bright centre, rotated to the stitch angle, giving a height map.
   - Run a Sobel pass on the height map to get a tangent-space normal map (a small JS loop or a WebGL fragment pass).
   - Draw the same stitches with thread colours to get the albedo.
   - Add a thin dark gap between stitches for the "between threads" shadow. This is what makes it read as embroidery rather than print.
3. **Shade.**
   - In three.js, use `MeshPhysicalMaterial` with `map` = albedo, `normalMap` = baked normal (normalScale around 1–2), and `roughness` around 0.35–0.5.
   - Add `sheen` (around 0.5–1) with `sheenColor` = thread colour for the silky rayon or polyester highlight, and `anisotropy` (three.js r163+) along the stitch direction for satin streaks.
   - On the hoodie itself, use a separate tileable fleece or jersey normal map at about 1–2K.
4. **Flat 2D studio (no 3D).**
   - The same baked albedo and normal maps can be lit in a 2D WebGL quad with a raking light, as the "Embroidered Word Patches" effect does.
   - Even simpler: an SVG `<feDiffuseLighting>`/`<feSpecularLighting>` filter on the existing SVG text. This gives a raised-thread look with zero libraries.
5. **Performance.** Bake the stitch maps once per edit (debounced), not per frame. Keep each embroidery decal at about 1024² and the overall garment design canvas at 2048² for phones.

### Gaps
- No open-source, permissively licensed WebGL satin or fill shader library was found. Thread Text and the 21st.dev component are proprietary or unclear-licence demos.
- Ink/Stitch's licence (believed GPL-3.0) and current version could not be verified: the GitHub API was blocked and it did not appear in search results.
- The licence of html5-embroidery and its format coverage (PES/DST) were not confirmed.
- No benchmark of per-stitch rendering cost on mid-range Android phones was found.
