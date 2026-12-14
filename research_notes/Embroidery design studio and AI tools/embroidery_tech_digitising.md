# Embroidery technology for VARJO_PRIVÉ's online design studio: stitch preview, simulation, digitising libraries and machine file formats

Research date: 14 December 2026.

**Method and limits.** The GitHub API was not enabled for this session. inkstitch.org and help.wilcom.com could not be fetched because of network restrictions. Licence, version and date data therefore comes from three places:
- the PyPI and npm registry JSON, which are primary sources;
- the pyembroidery GitHub page, fetched directly;
- web search summaries of vendor pages.

Claims that rest only on search-result summaries are marked "(search summary)". Background knowledge that I could not verify this session appears only under Gaps.

## 1. Open-source digitising and file libraries

### Takeaway
pyembroidery (Python, MIT) is the reference open-source library for reading and writing machine files. It writes all five formats asked about (DST, PES, JEF, EXP, VP3). However, its last PyPI release is v1.5.1 from March 2024, so it is mature but slow-moving, and a newer package called "pystitch" appeared in June 2026.

Ink/Stitch is the most capable open-source digitiser. Its current version is v3.3.0, released 31 July 2026, which added cross stitch and more lettering. It needs Inkscape and Python, so it must run on a server or desktop.

From late 2025 to late 2026 a wave of MIT/Apache JavaScript and WebAssembly packages appeared that read and write DST/PES in the browser. All of them are very young.

### Cited Findings

**pyembroidery**
- Licence: MIT. Language: Python 3; Python 2 support ended 1 Jan 2020. GitHub stats: 332 stars, 74 forks, 44 open issues, 6 PRs. — [GitHub EmbroidePy/pyembroidery](https://github.com/EmbroidePy/pyembroidery)
- **Writes:**
  - Core formats: PES, DST, EXP, JEF, VP3.
  - Other machine formats: U01, PEC, XXX, TBF, G-code.
  - Colour files: COL, EDR, INF, PMV.
  - Utility formats: CSV, JSON, PNG, TXT, SVG.
  - In the README's words, it "writes 10 embroidery formats… 20 different format in total". — [GitHub pyembroidery](https://github.com/EmbroidePy/pyembroidery)
- **Reads** about 40 embroidery formats, 46 in total. These include:
  - PES, DST, EXP, JEF, VP3, HUS, VIP-family, SEW, SHV, XXX, ZHS, PEC, U01, DSB, DSZ, TAP, STX, PCS, KSM, MAX and Barudan/Sunstar DAT.
  - The colour files COL, EDR, INF and PMV, plus CSV and JSON. — [GitHub pyembroidery](https://github.com/EmbroidePy/pyembroidery)
- PesWriter supports PES version "6" and "6t" variants. — [GitHub pyembroidery](https://github.com/EmbroidePy/pyembroidery)
- Since v1.5.0 it raises explicit IOErrors rather than failing silently. Since v1.3 the README says "most conversions should overtly work". — [GitHub pyembroidery](https://github.com/EmbroidePy/pyembroidery)
- Latest PyPI release: **1.5.1, uploaded 2024-03-27**. The GitHub "Releases" section is empty. — [PyPI pyembroidery JSON](https://pypi.org/pypi/pyembroidery/json); [GitHub](https://github.com/EmbroidePy/pyembroidery)
- PyPI package "pystitch" (summary "Embroidery IO library", the same summary as pyembroidery): **v1.0.1, uploaded 2026-06-19**. No home page is listed. — [PyPI pystitch JSON](https://pypi.org/pypi/pystitch/json)

**Ink/Stitch (Inkscape extension)**
- Release history:
  - The 3.2 series came out in 2025; 3.2.1 focused on fonts and 3.2.2 is dated 15 June 2025.
  - The 3.3.0 beta came out on 14 June 2026, and **v3.3.0 final on 31 July 2026**.
  - 3.3.0's headline feature is a new **Cross Stitch** stitch type, with another major focus on lettering. (search summary) — [Ink/Stitch v3.3.0](https://inkstitch.org/en/2026-07-31-v3.3.0); [Ink/Stitch v3.2.2](https://inkstitch.org/en/2025-06-15-3.2.2); [AlternativeTo on 3.2](https://alternativeto.net/news/2025/6/ink-stitch-3-2-adds-more-fonts-and-lettering-features-for-embroidery-design-in-inkscape)
- Ink/Stitch ships thread palettes from "over 60 manufacturers" as Inkscape .gpl files. They are installed via Extensions > Ink/Stitch > Install Addons / Thread Color Management, and custom .gpl palettes can be generated or installed. (search summary) — [Ink/Stitch thread colour docs](https://inkstitch.org/docs/thread-color); [Ink/Stitch features](https://inkstitch.org/features); [example palette file in repo mirror](https://git.push-f.com/inkstitch/tree/palettes/InkStitch%20Aurifil%20Polyester.gpl?h=nix)
- Ink/Stitch's font docs say cursive or script fonts typically need more adjustment and testing than simpler fonts. (search summary) — [Ink/Stitch fonts](https://inkstitch.org/docs/fonts)
- For lettering, auto-fill and satin how-tos, see the EduTech wiki pages on Ink/Stitch. — [InkStitch – lettering](https://edutechwiki.unige.ch/en/InkStitch_-_lettering); [InkStitch – design letters](https://edutechwiki.unige.ch/en/InkStitch_-_design_letters)

**JavaScript and WebAssembly libraries (npm registry data, which is primary)**

| Package | Licence | Created | Latest | What its own description claims |
|---|---|---|---|---|
| `@guillaumemmm/tsembroidery` | MIT | 2025-05-29 | v3.0.2, 2026-10-14 (20 versions) | "Read and write PES, DST, JEF, EXP, VP3 and XXX embroidery files, render them as SVG, and turn flat SVG artwork into stitches" |
| `zigzag-embroidery` | Apache-2.0 | 2026-12-10 | v0.1.22, 2026-12-12 (4 versions) | "Read, check, fix and convert embroidery machine files (PES, DST, JEF, EXP, VP3, PEC) in the browser or Node, with ZigZag's engine as WebAssembly" |
| `ricuci` | MIT | 2026-07-05 | v0.4.0, 2026-09-19 | "Universal embroidery file converter (VIP, ZHS, PES, DST, JEF, VP3, HUS, EXP and more) — 100% local" |
| `p5.embroider` | LGPL-2.1-or-later | 2025-03-27 | v0.3.3, 2026-11-16 (13 versions) | "a p5.js library for creating digital embroidery patterns" |
| `@guillaumemmm/fontstitch` | MIT | 2026-10-25 | v0.1.0 | "Embroidery lettering from fonts: cut once into stitchable pieces, stitched at any size" |
| `@overpunch/threadtext` | MIT | 2026-09-25 | v0.5.1, 2026-11-14 | "Procedural stitched-text effects rendered with Canvas 2D" |
| `@absolutejs/commerce-machines` | n/a | n/a | 0.1.0-beta.0, 2026-08-26 | "Machine registry (embroidery, DTG…) and DST/EXP/PES/JEF stitch…" |
| `embroidery` | MIT | 2020 | last modified 2022-05 | (no useful description; stale) |
| `jef2img` | MIT | 2020 | 1 version, 2022 | "converting embroidery jef file into image" (Node; stale) |

Sources: [npm tsembroidery](https://registry.npmjs.org/@guillaumemmm%2Ftsembroidery), [npm zigzag-embroidery](https://registry.npmjs.org/zigzag-embroidery), [npm ricuci](https://registry.npmjs.org/ricuci), [npm p5.embroider](https://registry.npmjs.org/p5.embroider), [npm fontstitch](https://registry.npmjs.org/@guillaumemmm%2Ffontstitch), [npm threadtext](https://registry.npmjs.org/@overpunch%2Fthreadtext), [npm search "embroidery"](https://registry.npmjs.org/-/v1/search?text=embroidery&size=25), [npm embroidery](https://registry.npmjs.org/embroidery), [npm jef2img](https://registry.npmjs.org/jef2img)

### Inferences
- **Client-side (single HTML page):**
  - tsembroidery, zigzag-embroidery (WASM) and ricuci are the candidates for reading or writing DST/PES in the browser and drawing previews as SVG or Canvas.
  - tsembroidery is the most established of them: 20 versions over 17 months, MIT, with SVG rendering and SVG-to-stitch built in.
  - All of these are young and probably have one maintainer each, so test their PES output on a real Brother machine before relying on them in production.
- **Server-side (Python):**
  - pyembroidery is the safe production choice for format conversion and for generating PNG/SVG previews.
  - Ink/Stitch is the strongest open-source tool for real digitising from SVG artwork: fill, satin, running stitch, lettering and cross stitch. It would run as a headless Inkscape + Ink/Stitch worker on a server and cannot run in a browser.
- Because the label stitches by hand, Ink/Stitch's new cross-stitch type and its stitch-plan output could also produce hand-stitch guides, not just machine files. This is unverified for that use.

### Gaps
- **Ink/Stitch details not verified:** inkstitch.org and GitHub were unreachable, so I could not confirm its licence or the exact form of its command-line interface. From background knowledge, unverified: GPL-3.0, Python, and a headless CLI that runs the extension through `inkstitch` / Inkscape command-line actions.
- **Ink/Stitch stitch types not verified:** I could not confirm the current list of stitch types (auto-fill, contour/guided/meander fill, satin, E-stitch, bean/running, ripple, lettering fonts).
- **libembroidery / Embroidermodder:** I could not reach either repo and no search returned current release data. From background knowledge, unverified: C, zlib-style licence, with long-running alpha status for Embroidermodder 2. Its current maturity and last release are unknown.
- **pystitch:** I could not confirm whether it is an official successor or a fork of pyembroidery; it has no home page on PyPI.
- **Usage and repo data:** npm download counts were blocked, so I have no usage data for the JS packages, and I could not view their repo stars or issues.

## 2. Browser stitch preview and simulation

### Takeaway
Mainstream platforms show customers an *approximate* "realistic" mock-up before digitising. They show a stitch-direction "digitization preview" only after a professional has digitised the file.

Wilcom offers the only commercial cloud API found that renders true stitched previews ("TrueView") from real stitch data. For a single HTML page, open-source JS libraries can draw stitch paths as SVG or Canvas. Effects such as thread sheen and satin direction must be added with custom Canvas/WebGL shading; no off-the-shelf open-source realistic renderer was found.

### Cited Findings
- **Printful's two previews.** Printful separates the Mockup Generator, which is built from the design file before digitising, from a "digitization preview". The digitization preview uses the digitised file, shows stitch direction, and "will always be more accurate than the mockup". (search summary) — [Printful Graphics and Embroidery Guide](https://www.printful.com/graphics-and-embroidery-guide); [Printful embroidery digitizing](https://www.printful.com/embroidery-digitizing)
- Printful's Design Maker "Realistic Mockup Preview" gives "a close visual estimate, but it won't be 100% exact". The finished stitching can also differ slightly from the digitization preview because thread tightens. (search summary) — [Printful custom embroidery](https://printful.com/custom-embroidery)
- Printful has also announced a combined mockup and embroidery-file generator for hats. — [Printful press](https://www.printful.com/press/printful-develops-the-worlds-first-mockup-and-embroidery-file-generator-for-hats)
- A competitor's comparison says Printful's preview is closer to an "effect" than a full stitch render. This is an opinion from a commercially interested source. — [Dynamic Mockups, 2026 embroidery mockup generators](https://dynamicmockups.com/?p=58811)
- **Wilcom's Embroidery Web API (EWA)** is a cloud-hosted REST API authenticated by App ID and App Key, and it is hosted on AWS.
  - `api/bitmapArtTrueview` auto-digitises a bitmap and returns a TrueView preview with estimated design info.
  - `api/bitmapArtDesign` and `api/vectorArtDesign` return production embroidery.
  - (search summary) — [EWA API technical notes](https://help.wilcom.com/portal/en/kb/articles/ewa-api-technical-notes); [Auto-digitizing calls](https://help.wilcom.com/portal/en/kb/articles/auto-digitizing-calls); [EWA business case](https://help.wilcom.com/portal/en/kb/articles/business-case); [developer.wilcom.com](https://developer.wilcom.com/)
- **Browser file viewers.** The "Embroidery Viewer and Converter" Chrome extension and Google Workspace add-on views and converts PES, DST, EXP, JEF, VP3, U01, PEC and G-code. Reviews mention daily free limits, an ad-blocker prompt and PES failures, and the add-on requests Drive access. — [Chrome Web Store](https://chromewebstore.google.com/detail/embroidery-viewer-and-con/dhecljdbpaninichncjocoljjihkfacj); [Workspace Marketplace](https://workspace.google.com/marketplace/app/embroidery_viewer_and_converter/397239404956)
- **Open-source rendering.**
  - tsembroidery renders PES/DST as SVG.
  - zigzag-embroidery runs as WASM in the browser.
  - `@overpunch/threadtext` produces "procedural stitched-text effects rendered with Canvas 2D".
  - — [npm tsembroidery](https://registry.npmjs.org/@guillaumemmm%2Ftsembroidery); [npm zigzag-embroidery](https://registry.npmjs.org/zigzag-embroidery); [npm threadtext](https://registry.npmjs.org/@overpunch%2Fthreadtext)
- pyembroidery can write PNG and SVG, which makes server-side preview images possible. — [GitHub pyembroidery](https://github.com/EmbroidePy/pyembroidery)

### Inferences
- Two tiers of preview fit VARJO_PRIVÉ:
  1. **Instant, client-side.** A Canvas/WebGL "stitched effect" for customers' artwork: a satin-direction texture, directional highlights for sheen, and thread-colour swatches from DMC or Madeira palettes. This works in a single HTML page.
  2. **Accurate stitch-based preview.** Either render a real DST/PES from the digitiser in the browser with tsembroidery or zigzag, or use Wilcom EWA TrueView from a server.
- For hand embroidery the important preview is stitch *type* (satin, long-and-short, French knot, chain, zardozi or aari), not machine stitch data. A custom texture-based renderer is therefore more relevant than machine-file viewers.

### Gaps
- I could not confirm how Hatch's own on-screen "3D/TrueView" rendering works or whether Hatch has a web viewer; I could not fetch any source.
- No open-source WebGL thread-sheen renderer was found in this session's searches. This was not exhaustive.
- I found nothing confirming a "Wilcom Embroidery Connect web" or "TrueSizer web" product as of 2026. TrueSizer's current status is unverified and may be outdated or discontinued.

## 3. Auto-digitising: APIs, services, pricing and quality

### Takeaway
- **Wilcom EWA** is the one enterprise-grade API found. It auto-digitises bitmaps and vectors to TrueView and machine files and charges per call, with pricing on request.
- **Desktop auto-digitisers** are perpetual licences: Hatch 4 Digitizer costs USD 1,199 list.
- **Brother Artspira+** is a subscription from USD 12.99 a month at US launch, with a CAD 17.99 Premium tier in Canada.
- **AI startups.** Many small 2025–26 tools offer one-click image-to-DST conversion. None has independently verified quality.
- **Human services.** Human digitising typically costs USD 10–25 per design with a 24–48 h turnaround.
- **Quality.** Auto-digitising remains weak for small lettering and script or handwriting. Professionals still hand-build lettering.

### Cited Findings

**Wilcom**
- EWA auto-digitising is a paid feature that is not included in standard API plans. It converts image → EMB → TrueView PNG or machine file and is "charged per call" because the requests are resource-intensive. Pricing goes through support@wilcom.com. (search summary) — [Auto-digitizing calls](https://help.wilcom.com/portal/en/kb/articles/auto-digitizing-calls); [EWA FAQs](https://help.wilcom.com/portal/en/kb/wilcom-international/embroidery-web-api/faqs)
- EWA's auto-digitising uses EmbroideryStudio technology. — [EWA capabilities](https://help.wilcom.com/portal/en/kb/articles/ewa-capabilities); [Understanding auto-digitizing](https://help.wilcom.com/portal/en/kb/articles/autodigitizing-concept)
- Wilcom's desktop line now includes "EmbroideryStudio 2026", with release notes for v28, and an "EmbroideryStudio Digital Edition". The name "e4.x" is outdated. — [EmbroideryStudio 28 release notes](https://docs.wilcom.com/embroiderystudio/28/en/downloads/ReleaseNotes.pdf); [wilcom.com](https://wilcom.com/)
- EmbroideryHub software, which manages EmbroideryConnect WiFi devices, appears on Wilcom's legacy product page. Wilcom also offers a cloud workspace and library. — [legacy.wilcom.com](https://legacy.wilcom.com/Products.aspx); [wilcom.com/workspace](https://wilcom.com/workspace?aff=5)

**Hatch (made by Wilcom)**
- Hatch is a perpetual licence ("pay once and own it") with no subscription; FlexPay instalments start at about USD 2 a day. — [Hatch FAQ](https://hatchembroidery.com/faq); [Hatch FlexPay](https://hatchembroidery.com/flexpay)
- **Hatch Embroidery 4 Digitizer:** USD 1,199 list. The intro price of USD 899 ended 14 June 2026. — [Hatch pricing](https://hatchembroidery.com/pricing)
- **Hatch Digitizer 3 (superseded):** USD 1,099 regular price, with a USD 799 Black Friday 2025 offer. — [Hatch Stitch Fest T&Cs](https://hatchembroidery.com/stitch-fest/termsandconditions)
- Hatch describes auto-digitising as one-click conversion of bitmap and vector art. — [Hatch](https://hatchembroidery.com/)

**Brother Artspira**
- Artspira+ launched at USD 12.99 a month. Key features include auto-digitising and portrait conversion. — [Brother PR via Seeking Alpha](https://seekingalpha.com/pr/19482627-brother-expands-inspiration-with-the-introduction-of-artspira-a-subscription-plan-offering)
- Brother Canada lists a Premium tier at CAD 17.99 a month, with a 1-month free trial and a yearly option that saves 20%. (search summary) — [Brother Canada Artspira](https://www.brother.ca/en/sewing-crafting-artspira-app)
- In the US the plan has a 12-month lock-in with no refunds. Image-to-embroidery conversion needs the subscription. — [Brother USA Artspira+ FAQ](https://www.brother-usa.com/apps/sewing-embroidery/artspira/artspira-faqs/artspira-plus); [App Store](https://apps.apple.com/us/app/1590796710)

**Embrilliance**
- Embrilliance Essentials sells for USD 139 at a Walmart listing. — [Walmart](https://www.walmart.com/c/kp/digitize-embroidery-software)
- Embrilliance's help pages cover font-creation tips for its StitchArtist digitiser. — [Embrilliance help](https://embrilliance.com/Help/Platform%20Win%201169/digitizingtipsforfontcreation.htm)

**AI auto-digitising tools (2025–26; vendor claims only)**
- StichAi (StichAI LLC): photo to DST, PES or JEF, with the first design free. — [stichai.pro](https://stichai.pro/)
- EmbroidAI: AI auto-digitising plus a browser editor for colours, density and underlay, with DST and other exports. — [embroidai.com](https://www.embroidai.com/)
- Embrizo: browser-based, with background removal and colour separation; it targets ChatGPT-generated images. — [embrizo.com](https://www.embrizo.com/)
- Figitize: "visual AI" that recognises text and badges, with DST output. — [figitize.ai](https://figitize.ai/)
- StitchFast: pay-per-design DST, claiming underlay and pull compensation. — [stitchfast.co.uk](https://stitchfast.co.uk/dst-file-converter)
- Stitch AI: credit-based. — [stitchai.us](https://stitchai.us/)
- AIPrintReady: a free JPG/PNG/SVG-to-DST converter. — [aiprintready.com](https://aiprintready.com/)
- StitchForge: DST, PES, JEF and EMB output. — [stitchforge.com](https://stitchforge.com/)
- None of the search results reported funding or independent quality tests for these tools. (search summary)

**Human digitising services**
- US providers' standard rates run USD 15–25 per simple design, or USD 0.50–1.50 per 1,000 stitches. — [Magnetic Hoop guide](https://www.magnetichoop.com/blogs/news/embroidery-digitizing-online-ultimate-guide-to-services-software-solutions)
- Individual shops publish their own tiers:
  - One shop lists USD 10 for simple designs, with a 3–6 h express option for an extra USD 5. (search summary) — [Absolute Digitizing](https://absolutedigitizing.com/embroidery-digitizing-price); [emdigitizer](https://emdigitizer.com/?p=166)
  - Another lists 4–12 h standard turnaround and charges USD 10 extra for rush. (search summary) — [Absolute Digitizing](https://absolutedigitizing.com/embroidery-digitizing-price)
- Standard turnaround is commonly 24–48 h. Fiverr gigs exist, for example "digitizing into DST fast turnaround", but their prices were not visible in what I retrieved. — [Fiverr capragraphics](https://fiverr.com/capragraphics/do-embroidery-digitizing-into-dst-fast-turnaround); [Fiverr superlative000](https://fiverr.com/superlative000/do-quality-embroidery-digitizing)
- Printful charges digitisation and adjustment fees. The amounts were not retrieved. — [Printful help](https://help.printful.com/hc/en-us/articles/360014009540-What-are-digitization-and-adjustment-fees-for-embroidery)

**Auto-digitising quality**
- Auto-digitised TrueType fonts gave "rather sub-optimal" results at small sizes. Professionals build curved stitch sections by hand instead. — [EduTech wiki, Stitch Era lettering](https://edutechwiki.unige.ch/en/Stitch_Era_-_lettering)
- Melco's small-lettering rules (from 2014-era guidance, so possibly dated):
  - columns at least 1.2 mm wide;
  - minimum letter height 0.20 in on garments and 0.25 in on hats;
  - use micro alphabets.
  - — [Melco Small Lettering](https://melco.zendesk.com/hc/en-us/articles/202861315-Small-Lettering)
- Script fonts need special rules so that each letter's tail joins the next. — [Wilcom script fonts](https://docs.wilcom.com/embroiderystudio/26/en/OnlineHelp/Management/custom_fonts/Digitizing_script_fonts.htm)
- Run-stitch fonts are recommended under 5 mm. — [Brother tiny fonts](https://www.brother-usa.com/blogs/stitching-sewcial/quick-tip--sewing-with-tiny-fonts)
- See also the Impressions small-lettering guide. — [Impressions: how to digitize small lettering](https://impressionsmagazine.com/how-to-digitize-small-lettering/)

### Inferences
- **Lettering, names and monograms.** Use built-in keyboard or embroidery fonts: Ink/Stitch lettering, Hatch/Wilcom fonts, or the fontstitch JS library. Auto-digitising text from images works poorly.
- **Handwriting** (for example a customer's signature). Convert it to a centre-line path and stitch it as running or bean stitch, or as a narrow satin. Treat it as a semi-manual step.
- **Florals and logos.** AI or auto-digitising tools give a usable first draft, but a human digitiser should review them before machine production.
- **Rough INR equivalents** at about ₹85–90 per USD, an assumed rate not sourced here:
  - Hatch 4 at USD 1,199 is roughly ₹1.0–1.08 lakh.
  - Artspira+ at USD 12.99 a month is roughly ₹1,100–1,170.
  - Human digitising at USD 10–25 is roughly ₹850–2,250 per design.
- Indian digitising vendors are likely cheaper than these US rates, but I found no sourced INR price.

### Gaps
- I found no published price for Wilcom EWA, for auto-digitising per-call charges, or for the plans of any AI startup.
- I found no StitchArtist price and no current Embrilliance list prices from embrilliance.com.
- I found no INR pricing for any product.
- I found no independent 2025–26 benchmark or Reddit consensus on AI auto-digitising quality. The quality notes rely on vendor and older trade guidance.
- I found no India- or UAE-specific digitising marketplaces or price data.

## 4. Thread colour systems: DMC, Madeira, Isacord and Robison-Anton

### Takeaway
DMC (the main brand for hand embroidery) has good community datasets: an MIT-licensed CSV of 454 shades. However, DMC has never published official RGB or hex values, so every dataset is an estimate.

For machine threads (Madeira, Isacord, Robison-Anton), the most practical open source found is Ink/Stitch's bundled palettes of more than 60 manufacturers in GIMP .gpl text format. pyembroidery has internal thread tables. I found no standalone JSON/CSV for Madeira or Isacord with clear licensing.

### Cited Findings
- **sharlagelfand/dmc** is an MIT-licensed DMC floss dataset of 454 shades, compiled from adrianj/CrossStitchCreator. It corrects RGB/hex for DMC 309, 3848 and 3849. — [DMC dataset MIT licence](https://pantonecolors.net/licenses/dmc-dataset-mit.txt)
- Other DMC datasets:
  - a Wolfram Data Repository resource with DMC names and colour specs — [Wolfram DMC Thread Colors](https://datarepository.wolframcloud.com/resources/JonMcLoone_DMC-Thread-Colors)
  - a GitHub repo with about 460 DMC colours — [cmmsnow/dmc-threads](https://github.com/cmmsnow/dmc-threads)
  - a Google Sheet version — [dmc-thread-google-sheet](https://github.com/camilogarcialarotta/dmc-thread-google-sheet)
  - a GitHub gist — [gist](https://gist.github.com/trh0/3c0500787630b8d16757e50c67615669)
  - the Go package go-c2dmc for RGB-to-DMC matching, whose own README says hex conversion is currently unusable — [go-c2dmc](https://awesome.ecosyste.ms/projects/github.com%2Fsyke99%2Fgo-c2dmc)
- DMC has never released RGB or hex values, so community values are estimates and screens vary. — [BraceletBook forum](https://www.braceletbook.com/forum/1_newbies/29657_rgb-values-from-manufacturer-color-charts); [cross-stitched.com DMC chart](https://cross-stitched.com/blogs/what-is-cross-stitch/dmc-thread-colour-chart)
- Ink/Stitch bundles palettes from more than 60 thread manufacturers as .gpl files and can generate or export custom palettes. (search summary) — [Ink/Stitch features](https://inkstitch.org/features); [Ink/Stitch thread colour docs](https://inkstitch.org/docs/thread-color)
- The EduTech wiki has a thread colour chart page, including Madeira Polyneon and Rayon columns. — [EduTech wiki thread colour](https://edutechwiki.unige.ch/en/Embroidery_thread_color_and_chart)
- InkSoft documents built-in thread libraries for its commercial decorator platform. — [InkSoft Thread Libraries](https://help.inksoft.com/hc/en-us/articles/46724054925979-Thread-Libraries)
- An unverified Scribd conversion chart maps DMC to Madeira and Floriani. — [Scribd](https://www.scribd.com/document/904726225/Thread-Conversion-Chart)

### Inferences
- For a client-side studio, ship one static JSON built from the MIT DMC CSV for hand-embroidery colour picking. It is small enough to embed in a single HTML page.
- For machine thread charts, parse Ink/Stitch's .gpl palettes into JSON. Ink/Stitch's licence would apply to that data; GPL is likely but unverified. Brand RGB values are approximations, so physical shade cards remain the reference for customer sign-off.
- Anchor, the other major hand-floss brand in India, is worth including through DMC↔Anchor conversion charts. I did not research this.

### Gaps
- **Ink/Stitch palettes:** I could not confirm which Madeira, Isacord or Robison-Anton files are among them, or the licence of the palette data.
- **Official manufacturer data:** I found no official machine-readable colour data from Madeira, Isacord (Amann) or Robison-Anton, and their terms of use are unknown.
- **pyembroidery thread tables:** I could not confirm which brands they include. The README says it carries no colour tables beyond format-specific ones.

## 5. Hand-embroidery workflow tools

### Takeaway
Most "image to pattern" apps on the market are grid-based cross-stitch tools: photo to grid with DMC matching and a PDF chart. I found no mature tool that turns artwork into a freeform hand-embroidery stitch guide (stitch types, directions, colour-numbered regions, tracing template).

VARJO_PRIVÉ will probably need a custom generator. It could combine SVG artwork, region labels, DMC codes from the MIT dataset and a printable PDF. Ink/Stitch's new cross-stitch type covers the grid case.

### Cited Findings
- Pixie Stitch (iPad, free) turns a photo into a cross-stitch grid with DMC matching and a stash tracker. — [App Store Pixie Stitch](https://apps.apple.com/th/app/pixie-stitch/id6790222182)
- Pixel2Stitch uses the DMC palette of 350+ colours, offers patterns of 50–300 stitches and estimates thread consumption. — [App Store Pixel2Stitch](https://apps.apple.com/dk/app/pixel2stitch/id6753175525)
- Stitch Designer (Windows) converts images with DMC, Anchor or Madeira palettes and exports PDF or images. (search summary) — [Microsoft Store](https://apps.microsoft.com/detail/9nzc9pt58gwk)
- Cross Stitch Creator and Stitchly convert photos to patterns, and Cross Stitch Creator exports PDF. — [Cross Stitch Creator](https://apps.apple.com/app/id897287820); [Stitchly](https://apps.apple.com/app/id1467867656)
- StitchPal teaches stitches and offers AI photo-to-pattern conversion behind a Premium paywall. — [StitchPal](https://apps.apple.com/us/app/6756040790)
- Other apps found: Stitch Fiddle & Craft Maker, "Embroidery: Handmade Patterns" and StitchIt. — [Stitch Fiddle](https://apps.apple.com/app/id6759521479); [Embroidery: Handmade Patterns](https://apps.apple.com/app/id6752538106); [StitchIt](https://apps.apple.com/app/id6754695076)
- Several listings gate PDF export or large patterns behind in-app purchases. (search summary) — same App Store listings as above
- Ink/Stitch v3.3.0 added a Cross Stitch stitch type. — [Ink/Stitch v3.3.0](https://inkstitch.org/en/2026-07-31-v3.3.0)
- `p5.embroider` and `needlescript` are JS tools for generative embroidery patterns. — [npm p5.embroider](https://registry.npmjs.org/p5.embroider); [npm search](https://registry.npmjs.org/-/v1/search?text=embroidery&size=25)

### Inferences
- A client-side worksheet generator is feasible in one HTML page:
  1. Show the customer's SVG or traced artwork as a 1:1 outline for a print-and-transfer tracing template.
  2. Fill each region with a numbered label and its DMC code from the MIT dataset.
  3. Draw stitch-direction arrows from the satin-direction data a designer sets.
  4. Add a legend of stitch type and thread, then print to PDF through the browser.
- A server is needed only for raster-to-vector tracing at quality (for example potrace) or for Ink/Stitch.
- The same design data could feed both the customer preview (Section 2) and the artisan worksheet, and a machine DST/PES file via pyembroidery or tsembroidery when a machine is used.

### Gaps
- I found no dedicated freeform hand-embroidery pattern-sheet generator: one with stitch-type annotation, a tracing template and a stitch guide for aari, zardozi or chikankari. This is the clearest gap in the market and in this research.
- I did not research India-specific artisan tools such as Khatli/aari pattern software or trace-and-transfer services.
- I did not verify any pricing for the apps.
