# Own the embroidery studio, rent the AI

VARJO_PRIVÉ should keep building its own studio rather than buy a SaaS customiser. Two free, MIT-licensed libraries do most of the work: **Fabric.js 7.4** for the 2D design surface and **three.js r187** (or Google's `<model-viewer>` 4.4) for a 3D hoodie. The garments themselves should be modelled in CLO3D or Style3D and exported as GLB. The realism should come from a custom stitch renderer built on the label's own photographed hand stitches. No off-the-shelf product does this better.

The commercial customisers (Zakeke, Customily, Kickflip, Teeinblue, Inkybay) cost roughly **$20–300 a month plus up to 1.9% of each custom sale**, about ₹1,750–26,400 a month. They also treat embroidery as a texture painted onto print artwork. Only Wilcom's Embroidery Web API renders previews from real stitch data, and it is built for machine embroidery, not zardozi, aari or French knots.

For the founder's own design work, one consumer plan gives access to the frontier image models: **Gemini with Nano Banana 3**, launched 8 Dec 2026, or **ChatGPT Images 2.5**, at ₹399–1,999 a month. Add a paid **Recraft** plan for true SVG motifs, and Midjourney V8.2 or the free tier of Vizcom for moodboards and sketch-to-render. A realistic monthly AI budget is about ₹3,000–5,000.

Two caveats run through all of this:
- **Legal:** raw AI output is not copyrightable in the US, its status in India is unsettled, and UAE law centres on human authors. Consumer plans also carry no IP indemnity. Every design that reaches a garment therefore needs real human redrawing.
- **Pricing:** most vendor prices below come from search snippets and aggregators, not live pricing pages. Verify them before buying. Where INR is not quoted by a source, it is converted at an assumed ₹88/USD.

## Off-the-shelf customisers charge up to ₹26,000 a month for an embroidery "texture"

The mainstream customiser platforms show **no evidence of real embroidery engineering**: no stitch simulation, no stitch-count limits and no hand-stitch types. Customily lists embroidery among its textures alongside "glitter, gold foil… wood" ([Customily](https://www.customily.com/jewelry-design)). Zakeke says its products are "embroiderable", but no embroidery-specific mode was found ([Zakeke Help Center](https://zakeke.zendesk.com/)). Inkybay supports "ANY decoration methods including embroidery" without a stitch preview ([BigCommerce: Inkybay](https://www.bigcommerce.com/apps/product-customizer-by-inkybay)).

The engines that do render from stitch data are the print-on-demand (POD) services and Wilcom's Embroidery Web API (EWA). The POD services run their own machine fulfilment. Wilcom EWA produces "TrueView" transparent PNG previews at 96–300 DPI, maps garment colours to thread colours and outputs production stitch files. It has a 30-day trial, but its subscription and per-call auto-digitising prices are unpublished ([Wilcom web API](https://wilcom.com/web-api); [EWA capabilities](https://help.wilcom.com/portal/en/kb/articles/ewa-capabilities)).

| Platform | Embroidery realism | Indicative price (USD, ≈INR at ₹88) | Fit for VARJO_PRIVÉ |
|---|---|---|---|
| Zakeke (2D + 3D/AR) | Generic; no stitch preview found | $59–255/mo on its own site; $69.90–299.90/mo + 1.9–1.5% per sale on Shopify; 10-product cap on entry tier (≈₹5,200–26,400/mo) | 3D/AR is a draw, but fees stack and the entry tier is too small for about 20 products |
| Customily | "Embroidery" texture | $49/mo per platform + per-item fee; **$299/mo standalone for a custom site** (≈₹4,300–26,300) | The standalone price suits a custom HTML site poorly |
| Kickflip | 2D/3D, no embroidery features | $59/mo + up to 1.95% per sale | Reviews say it **ignores Shopify Markets pricing**, which is risky for INR plus AED |
| Teeinblue | Print-file oriented | $59–159/mo + 1.0–1.4% above order allowances | POD-oriented |
| Inkybay | Decoration-agnostic | From $19.99/mo, 0% commission on Starter (≈₹1,760) | Cheapest credible Shopify option |
| Zepto and similar | Option fields only | From $9.99/mo | Add-on fees reported vanishing at checkout |
| Threekit / Expivi | Enterprise 3D | Quote only | Overkill for about 20 products |
| Wilcom EWA | **True stitch preview (TrueView)** | Trial, then unpublished tiers | Machine embroidery only; needs developer work |
| Printful / Printify / Gelato | Digitisation preview after a person digitises | Per-item; Printify cites $5–30 per embroidery job | Machine POD only |
| Qikink (India) | Machine POD | Product price + **Rs. 50 minimum embroidery charge**, free digitising, Rs. 60 shipping | Possible low-cost machine-embroidered merch side line |

Sources for the table: [print.app Zakeke](https://print.app/compare/zakeke), [xpay.sh Zakeke](https://www.xpay.sh/saas-pricing/zakeke/), [Customily standalone pricing](https://www.customily.com/standalone-pricing), [Customily pricing](https://customily.com/pricing), [Kickflip reviews](https://apps.shopify.com/mycustomizer-1/reviews?page=1), [BigCommerce: Kickflip](https://www.bigcommerce.com/apps/kickflip/), [Teeinblue pricing](https://www.teeinblue.com/pricing), [Shopify: Inkybay](https://apps.shopify.com/productsdesigner), [Zepto reviews](https://apps.shopify.com/reviews/2238484), [G2 Expivi vs Threekit](https://www.g2.com/compare/expivi-vs-threekit-threekit), [Printify embroidery cost](https://printify.com/blog/how-much-does-embroidery-cost), [Qikink](https://qikink.com/custom-embroidery-print-on-demand/).

Three structural problems rule out SaaS for the core hand-embroidered line.

The first is that the site is custom HTML, not Shopify. That pushes the options towards Customily Standalone at about ₹26,000 a month before transaction fees, which is a lot for a 20-product label.

The second is that India plus UAE selling exposes weak spots. Kickflip does not apply Shopify Markets pricing. Zepto blamed missing add-on fees on Shopify's Cart Transform limits. No vendor confirmed Arabic/right-to-left (RTL) or Devanagari text support for monograms ([Zepto reviews](https://apps.shopify.com/reviews/2238484)).

The third is that a hand-embroidery workshop needs a **job sheet**: text, font, placement, the label's own thread shade codes, motif ID and stitch type. The SaaS tools supply a PNG/PDF print file and order metadata, nothing more. Customily even charges separately for "Preview + Print File" ($192 versus $96 per 12 products on some platforms) ([Customily pricing](https://customily.com/pricing)).

The POD ecosystem is equally machine-bound:
- Printful limits standard embroidery to 15 thread colours with at most 6 per design. Its 3D puff is hats-only and needs separate digitising. Even Printful says its digitisation preview "will always be more accurate than the mockup" ([Printful embroidery prep](https://help.printful.com/hc/en-us/articles/28727397325340-How-should-I-prepare-my-design-for-embroidery); [Printful 3D puff](https://help.printful.com/hc/en-us/articles/19562397552796-What-is-3D-puff-embroidery-and-how-does-it-work)).
- Gelato is flat-only, with puff "coming soon" ([Gelato](https://www.gelato.com/au/blog/best-embroidery-services)).

SaaS makes sense in one scenario only: VARJO_PRIVÉ migrates to Shopify and wants 3D/AR within weeks without developer time. In that case Zakeke's Grow tier or Customily's $49 plan are the candidates, but only after testing INR/AED add-on pricing, Arabic text and production output.

## Fabric.js 7 and three.js r187 turn the SVG page into a 3D studio for free

The current single-file SVG studio has a clean upgrade path that needs no build step and no licence fees.

**Fabric.js 7.4.0** (MIT, published May 2026) offers:
- import of the existing SVG garments (`loadSVGFromString`)
- custom fonts through `@font-face`
- image upload
- an object layer stack
- native `toSVG()` export, so customer designs can be exported as production vectors

Its text-on-path feature still carries a "BETA" flag in the source. The v7 test suite does cover path-text SVG export ([npm fabric](https://registry.npmjs.org/fabric); [fabric Text.ts](https://cdn.jsdelivr.net/npm/fabric@7.4.0/src/shapes/Text/Text.ts); [Text.spec.ts](https://cdn.jsdelivr.net/npm/fabric@7.3.1/src/shapes/Text/Text.spec.ts)).

**Konva 10.14** (MIT, updated 9 Dec 2026) is the stronger choice only if the site moves to React. It has `TextPath` but weak SVG export. **Paper.js 0.17** is not a customer editor, but its vector maths is useful for generating satin columns ([npm konva](https://registry.npmjs.org/konva); [npm paper](https://registry.npmjs.org/paper)).

The commercial editor SDKs are polished but mismatched to a small label:

| SDK | Licence / cost | Main constraint |
|---|---|---|
| Polotno 4.26 | Quote-based; aggregators cite $249–899+/mo (≈₹21,900–79,100/mo) | React app (peer dependencies) |
| IMG.LY CE.SDK 1.88 | Sales quote only | About 147 MB package (WASM engine plus assets) |
| tldraw 5.7 | $6,000 flat for teams under 10, or keep the watermark (≈₹5.3 lakh) | Whiteboard tool, React only |
| Pintura 8.101 | $179/yr personal (≈₹15,750) | Image annotator, not a layout editor |

Sources: [Slashdot Polotno](https://slashdot.org/software/p/Polotno-SDK/), [IMG.LY pricing](https://www.img.ly/pricing), [npm CE.SDK](https://registry.npmjs.org/@cesdk/cesdk-js/latest), [tldraw plans](https://tldraw.dev/get-a-license/plans), [Pintura pricing](https://pqina.nl/doka/pricing/).

For 3D there are two no-build routes, both cheap:
- **three.js 0.187** (MIT, Oct 2026) can be loaded from a CDN through an ES-module importmap and gives full control.
- **`<model-viewer>` 4.4** (Apache-2.0) needs one script tag. It re-skins a model via `createTexture`/`setTexture` and adds mobile AR for free. It is less suited to live, per-keystroke updates.

react-three-fiber 9 with drei 10's `<Decal>` is the React route and needs a bundler ([npm three](https://registry.npmjs.org/three); [npm model-viewer](https://registry.npmjs.org/@google/model-viewer); [model-viewer texture API](https://cdn.jsdelivr.net/npm/@google/model-viewer@4.2.0/lib/features/scene-graph/api.d.ts); [drei Decal](https://drei.docs.pmnd.rs/abstractions/decal)).

The key architectural choice is **CanvasTexture over decals**. In this approach the Fabric canvas is laid out in the garment's UV space and drives the hoodie material's texture map directly, with `needsUpdate` set after each edit. three.js's DecalGeometry projects in a flat plane, so it stretches on sleeves and curved panels, and forum users report the algorithm has not been fixed for this ([three.js forum: decal on clothes](https://discourse.threejs.org/t/image-projection-by-decal-geometry-on-clothes-3d-model-uv-projection/61806); [three.js forum: canvas texture](https://discourse.threejs.org/t/use-canvas-texture-for-3d-configurator-materials/63400)). Community configurators already pair a Fabric.js editing surface with a three.js shirt mesh ([three.js forum: 3D clothes configurator](https://discourse.threejs.org/t/3d-clothes-configurator/60156.md)).

Most Indian and Gulf shoppers will be on phones, so the scene must be budgeted:
- one garment mesh
- one to three materials
- 2K textures, which use about 16 MB of GPU memory each versus about 64 MB at 4K
- pixel ratio capped at 2
- roughly 100–200 draw calls

([PlayCanvas guidelines](https://developer.playcanvas.com/user-manual/optimization/guidelines/); [Threekit performance](https://community.threekit.com/learn/workflows/best-practices/performance-considerations)).

The garment models themselves are the licensing trap. Almost every open-source "3D shirt customiser" on GitHub is a variant of JavaScript Mastery's `project_threejs_ai` (about 960–984 stars). That repo has **no explicit licence**, and its shirt GLB has unclear provenance. Use these repos as architecture references only ([SourcePulse](https://www.sourcepulse.org/projects/1849631)). No open-source hoodie or kurti configurator was found.

Bought models carry their own risks. TurboSquid's royalty-free licence bars redistribution in extractable form, and a public web viewer ships the GLB to every visitor ([licenseorg](https://licenseorg.com/compare/cgtrader-vs-turbosquid)). Sketchfab CC-BY models are usable commercially with on-site credit ([Sketchfab licenses](https://sketchfab.com/licenses)).

The most defensible route, and the only realistic one for kurtis, is to **model the label's own patterns** and export GLB with unified UVs. Each embroidery zone should sit on a clean UV island: chest, back, sleeve, yoke and kurti neckline. Tool support:
- CLO exports glTF 2.0 with colourways and embedded textures, and its API added per-component GLB filtering in Oct 2026.
- Marvelous Designer 2026.0 added native glTF/GLB.
- Style3D Studio exports GLB.

([CLO glTF](https://support.clo3d.com/hc/en-us/articles/360051525034-glTF-2-0-GLTF-GLB-File); [CLO API changelog](https://developer.clo3d.com/changelog.html); [MD 2026.0](https://www.cgchannel.com/2026/04/clo-virtual-fashion-releases-marvelous-designer-2026-0/)).

## Realism comes from baked stitch normals and the label's own swatches

No open-source "embroidery shader" library exists. The convincing browser demos all use one technique: build a per-stitch height or normal map that follows the thread direction, then light it with a raking light.

- **Thread Text** lays thousands of pre-shaded thread sprites along the stitch flow and lifts each one with a dome-shaped normal map ([Thread Text](https://www.threadtext.com/)).
- **Embroidered Word Patches** tilts normals by weave and bevel under a fixed 73° raking light ([21st.dev](https://21st.dev/@arlanoska/components/embroidered-word-patches)).
- **Stitzi** pairs a WebGL2 renderer with a Rust-to-WebAssembly stitch engine ([GitHub stitzi](https://github.com/rimi-singha/stitzi)).
- Academic work on embroidery texture synthesis likewise generates normal maps for online display ([ResearchGate](https://www.researchgate.net/publication/354418961_Automatic_embroidery_texture_synthesis_for_garment_design_and_online_display)).
- The newly published MIT package `@overpunch/threadtext` (Nov 2026) provides procedural stitched-text effects in Canvas 2D and is a ready starting point ([npm threadtext](https://registry.npmjs.org/@overpunch%2Fthreadtext)).

Applied to VARJO_PRIVÉ, the recipe has four steps:
1. **Stitch geometry.** The studio's SVG outlines become stitch-direction fields: satin columns perpendicular to a spine, or angled fill rows. Paper.js or `getPointAtLength` can generate these.
2. **Baking.** Each stitch is drawn as a short shaded capsule to make a height map. A Sobel pass turns that into a normal map. Thin dark gaps between stitches make the result read as thread rather than print.
3. **3D lighting.** The result is lit in three.js with `MeshPhysicalMaterial`, using `sheen` for the rayon or silk highlight and `anisotropy` (r163+) for satin streaks.
4. **2D fallback.** For a flat view, an SVG `feDiffuseLighting` filter gives a raised look with zero libraries.

Bake once per debounced edit, not every frame. Keep each embroidery decal at about 1024² for phones.

This approach is an engineering synthesis, not a shipped product. Treat it as a prototype to validate on mid-range Android phones; no benchmark of its cost was found.

Here VARJO_PRIVÉ has an advantage no vendor can match. Every machine-oriented renderer, from Wilcom TrueView to Printful, models satin and fill stitches. None models **zardozi, aari, chain, French knots or long-and-short shading**. Photographing the artisans' real stitch samples as tileable albedo and normal swatches lets the studio render the label's own techniques.

Honesty about previews also protects the brand. Printful warns that even its stitch-based preview can differ from the stitch-out because thread tightens ([Printful custom embroidery](https://printful.com/custom-embroidery)). The studio should present renders as previews and pair them with a real macro photo of each technique.

## A hand-embroidery job sheet is the gap no vendor fills

Across all five research streams, no tool turns artwork into a freeform **hand**-embroidery pattern sheet with:
- stitch type per region
- DMC or Anchor thread numbers
- stitch-direction arrows
- a printable tracing template

The market offers grid-based cross-stitch converters (Pixie Stitch, Pixel2Stitch, Stitch Designer) and "AI embroidery generators" that make images which merely look stitched ([Microsoft Store: Stitch Designer](https://apps.microsoft.com/detail/9nzc9pt58gwk); [PhotoX](https://photox.com/create/ai/embroidery_pattern)).

The studio already holds the vector data, so it can generate this sheet in the browser:
- a 1:1 outline for transfer
- numbered regions
- thread codes
- direction arrows from the satin field
- a stitch legend, printed to PDF

The colour data exists. **sharlagelfand/dmc** is an MIT-licensed dataset of 454 DMC shades, small enough to embed as JSON. DMC has never published official RGB values, though, so physical shade cards must remain the customer sign-off reference ([DMC dataset licence](https://pantonecolors.net/licenses/dmc-dataset-mit.txt); [BraceletBook](https://www.braceletbook.com/forum/1_newbies/29657_rgb-values-from-manufacturer-color-charts)). Ink/Stitch bundles machine-thread palettes from more than 60 manufacturers as `.gpl` files. Their licence is probably GPL, but this is unverified ([Ink/Stitch thread colour](https://inkstitch.org/docs/thread-color)). Anchor, the other major floss brand in India, was not researched and needs a DMC-to-Anchor conversion chart.

Machine files matter only if the label adds a machine-embroidered line, such as personalised names, or works with a machine partner. In that case the open-source stack is solid on the server and young in the browser:

**Server side.**
- **pyembroidery** (MIT) writes PES, DST, EXP, JEF and VP3 and reads about 40 formats. Its last release was v1.5.1 in March 2024 ([GitHub pyembroidery](https://github.com/EmbroidePy/pyembroidery); [PyPI](https://pypi.org/pypi/pyembroidery/json)).
- **Ink/Stitch v3.3.0** (31 July 2026) is the strongest open-source digitiser and added cross stitch and more lettering. It needs Inkscape on a server ([Ink/Stitch v3.3.0](https://inkstitch.org/en/2026-07-31-v3.3.0)).

**Browser side.**
- `@guillaumemmm/tsembroidery` (MIT, v3.0.2, 20 versions over 17 months) reads and writes DST/PES and renders them as SVG.
- `zigzag-embroidery` (Apache-2.0, first published 10 Dec 2026) runs as WebAssembly.

All of these JS packages are single-maintainer and recent, so test their output on a real machine first ([npm tsembroidery](https://registry.npmjs.org/@guillaumemmm%2Ftsembroidery); [npm zigzag-embroidery](https://registry.npmjs.org/zigzag-embroidery)). One file-format detail matters: DST files carry no colour information, so thread colours must travel separately ([Wilcom: machine file colours](https://help.wilcom.com/portal/en/kb/articles/machine-files-colors)).

**Digitising options and costs.**

| Option | Price (≈INR at ₹88) | Source |
|---|---|---|
| Hatch Embroidery 4 Digitizer | $1,199 list, perpetual (≈₹1.05 lakh) | [Hatch pricing](https://hatchembroidery.com/pricing) |
| Wilcom EmbroideryStudio | About $790/yr | [latestembroidery](https://latestembroidery.com/hatch-vs-wilcom-embroidery-software-which-one-earns-its-price-tag/) |
| Brother Artspira+ | $12.99/mo at US launch, 12-month lock-in, Brother machines only | [Brother PR](https://seekingalpha.com/pr/19482627-brother-expands-inspiration-with-the-introduction-of-artspira-a-subscription-plan-offering) |
| Human digitisers | Typically $10–25 per design (≈₹880–2,200), 24–48 h turnaround | [Magnetic Hoop](https://www.magnetichoop.com/blogs/news/embroidery-digitizing-online-ultimate-guide-to-services-software-solutions) |

The only lead for an on-site "upload art, get a stitch file" feature is **EmbroidAI**, whose changelog announces a public API from 7 Sept 2026. Its endpoints and pricing were not verified ([EmbroidAI changelog](https://www.embroidai.com/changelog)). StitchFast converts PNG to DST/PES from $4.80 per design ([StitchFast](https://stitchfast.co.uk/us/)).

All auto-digitisers struggle with small script. Professionals rebuild auto-digitised TrueType text by hand ([EduTech wiki](https://edutechwiki.unige.ch/en/Stitch_Era_-_lettering)). Trade guidance sets limits of roughly **0.20 in (about 5 mm) minimum letter height on garments with columns at least 1.2 mm wide** ([Melco](https://melco.zendesk.com/hc/en-us/articles/202861315-Small-Lettering)). The studio should enforce these minimums on name and monogram fields even for hand work.

## A ₹3,000–5,000 monthly AI kit covers concept to vector

The founder's design tools changed sharply in 2026:
- **Nano Banana 3** arrived on 8 Dec 2026 across the Gemini app, AI Studio and the API. It brings object-level edits, transparent backgrounds and image layers, which are exactly what is needed to isolate a motif before vectorising ([Google blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/); [Digital Trends](https://www.digitaltrends.com/computing/geminis-nano-banana-3-is-here-with-precise-object-edits-image-layers-and-transparent-backgrounds/)).
- **ChatGPT Images 2.5** (Sep 2026) reached all ChatGPT tiers with a Sketch feature for drawing directly in ChatGPT. It followed gpt-image-2, which reviewers said "finally fixes warped text" ([OpenAI](https://openai.com/da-DK/index/introducing-chatgpt-images-2-5/); [Tom's Guide](https://www.tomsguide.com/ai/chatgpt-launched-images-2-0-and-its-the-first-one-designers-might-actually-use)).
- In a controlled 10-poster text benchmark, seven models scored 10/10, including GPT Image 2 and Nano Banana 2 ([sandbase](https://blog.sandbase.ai/ai-image-text-rendering-benchmark-ecommerce-2026/)).
- Midjourney V8.2 still leads on artistic mood but trails on lettering, with about 30–40% of text legible versus 90–95% for Ideogram in one roundup ([vibedex](https://vibedex.ai/blog/best-ai-text-rendering-2026)).
- **Recraft V4/V4.1** is the main generator of true SVG output, which makes it the shortest path from prompt to an editable motif ([datastudios](https://www.datastudios.org/post/recraft-true-svg-vector-generation-model-pricing-and-api-explained)).

| Tool | Best use for VARJO_PRIVÉ | Price | Commercial rights |
|---|---|---|---|
| Gemini / Nano Banana 3 | Motif concepts, edits, transparent-background motifs | **Google AI Plus ₹399/mo (₹199 intro); AI Pro ₹1,950/mo** | Paid use allowed; consumer app not indemnified |
| ChatGPT Images 2.5 | Lettering layouts, multilingual text, sketch-to-image | **ChatGPT Go ₹399/mo; Plus ₹1,999/mo** | User owns output; Copyright Shield covers API/Business/Enterprise only |
| Midjourney V8.2 | Moodboards, embroidered-floral mood imagery | From $10/mo Basic (≈₹880); no free tier | No indemnity |
| Ideogram 3.0 | Text-heavy concepts | API $0.03–0.09/image; Plus $15–20/mo | Commercial use allowed; free-tier images are public |
| Recraft V4.1 | **SVG motifs**, brand-palette styles | About $10–12/mo Basic (≈₹880–1,060) | **Free tier: Recraft owns outputs, no commercial use**; paid tiers keep rights after cancelling |
| Adobe Firefly / Illustrator Text to Vector | Vectors with the strongest IP indemnity | Firefly Standard about $9.99/mo; CC All Apps $59.99/mo | Indemnity on paid tiers (where it starts is disputed) |
| FLUX.2 / Kontext (BFL API) | Photoreal renders, reference-based edits | $0.03/image [pro], Kontext pro $0.04 | API outputs commercial; [dev] weights non-commercial |
| Kittl | Apparel graphics and lettering editor | Free; Pro $15/mo | Credits for AI features |
| Vizcom | Sketch-to-hoodie product renders | Free Starter; Pro about $29–49/mo | Not verified |
| CLO3D Individual / Style3D Individual | Pattern-accurate 3D hoodies and kurtis, GLB for the studio | CLO $50/mo or about $450/yr (≈₹39,600/yr); Style3D $380/yr (≈₹33,400), free non-commercial tier | Commercial on paid individual plans |
| Uwear.ai / Claid / Photoroom | On-model and product photos | Uwear $0.10/credit pay-as-you-go; Claid from $9–15/mo; Photoroom from about $7.50/mo | Uwear terms reportedly give user ownership |

Sources for the table: [TechCrunch Google AI Plus](https://techcrunch.com/2025/12/10/google-launches-sub-5-ai-plus-plan-in-india-to-compete-with-chatgpt-go), [Business Today](https://www.businesstoday.in/amp/technology/news/story/google-gemini-ai-plus-vs-chatgpt-go-493586-2025-09-11), [TechCrunch ChatGPT Go](https://techcrunch.com/2025/08/18/openai-launches-a-sub-5-chatgpt-plan-in-india), [AI vendor indemnity tracker](https://aiinsurancetracker.com/ai-vendor-indemnities), [aitoolradar Midjourney](https://aitoolradar.io/guides/midjourney), [Ideogram pricing](https://ideogram.ai/pricing/), [aitoolradar Recraft](https://aitoolradar.io/guides/recraft), [aitoolradar Firefly](https://aitoolradar.io/guides/adobe-firefly), [BFL pricing](https://bfl.ai/pricing), [licenseware FLUX](https://wiki.licenseware.io/wiki/black-forest-labs-flux-open-weights-and-commercial-licenses/), [creatorsres Kittl](https://creatorsres.com/kittl-review/), [clothink](https://clothink.ai/blog/best-ai-fashion-design-tools), [CLO Individual](https://www.clo3d.com/en/solution/individual), [jfidd CLO](https://jfidd.com/blog/is-clo-3d-free), [Marvelous Designer pricing comparison](https://www.marvelousdesigner.com/explore/guide/3d-clothing-software-pricing-licensing-models-compared), [rewarx Uwear](https://www.rewarx.com/blogs/best-ai-fashion-model-generators-ecommerce-2026), [aipresso Claid](https://aipresso.com/reviews/best-ai-product-photography-tools), [rinzara Photoroom](https://rinzara.com/articles/ai-image-generators-for-ecommerce-product-photos-2026).

A few other tools fall outside this core kit:
- **CLO 2025.1's "AI Embroidery Graphics"** produces embroidery-looking visuals from prompts or images. These are renders, not stitch data ([CLO](https://www.clo3d.com/explore/best-technical-fashion-design-cad-software-2026)).
- **Raspberry AI and Cala** are priced and positioned for brand teams.
- **The New Black** (from about $15/mo) is a cheap fashion-concept generator. Comparison articles about it are often written by competitors ([clothink](https://clothink.ai/blog/best-ai-fashion-design-tools)).

The workflow that holds up runs in six stages:
1. **Moodboard** in Midjourney or Gemini.
2. **Flat, limited-palette motif.** Describe the design as "for embroidery", which reportedly steers models towards fewer colours and clean shapes ([printcraftai](https://printcraftai.com/blog/how-to-create-embroidery-ready-artwork-with-ai)).
3. **Vectorise** in Recraft, Illustrator or Inkscape.
4. **Rebuild every name and quote in a licensed font.** AI text is a layout sketch, and exact spelling is non-negotiable.
5. **Annotate stitch types and thread codes.**
6. **Test-stitch on the actual fleece.** Settings proven on twill fail on knits ([risedigitizing](https://risedigitizing.com/ai-embroidery-digitizing-2026/)).

AI art also confuses digitisers with gradients, tiny details and floating artefacts, which is another reason for the flat-vector stage ([impactdigitizing](https://impactdigitizing.com/blog/can-ai-generated-artwork-be-used-for-embroidery/)). Arabic and Devanagari lettering accuracy has not been benchmarked for any model, so UAE and Indian-script designs need native-reader proofing.

For product imagery, on-model tools regenerate fabric pixels and can "redraw" hand stitches. Two habits reduce the risk. First, prefer compositing tools such as Claid, which is described as preserving logos and detail better, or Printful's mockups, which leave the artwork untouched. Second, keep a real macro photo of the embroidery as the hero or detail shot ([camclo3d](https://camclo3d.com/blog/best-ai-product-photography-tools); [Printful mockup generator](https://www.printful.com/mockup-generator)). If VARJO_PRIVÉ sells on Etsy, note that **from 16 Dec 2026 Etsy requires at least one unedited listing photo** ([Spokesman-Review](https://www.spokesman.com/stories/2026/dec/13/ai-images-are-taking-over-holiday-shopping-heres-h/)).

### Ownership demands a human hand on every motif

The legal picture differs by market:
- **US.** The Supreme Court declined *Thaler v. Perlmutter* on 2 March 2026. This leaves standing the rule that copyright requires a human author ([Holland & Knight](https://www.hklaw.com/en/insights/publications/2026/03/the-final-word-supreme-court-refuses-to-hear-case-on-ai-authorship)).
- **India.** The Copyright Office reportedly accepts AI-assisted art if a human is named as author, but no definitive ruling exists ([ThePrint](https://theprint.in/judiciary/ai-generated-art-can-get-copyright-but-ai-cant-be-recognised-as-author-copyright-office/3033637/)).
- **UAE.** The copyright law is human-centred, and works made solely by AI may not qualify ([Al Tamimi](https://www.tamimi.com/law-update/technology-edition/articles/copyright-and-artificial-intelligence-navigating-human-authorship-in-the-mena-region-and-beyond/)).

Indemnity is thin at the consumer level:
- OpenAI's Copyright Shield covers only API and Business/Enterprise customers.
- Google indemnifies Cloud and Workspace, not the consumer Gemini app.
- Midjourney and Stability offer none.
- Trademark claims are excluded almost everywhere.

([indemnity tracker](https://aiinsurancetracker.com/ai-vendor-indemnities); [serotoninlegal](https://serotoninlegal.com/insights/ai-indemnification-clauses-what-your-vendor-covers)).

The practical defence is the label's craft. Redraw the vectors, compose the motifs, choose the stitches, and keep prompt and sketch records. Avoid brand names, characters and famous slogans in prompts. Run any phrase used as a design mark through IP India and the UAE Ministry of Economy registers. A hand-embroidered piece built on human-redrawn vectors is far more defensible than raw generator output.

## The recommended stack costs under ₹10,000 a month

| Layer | Recommendation | Cost | Why |
|---|---|---|---|
| 2D design surface | Fabric.js 7.4 (MIT), loaded from a CDN inside the existing single HTML file | Free | Imports current SVGs, curved text, `toSVG()` production export |
| 3D preview | three.js r187 via importmap, with CanvasTexture on UV islands; `<model-viewer>` 4.4 for a quick AR "spin" view | Free | No build step; avoids decal stretching; mobile AR |
| Garment assets | Own hoodie, tee, shirt and kurti patterns in CLO Individual or Style3D Individual, exported to GLB | About ₹33,000–40,000/yr | Exact fit, clean UVs, no redistribution risk |
| Stitch realism | Custom baked normal/sheen renderer from photographed artisan swatches; `@overpunch/threadtext` for lettering effects; SVG lighting filter as flat fallback | Free (developer time) | Only route that shows zardozi, aari and French knots |
| Thread palette | MIT DMC JSON (454 shades), plus the label's own Anchor/house codes | Free | Customer-facing palette that maps directly to the workshop |
| Production output | In-browser job-sheet PDF (outline, regions, DMC codes, stitch arrows, placement) | Free | Fills the gap no vendor covers |
| Machine side line (optional) | pyembroidery/Ink/Stitch on a small server, or a human digitiser; Qikink for low-cost POD merch | Free software; ≈₹880–2,200 per digitised design; Qikink from Rs. 50 per embroidery | Keeps machine work separate from the hand line |
| Founder AI | Gemini AI Pro or ChatGPT Plus (₹1,950–1,999), plus Recraft paid (≈₹900–1,050), plus optional Midjourney Basic (≈₹880) and Vizcom free | About ₹3,000–4,000/mo | Concepts, lettering layouts and true SVG motifs with commercial rights |
| Product imagery | Real macro photos plus Claid or Uwear for on-model shots | About ₹800–1,300/mo or pay-per-use | Preserves stitch detail and meets marketplace rules |

The steps follow from the stack, in order of payoff:

| Phase | Actions |
|---|---|
| Weeks 1–3 | Port the SVG studio onto Fabric.js. Add name and monogram fields with enforced 5 mm minimum letter height. Embed the DMC palette. Ship the job-sheet PDF so every order produces an artisan-ready spec. |
| Weeks 3–6 | Photograph 8–12 signature stitches (satin, long-and-short, French knot, chain, aari, zardozi) under raking light. Build albedo and normal swatches from them, and prototype the baked-stitch renderer in 2D. Test it on a mid-range Android phone. |
| Weeks 4–8 | Take a CLO or Style3D trial and build a hoodie with clean UV islands. Export the GLB (CLO to Blender to GLB if artefacts appear) and wire it to three.js through a CanvasTexture. Add `<model-viewer>` AR as a secondary view. |
| Ongoing | Run the AI kit on one ₹2,000 plan plus a paid Recraft plan. Do not use free tiers for brand work. Redraw every motif by hand in vector, log prompts, proof Arabic and Hindi lettering with native readers, and run trademark checks on text marks. |
| Only if machine embroidery is added | Trial Wilcom EWA (TrueView) or EmbroidAI's API, verify their pricing, and test tsembroidery/pyembroidery output on a real machine. |

([CLO-to-Blender-to-three.js workflow](https://support.clo3d.com/hc/es/community/posts/4417190359449-CLO3D-Blender-Three-js-workflow))

Before committing to any paid tool, recheck its live pricing. Most figures here come from search snippets and conflicting aggregators, not vendor checkouts.

## Conclusion

The research turns a buy-versus-build question into a positioning insight. All the money in embroidery customisation tech has gone into **machine** stitching: satin and fill renderers, DST pipelines and POD fulfilment. Hand embroidery is effectively unserved in both the preview and the production-sheet layers. For VARJO_PRIVÉ, a SaaS customiser would therefore make the label look like every machine-embroidered POD store, while a modest in-house build on free libraries would show something competitors cannot: the actual texture of zardozi or aari on a 3D hoodie, plus an artisan-ready job sheet behind every order. The library of photographed hand-stitch swatches is the moat, not the code.

AI has made concept art nearly free, at ₹2 to ₹4 an image through APIs and ₹399 a month for a frontier consumer plan. That shifts the founder's scarce resource from drawing to curation, redrawing and proofing. The same legal regime that leaves raw AI output unowned rewards a hand-embroidery label for doing what it already does: putting a human hand on every motif. The main uncertainties are the unverified vendor prices, the immaturity of the 2026 JavaScript embroidery packages, and the untested phone performance of a baked-stitch renderer. A two-week prototype should settle all three before any paid commitment.
