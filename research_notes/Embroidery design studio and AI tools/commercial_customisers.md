# Commercial product-customiser platforms with embroidery: fit for VARJO_PRIVÉ (India/UAE hand-embroidery label)

> **Method note (read first).** Research date 14 Dec 2026. This session could not open vendor pages directly: fetches to `apps.shopify.com` and `customily.com` failed DNS resolution in the sandbox, so the session's network settings would need to allow them. All findings come from web-search result snippets of vendor pages, Shopify App Store listings, review aggregators and vendor documentation. Prices in particular are **search-snippet level, not verified against live pricing pages**, and several sources contradict each other (noted inline). INR figures are only given where a source published them. A rough USD→INR conversion is offered in Inferences as an *assumption*, not a sourced rate.

## 1. Platform profiles (2D/3D, embroidery features, personalisation, output, pricing, integrations, embeddability)

### Takeaway
None of the mainstream SaaS customisers (Zakeke, Customily, Kickflip, Teeinblue, Inkybay, Zepto) shows evidence of real embroidery engineering: stitch simulation, stitch-count limits, auto-digitising or DST/PES export. They treat embroidery as a *visual texture or decoration label* on a 2D/3D mock-up and output print-style files (PNG/PDF/SVG). True stitch-level preview and machine-file output exist only in the print-on-demand (POD) stacks (Printful, Printify), which fulfil the orders themselves, and in the Wilcom Embroidery Web API (developer-level and subscription-priced). Threekit and Expivi are enterprise 3D configurators with quote-only pricing, so they are overkill for about 20 products.

### Cited Findings

**Zakeke (Visual Product Customizer, 2D + 3D/AR)**
- The help centre describes the customiser as letting "your customers personalize printable, engravable, and embroiderable products in real time". Integrations include Shopify, WooCommerce and others. — [Zakeke Help Center](https://zakeke.zendesk.com/); [Zakeke Help Center: Features](https://zakeke.zendesk.com/hc/en-us/sections/360003092774-Features)
- No dedicated Zakeke embroidery article (stitch preview, thread palette, DST export) was found. Searches for "Zakeke embroidery DST/stitch preview" returned only generic embroidery-software material. — [search via Zakeke Help Center](https://zakeke.zendesk.com/hc/en-us/sections/360003118434)
- Pricing (sources conflict):
  - The vendor site, per a May 2026 snapshot, lists Starter $59/mo, Grow $127/mo and Scale $255/mo. — [xpay.sh Zakeke pricing](https://www.xpay.sh/saas-pricing/zakeke/)
  - An Aug 2026 comparison gives the Shopify App Store pricing as $69.90/mo for up to 10 products plus a 1.9% fee per sale, $129.90 for 50 products plus 1.7%, and $299.90 for 100 products plus 1.5%. — [print.app compare Zakeke](https://print.app/compare/zakeke)
  - G2 lists Starter from $79.90, Grow from $149.90 and Scale from $299.90. — [G2 Zakeke pricing](https://www.g2.com/products/zakeke/software_advice_form_fill/new)
  - There is a free tier for development stores only and a 14-day trial. A review criticises the stacking of subscription, product cap and up to 1.9% per custom sale. — [wiserreview Zakeke alternatives](https://wiserreview.com/blog/zakeke-alternatives/); [Capterra Zakeke pricing](https://www.capterra.com/p/162400/Zakeke/pricing/)
- A Wix app listing exists as well, so Zakeke has a footprint beyond Shopify and WooCommerce. — [Wix Market: Zakeke](https://ko.wix.com/market/zakeke-product-customizer)

**Customily (2D personalisation, with "embroidery" as a texture)**
- The feature page lists embroidery among textures: "Glitter, gold foil, embroidery, wood, and many more!" A review also describes it as "supporting unique textures and treatments like glitter, gold foil, and embroidery". — [Customily jewelry/design features](https://www.customily.com/jewelry-design); [CrazyEgg Customily review](https://www.crazyegg.com/blog/customily-review/)
- Standard pricing covers Shopify, Etsy, Amazon, WooCommerce and Shoplazza: "plans starting at $49 / month per platform" plus a transaction fee per item sold. — [Customily pricing](https://customily.com/pricing); [Customily Woo pricing](https://www.customily.com/pricing-woo)
- **Standalone (any other platform, i.e. a custom site): from $299/month per store plus transaction fees.** — [Customily standalone pricing](https://www.customily.com/standalone-pricing)
- For BigCommerce, Magento and Walmart there are per-product plans with a 12-product minimum: $96 for Preview, or $192 for Preview + Print File. — [Customily pricing (search snippet)](https://customily.com/pricing)
- The Shopify listing shows a free plan and free trial, rated 4.7 from 239 reviews (snippet). — [Shopify App Store: Customily](https://apps.shopify.com/customily-product-personalizer)
- Capterra says "Contact vendor", which conflicts with the vendor's own published $49. — [Capterra Customily](https://www.capterra.com/p/240090/Customily/pricing/)

**Kickflip (formerly MyCustomizer; 2D + 3D configurator)**
- Shopify listing: free to install, 14-day trial, "pay as you grow". A reviewer says the percentage-per-sale model suits larger businesses less well. — [Shopify App Store: Kickflip](https://apps.shopify.com/mycustomizer-1)
- BigCommerce and SourceForge: "$59/month + 1.95% to 0% per custom product sold". These may not match current Shopify terms. — [BigCommerce: Kickflip](https://www.bigcommerce.com/apps/kickflip/); [SourceForge: Kickflip](https://sourceforge.net/software/product/Kickflip)
- Features listed include 2D drawing, 3D imaging, real-time visualisation and pricing calculations. — [Capterra UK: MyCustomizer](https://www.capterra.co.uk/software/127171/mycustomizer)
- A review notes that **Kickflip does not apply Shopify Markets pricing**. That matters for a store selling in both INR and AED. — [Shopify App Store: Kickflip reviews](https://apps.shopify.com/mycustomizer-1/reviews?page=1)
- No embroidery-specific feature was found.

**Teeinblue (2D personalisation, POD-oriented)**
- New pricing from 3 March 2026:
  - Growth is $59/mo and includes 350 free orders/mo, then a 1.4% fee.
  - Premium is $159/mo and includes 1,000 free orders/mo, then a 1.0% fee.
  - An older "Blue" plan was $49/mo plus $0.10–0.40 per item. — [Teeinblue pricing](https://www.teeinblue.com/pricing); [Shopify App Store: Teeinblue](https://apps.shopify.com/teeinblue)
- Marketing mentions an "auto-generated print file with high quality". No mention of embroidery, DST or stitch files was found. — [Teeinblue Shopify page](https://teeinblue.com/pages/shopify)
- There is an Enterprise/"Boundless" tier, but its terms were not retrieved. — [Teeinblue Enterprise](https://teeinblue.com/pages/enterprise)

**Inkybay (2D product designer, decoration-method aware)**
- On Shopify it starts at $19.99/mo with a free trial. A third-party site reports a 21-day trial and four paid tiers, and the Starter tier is described as "0% Commission" with 5 GB of storage. — [Shopify App Store: Inkybay](https://apps.shopify.com/productsdesigner); [analyzify Inkybay](https://analyzify.com/shopify-apps/inkybay-product-personalizer)
- The BigCommerce listing says it works with "ANY decoration methods including embroidery". No stitch-count pricing or stitch preview was found. — [BigCommerce: Inkybay](https://www.bigcommerce.com/apps/product-customizer-by-inkybay)

**"Product Personalizer" apps (Zepto and similar)**
- Zepto Product Personalizer: Starter $9.99/mo for up to 50 personalisable products, with a free trial. It is rated 4.9 from 1,267 reviews on one listing page and 4.7 from 1,089 on another, so the counts are inconsistent. — [Shopify App Store: Zepto](https://apps.shopify.com/product-personalizer)
- A June 2026 review reports errors and add-on fees disappearing at checkout. Zepto blamed Shopify's Cart Transform Function limits (11M-instruction compute cap, 20 KB output). — [Zepto reviews](https://apps.shopify.com/reviews/2238484)
- Other cheap Shopify personalisers:
  - PIMW: $7.99–13.99/mo, rated 4.8 from 129 reviews. — [Shopify: PIMW](https://apps.shopify.com/add-on-builder)
  - Product Options & Customizer: free, or $14.90 Basic. — [Shopify: Product Customizer](https://apps.shopify.com/product-customizer)
  - Pressria: free to install, sells "custom print and embroidery items". It appears to be tied to its own fulfilment. — [Shopify: Pressria](https://apps.shopify.com/pressria-custom-goods-editor)
- No embroidery realism features were found for any of these. They are option and text-field tools.

**Threekit and Expivi (enterprise 3D configurators)**
- Neither publishes list prices. Expivi Business is "Contact Us" on G2, and Threekit "has not provided pricing information". — [G2 Expivi pricing](https://www.g2.com/products/expivi/pricing); [G2 Threekit pricing](https://www.g2.com/products/threekit-threekit/pricing)
- Expivi offers a 3D viewer, web AR and visual CPQ, and is aimed at SMBs. On G2, small businesses account for 54.2% of Expivi reviews and 51.7% of Threekit reviews. — [G2 Expivi vs Threekit](https://www.g2.com/compare/expivi-vs-threekit-threekit)
- A low-reliability pricing guide says Threekit, Expivi and others "hide pricing behind a demo". — [3D configurator cost guide](https://www-vsl-dev.pages.dev/3d-product-configurator-cost)

**Printful (Embroidery Design Maker, Mockup Generator, API)**
- Standard embroidery offers 15 thread colours, with up to 6 per design. "Unlimited color" embroidery is a paid option: any colour except metallic and neon, using white thread that is coloured during stitching. — [Printful: preparing design for embroidery](https://help.printful.com/hc/en-us/articles/28727397325340-How-should-I-prepare-my-design-for-embroidery); [Printful embroidery colours](https://support.printful.com/hc/en-us/articles/41396531482001)
- 3D puff:
  - It is available on hats only and cannot be combined with flat embroidery in the same area.
  - Line thickness must be 0.2–0.5″ with at least 0.05″ spacing.
  - Separate digitisation is needed, with a one-time fee per design. — [Printful 3D puff](https://help.printful.com/hc/en-us/articles/19562397552796-What-is-3D-puff-embroidery-and-how-does-it-work)
- Mockup Generator vs digitisation preview: the Mockup Generator shows the design outcome, but "the digitization preview will always be more accurate than the mockup". — [Printful: preparing design for embroidery](https://help.printful.com/hc/en-us/articles/28727397325340-How-should-I-prepare-my-design-for-embroidery)
- Digitisation and adjustment fees apply to embroidery. — [Printful digitisation fees](https://help.printful.com/hc/en-us/articles/360014009540-What-are-digitization-and-%20adjustment-fees-for-embroidery)
- Printful press release: "world's first mockup and embroidery file generator for hats". — [Printful press](https://www.printful.com/press/printful-develops-the-worlds-first-mockup-and-embroidery-file-generator-for-hats)
- API v2 (still beta):
  - "Some product types allow for additional options (e.g. embroidery type and thread colors)".
  - Auto thread-colour detection is the default, and thread colours can be defined at layer level.
  - There is an optional `technique` field (e.g. DTG vs embroidery).
  - Mockups are async: `POST /v2/mockup-tasks`, then poll with `GET /v2/mockup-tasks`.
  - Rate limits are 120 req/min generally and 2–10 mockup tasks/min. — [Printful API v2 beta docs](https://developers.printful.com/docs/v2-beta/); [Printful SDK mockup generator](https://printful-sdk-js.netlify.app/docs/store-level-client/mockup-generator); [podvector guide](https://podvector.ai/articles/product-and-design-randd/mockups-and-product-photos/printful-mockup-generator-api)

**Printify**
- Jan 2026: launched pre-digitised "embroidery-ready fonts" at no extra cost, claimed to be unique among POD providers. — [Printify embroidery-ready fonts (repost)](https://rcnamericamdde.blogspot.com/2026/01/printify-introduces-embroidery-ready.html)
- Has a help article on "How do I create personalized embroidery products?", so personalised embroidery text is supported in its flow. — [Printify help: personalised embroidery](https://help.printify.com/hc/en-us/articles/38119033469713-How-do-I-create-personalized-embroidery-products)
- Embroidery range includes hats, t-shirts, sweatshirts and polos. — [Shopify blog: POD embroidery](https://www.shopify.com/blog/print-on-demand-embroidery)
- Publishes embroidery quality standards. — [Printify embroidery quality standards](https://printify.com/printify-embroidery-quality-standards/)
- Most embroidery jobs cost $5–30 per item. Shops pricing per stitch typically charge $1–3 per 1,000 stitches. — [Printify: how much does embroidery cost](https://printify.com/blog/how-much-does-embroidery-cost)

**Gelato**
- Launched embroidery in January 2024. A 2026 article says it offers flat embroidery only, with 3D puff "coming soon". — [Gelato embroidery launch](https://gelato.com/news/gelato-launches-embroidery-and-hundreds-of-new-products); [Gelato best embroidery services](https://www.gelato.com/au/blog/best-embroidery-services)
- A Gelato blog in Japanese claims a Printful–Printify merger was announced in Nov 2026. This is **unverified**: it is a competitor's marketing piece and no independent confirmation was found. — [Gelato JP blog](https://www.gelato.com/ja/blog/printful-and-printify-merger)

**Qikink (India POD) and Printrove**
- Qikink offers embroidery POD in India: "Product price + Rs. 50 minimum cost for embroidery charges", "free digitising of embroidery designs", and shipping at Rs. 60 pan-India. This comes from a self-published Qikink page and may be dated. — [Qikink custom embroidery POD](https://qikink.com/custom-embroidery-print-on-demand/); [Qikink embroidered hoodies blog](https://qikink.com/blog/custom-embroidered-hoodies-india/)
- Qikink has a Shopify app. — [Shopify App Store: Qikink](https://apps.shopify.com/qikink-print-on-demand-dropshipping)
- Printrove's Shopify app is free to install and lists t-shirts, mugs, phone cases and posters. No embroidery offering or pricing was found. — [Shopify App Store: Printrove](https://apps.shopify.com/printrove-print-on-demand-dropshipping)

**Embroidery-specific tools found during research**
- **Wilcom Embroidery Web API (EWA)**: a cloud REST service (XML) for adding embroidery to websites and e-commerce.
  - Previews: "TrueView" realistic transparent PNG previews at 96–300 DPI, plus a faster, lower-fidelity lettering preview.
  - Editing: endpoints change text, font and colour in existing designs.
  - "Colorways" map garment colours to thread colours.
  - Outputs production stitch files.
  - Access: 30-day free trial and tiered subscription plans (prices not retrieved), with sample apps in Node.js, Python and PHP. — [Wilcom web API](https://wilcom.com/web-api); [EWA capabilities](https://help.wilcom.com/portal/en/kb/articles/ewa-capabilities); [Wilcom developer plans](https://developer.wilcom.com/plans); [EWA production-ready lettering](https://help.wilcom.com/portal/en/kb/wilcom-international/embroidery-web-api/faqs/articles/production-ready-lettering)
  - Case studies:
    - Cubbies (personalised gifts) uses it for real-time embroidered previews on its own site. — [Wilcom: Cubbies](https://wilcom.com/resources/blog/cubbies-automate-its-business-process-with-wilcoms-embroidery-web-api)
    - Sheer Custom built a customiser app on it, and said Shopify, WooCommerce and Etsy merchants need developer help to integrate. — [Wilcom: Sheer Custom](https://wilcom.com/resources/blog/wilcoms-embroidery-web-api-used-in-sheer-customs-ecommerce-app)
  - DST files carry no colour data, only stitches and stop codes. For accurate thread colours, work from the source EMB file. — [Wilcom: colours in machine files](https://help.wilcom.com/portal/en/kb/articles/machine-files-colors)
- **Browser-based auto-digitisers.** These are maker tools, not storefront customisers, and their claims are vendor-stated:
  - Boldbobbin: auto-digitising, "realistic stitch preview", exports PES/DST/JEF/EXP/VP3 and more. — [Boldbobbin](https://boldbobbin.com/)
  - Stitchist: free, with a stitch-out simulator and push/pull compensation. Unlimited auto-digitise requires Pro. — [Stitchist](https://stitchist.app/)
  - THB Embroidery Studio: realistic stitch simulator, one-click DST, Isacord thread matching. — [THB Embroidery](https://www.thbembroidery.com/)
  - Ember: one-click auto-digitise. — [Ember](https://emberdesign.net/)
  - EmbroidAI: AI image to DST. — [EmbroidAI](https://www.embroidai.com/)
  - Embroid distinguishes AI tools that only make "a picture that resembles embroidery" from those that generate real stitch data. — [Embroid](https://embroid.app/)

### Inferences
- **For about 20 products, the cheapest credible SaaS options on Shopify** are Inkybay (from $19.99/mo, 0% commission on Starter), Zepto ($9.99/mo) and Customily or Teeinblue ($49–59/mo plus fees). Zakeke's 10-product Starter cap (per print.app) would be too small for 20 products, forcing the $127–130 tier plus about 1.7% per sale.
- **For a custom (non-Shopify) site**, the realistic SaaS options narrow to Customily Standalone ($299/mo plus fees), Zakeke (WooCommerce and an API/other-platform route; its custom-site terms were not confirmed) or Wilcom EWA. That is expensive relative to a 20-product label.
- **Indicative INR (assumption, not sourced):** at roughly ₹85–90 per USD, $19.99 is about ₹1,700–1,800/mo, $59 about ₹5,000–5,300/mo, $129.90 about ₹11,000–11,700/mo, and $299 about ₹25,400–26,900/mo, before GST and transaction fees.
- None of the SaaS customisers reproduces hand embroidery (zardozi, aari, French knots and similar). They imitate machine embroidery at best.

### Gaps
- Live, verified 2026 pricing for every vendor: vendor and Shopify pages could not be fetched, and the figures are search snippets with conflicts (especially Zakeke).
- Whether Zakeke offers an embroidery-specific mode (thread palette, stitch simulation, DST export). Nothing was found either way.
- Kickflip's current Shopify plan prices, Inkybay's higher tiers, Customily's per-item transaction-fee amounts, and Wilcom EWA subscription prices.
- Printrove embroidery: no evidence it offers embroidery.
- Gelato's and Printify's exact embroidery colour limits and mockup fidelity.

## 2. Which platforms show the most realistic embroidery preview (3D thread look, puff, satin)?

### Takeaway
On the evidence found, the most realistic stitch rendering comes from engines built on real stitch data: Wilcom EWA "TrueView" and Printful's digitisation preview. The general customisers (Customily, Zakeke, Teeinblue) apply a texture or overlay to flat artwork. Puff (3D) previews were found only at Printful, and only for hats.

### Cited Findings
- Wilcom EWA "TrueView" gives realistic transparent previews of stitched designs, with a faster, lower-fidelity lettering preview as an option. — [Wilcom EWA capabilities](https://help.wilcom.com/portal/en/kb/articles/ewa-capabilities); [Wilcom web API](https://wilcom.com/web-api)
- Printful says the digitisation preview is more accurate than its mockup, and the finished stitch-out can still differ slightly from that preview. — [Printful: preparing design for embroidery](https://help.printful.com/hc/en-us/articles/28727397325340-How-should-I-prepare-my-design-for-embroidery)
- Printful's 3D puff is hats only. — [Printful 3D puff](https://help.printful.com/hc/en-us/articles/19562397552796-What-is-3D-puff-embroidery-and-how-does-it-work)
- Gelato is flat-only, with puff "coming soon". — [Gelato best embroidery services](https://www.gelato.com/au/blog/best-embroidery-services)
- Customily markets "embroidery" as a texture alongside glitter, gold foil and wood. — [Customily features](https://www.customily.com/jewelry-design)
- Browser digitisers (Boldbobbin, THB, Stitchist, Ember) advertise "realistic stitch preview" or "stitch simulator" from real stitch data, but they are design tools, not shopper-facing widgets. — [Boldbobbin](https://boldbobbin.com/); [THB Embroidery](https://www.thbembroidery.com/); [Stitchist](https://stitchist.app/)
- Caution about "AI embroidery": some tools only generate images that look like embroidery, without real stitch data. — [Embroid](https://embroid.app/)

### Inferences
- For a luxury hand-embroidery label, a texture overlay (Customily or Zakeke style) may look less convincing than good photography of real samples combined with a monogram or text overlay. A custom studio using real photographed stitch swatches could plausibly beat the SaaS options on visual authenticity.
- Satin or long-and-short realism specifically: no SaaS customiser was found that claims satin-stitch directional rendering.

### Gaps
- No side-by-side visual comparison or independent review of embroidery preview realism across these vendors was found.
- Whether Zakeke's or Kickflip's 3D (WebGL) viewers can apply normal or bump maps to give embroidered areas a raised look was not confirmed.

## 3. Multi-language, INR and AED, Indian payment gateways and Shopify India

### Takeaway
Currency and checkout are largely handled by the store platform, not the customiser. On Shopify, Markets sets INR or AED per market, and the customiser's add-on pricing must respect that. Kickflip reportedly does not. No source confirmed INR or AED support, or Arabic/RTL support, for any specific customiser.

### Cited Findings
- Shopify Markets supports multiple languages, per-market currencies and pricing, market-specific domains or subfolders, and theme country/language selectors. Multi-currency checkout runs through Shopify Payments. — [Shopify dev: multiple currencies & languages](https://shopify.dev/docs/storefronts/themes/markets/multiple-currencies-languages); [Shopify Help: localization & translation](https://help.shopify.com/en/manual/markets/languages)
- Kickflip reportedly does not apply Shopify Market pricing, so add-on prices can be wrong in non-base markets. — [Shopify App Store: Kickflip reviews](https://apps.shopify.com/mycustomizer-1/reviews?page=1)
- Zepto's add-on pricing relies on Shopify's Cart Transform Function. A user reported fees disappearing at checkout. — [Zepto reviews](https://apps.shopify.com/reviews/2238484)
- Qikink and Printrove are India-based, with INR pricing and Shopify apps. — [Qikink](https://qikink.com/custom-embroidery-print-on-demand/); [Shopify App Store: Printrove](https://apps.shopify.com/printrove-print-on-demand-dropshipping)

### Inferences
- For India plus UAE on Shopify, test the customiser's price add-ons in both INR and AED markets before committing. Option-price apps that use line-item properties or hidden variant products are the usual failure point.
- Indian payment gateways (Razorpay, PayU, Cashfree) attach at checkout and are independent of the customiser. With a custom site, the studio already controls this.
- Arabic/RTL text personalisation (for UAE monograms) is an important check for any SaaS customiser. It was not verified for any vendor.

### Gaps
- Arabic/RTL font support, Devanagari font support and per-vendor language packs for Zakeke, Customily, Teeinblue and Inkybay are unconfirmed.
- Whether Shopify Payments is available to an Indian-registered merchant in 2026 (which affects multi-currency) was not researched.
- No vendor statement on INR or AED handling was found.

## 4. For hand embroidery (not POD): which platforms let you keep your own fulfilment and receive a production sheet?

### Takeaway
The standalone customisers (Customily, Zakeke, Teeinblue, Inkybay, Kickflip, Zepto) are fulfilment-agnostic. The order arrives in the store with the personalisation data plus a generated print-style file or preview, which can serve as an artisan's production reference. The POD services (Printful, Printify, Gelato, Qikink) are built around their own machine-embroidery fulfilment and do not suit a hand-embroidery business except for side lines.

### Cited Findings
- Customily's per-product plans separate "Preview" ($96 per 12 products) from "Preview + Print File" ($192). The print-file add-on is the production artefact. — [Customily pricing](https://customily.com/pricing)
- Teeinblue advertises an "auto-generated print file with high quality". — [Teeinblue Shopify page](https://teeinblue.com/pages/shopify)
- Inkybay works with "ANY decoration methods including embroidery", so it is not tied to a printer. — [BigCommerce: Inkybay](https://www.bigcommerce.com/apps/product-customizer-by-inkybay)
- Zakeke covers "printable, engravable, and embroiderable products", with store integrations for Shopify, WooCommerce and others. — [Zakeke Help Center](https://zakeke.zendesk.com/)
- Printful, Printify, Gelato and Qikink fulfil the embroidery themselves on machines, using their digitising and thread-limit rules. Examples: Printful's 15 colours and maximum of 6 per design; Qikink's Rs. 50 minimum embroidery charge with free digitising. — [Printful colours](https://help.printful.com/hc/en-us/articles/28727397325340-How-should-I-prepare-my-design-for-embroidery); [Qikink embroidery](https://qikink.com/custom-embroidery-print-on-demand/)
- The Wilcom EWA outputs machine stitch files plus previews. That is useful only if VARJO_PRIVÉ also runs machine embroidery. — [Wilcom web API](https://wilcom.com/web-api)

### Inferences
- A hand-embroidery label needs a **job sheet**, not a DST file. A job sheet would hold text, font, size, placement, thread shades from the label's own palette, a motif ID and a preview image. The SaaS tools give a PNG/PDF and order metadata, but none was found to generate a hand-embroidery spec sheet with thread-shade codes. The current custom studio can do this precisely.
- The POD options could only serve a separate machine-embroidered, low-cost line (e.g. Qikink for Indian merch). They are not a fit for the core hand-embroidered products.

### Gaps
- Exact output file formats (SVG vs PNG vs PDF, DPI, layered or not) for each SaaS customiser were not confirmed.
- Whether any SaaS lets you define a custom thread palette with your own shade codes (e.g. Anchor or DMC numbers) that flows into order data was not confirmed.

## 5. Trade-offs: SaaS customiser vs the current custom single-file studio (cost, control, look, SEO, speed)

### Takeaway
For about 20 products sold on a custom site, a SaaS customiser adds recurring cost: roughly $20–300/mo plus up to 1.9% per sale. It also adds platform lock-in, and its embroidery look is generic and machine-like. Its gains are maintenance offload, 3D/AR (Zakeke, Kickflip) and ready-made admin. The custom studio wins on cost, brand look, hand-embroidery-specific output and control. It loses on 3D/AR and needs in-house upkeep.

### Cited Findings
- **Cost**:
  - Zakeke on Shopify: $69.90–299.90/mo plus 1.9–1.5% per sale, with product caps. — [print.app compare Zakeke](https://print.app/compare/zakeke)
  - Customily: $49/mo per platform plus a per-item fee on Shopify or WooCommerce; $299/mo plus fees standalone. — [Customily pricing](https://customily.com/pricing); [Customily standalone](https://www.customily.com/standalone-pricing)
  - Kickflip: $59/mo plus up to 1.95% per custom sale. — [BigCommerce: Kickflip](https://www.bigcommerce.com/apps/kickflip/)
  - Teeinblue: $59–159/mo plus 1.0–1.4% above order allowances. — [Teeinblue pricing](https://www.teeinblue.com/pricing)
  - Inkybay: from $19.99/mo. — [Shopify App Store: Inkybay](https://apps.shopify.com/productsdesigner)
- **Lock-in and stacking fees**: one review describes Zakeke as stacking a subscription, a product cap and up to 1.9% of every custom sale. — [wiserreview Zakeke alternatives](https://wiserreview.com/blog/zakeke-alternatives/)
- **Platform limits affect SaaS reliability**: the Shopify Cart Transform limits cited by Zepto, and Kickflip's lack of Markets pricing support. — [Zepto reviews](https://apps.shopify.com/reviews/2238484); [Kickflip reviews](https://apps.shopify.com/mycustomizer-1/reviews?page=1)
- **The developer route to real stitch realism exists but is heavy**: Wilcom EWA needs developer integration, and Sheer Custom notes that merchants "need developer help". — [Wilcom: Sheer Custom](https://wilcom.com/resources/blog/wilcoms-embroidery-web-api-used-in-sheer-customs-ecommerce-app)

### Inferences
- **SEO and speed**: SaaS customisers usually inject third-party JS and iframes, and 3D viewers (WebGL) add load weight. An inline single-file studio keeps content on-domain and can be optimised. This is general web-performance reasoning, not measured for these vendors.
- **Look**: the SaaS embroidery look is a generic texture, while the studio can use VARJO_PRIVÉ's own photographed hand stitches, which matters for a luxury positioning.
- **Hybrid option**: keep the custom studio as the primary experience. Optionally use the Printful API (mockup tasks) or a POD such as Qikink only for a separate machine-embroidered merch line. Consider Wilcom EWA only if machine embroidery becomes core.
- **When SaaS makes sense**: if the label moves to Shopify and wants 3D/AR quickly with no developer time, Zakeke (Grow tier, for more than 10 products) or Customily ($49) are the leading candidates, subject to INR/AED, Arabic-text and production-sheet testing.

### Gaps
- No measured page-weight or Core Web Vitals data for Zakeke, Customily or Kickflip embeds was found.
- No 2025–2026 independent (non-affiliate) comparison reviewing embroidery-specific realism was found. Most comparison pages are vendor- or affiliate-authored, e.g. Teeinblue's own "vs alternatives" page. — [Teeinblue vs alternatives](https://teeinblue.com/pages/teeinblue-vs-alternatives)
