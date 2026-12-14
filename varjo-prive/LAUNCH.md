# VARJO_PRIVÉ: launch handover

The whole shop is one file, `index.html`, plus photos in `img/`. There is no build step. Open `index.html` in a browser to see it.

Every setting below is near the top of the `<script>` in `index.html`. Search for the name shown.

## 1. Your contact details (`SHOP`)

```js
const SHOP={whatsapp:'',email:'',instagram:'',city:'',
 legalName:'',address:'',gstin:'',grievance:''};
```

Fill in what you have, for example `whatsapp:'+91 98xxx xxxxx'`. Anything left empty stays hidden.

Once a value is filled in:
- the contact page and the footer show the WhatsApp link (`wa.me`), the email link, the Instagram link and the studio city;
- the Terms page shows `legalName`, `address` and `gstin`;
- the Privacy page shows `grievance` (your grievance officer's name and email). Indian e-commerce rules expect one.

Nothing else needs changing.

## 2. Your prices

| Setting | What it controls | Now (samples) |
|---|---|---|
| `GAR` | Base price of each plain garment | Hoodie 2490, Sweatshirt 1990, T-shirt 1290, Shirt 2290, Kurti 2290 |
| `STITCH` and `CLEAN` | Price per embroidered piece by stitch style | Floral 1500, French knot 1000, Handwritten 600, Signature 500, other styles 400 |
| `cost()` | Fixed piece prices | Handwriting photo 900, back placement ×1.4, motifs 300–1300 |
| `FREE` | Free-shipping threshold | ₹4,999 in India / AED 250 in the UAE |
| `AED_RATE` | Rupees per dirham for UAE prices | 22.6 |
| `SHIPFEE` | Flat delivery fee below the free-shipping amount | ₹99 / AED 35 |
| `PAYSAVE` | Pay-online saving shown in India | ₹50 |
| `BR` | Brand-store hoodies (brand, name, price, colour) | Sample listings |

Shop prices for the designed pieces are worked out automatically: garment plus embroidery. That keeps the shop and the design studio from ever disagreeing. Change `GAR` or `STITCH`, and every product, the bag and checkout follow.

If the totals should keep ending in 90, keep the garment prices ending in 90 and the stitch prices in round hundreds.

After you set real prices, remove the footer line "Prices, timings and offers shown are samples." (search for `class="small samp"`).

## 3. Payments

Checkout shows an order summary and the note "On the live site, payment happens here (Razorpay or Stripe)". To take real payments:

- **India: Razorpay.** Create an account and finish its KYC. Use Razorpay Checkout, or a Payment Link per order, from the Checkout button (search `#checkout`).
- **UAE: Stripe or Telr.** Do the same for dirham payments.
- **Gateway approval.** Gateways ask for visible Terms, Privacy, Shipping, Returns/Refunds and Cancellation pages, plus your business name and contact details. The policy pages are under `POL`. Replace the sample text with your own before you apply.
- **Server side.** A payment gateway needs a small server or serverless function to create orders and verify payments. A single static file cannot do that safely on its own. The simplest route is a Shopify, Dukaan or WooCommerce store using these designs. The other route is a developer adding one serverless function, for example on Cloudflare or Vercel.

## 4. Orders and the studio chat

These parts are demos today:

- **The studio chat** sends automatic sample replies.
- **"Send to studio"** puts the full design summary into the chat: garment, colour, size, every piece with spelling, style, thread (DMC number), placement and size in cm, plus any handwriting image.
- **The custom order form and video-call booking** check every field, then show a confirmation on the page.

To receive them for real, connect the forms to an email or WhatsApp service: Formspree, a WhatsApp Business API provider, or your own server. Search for `On the live site` to find each place.

## 5. Putting it online

1. Upload `index.html` and the `img/` folder to any static host: Netlify, Vercel, Cloudflare Pages or GitHub Pages.
2. Point your domain at it.
3. Open a few pages on your own domain and check that shared design links ("Copy a link to this design") open correctly.

Link previews on WhatsApp and Instagram use the `og:` tags at the top of `index.html`. Once you have a domain, change `og:image` to the full address, for example `https://yourdomain.com/img/dhillon-600.jpg`.

Pages use `#` addresses (for example `yourdomain.com/#hoodies`). Search engines see the home page well but individual products less well. If search traffic for each product matters, a store platform such as Shopify gives each product its own page.

## 6. Before you go live

- [ ] `SHOP` details filled in, and the contact page shows them
- [ ] Real prices in `GAR`, `STITCH`, `BR`, `FREE`, `AED_RATE`
- [ ] Sample footer line removed
- [ ] Policy text (`POL`: shipping, returns, care, privacy, terms, cancellation) read and adjusted to your own terms
- [ ] Brand store: selling Nike, Adidas and other branded hoodies needs proof you bought them from an authorised source. Payment gateways may ask for it. Without it, hide the Brand store (remove `brand-store` from the menu and the footer) for launch.
- [ ] Dirham prices checked with your courier. The UAE copy says the dirham price is what the customer pays, so allow for duties and taxes.
- [ ] Payment gateway connected and tested with a ₹1 order
- [ ] Forms and studio chat delivering to you
- [ ] Your real product photos in `img/`: the original plus a 600px-wide `-600.jpg` copy of each. Photos used in the home slideshow and banner (`tulip-chest`, `garland-tee`, `dhaliwal`) should be at least 2000px wide. Today's are 787 to 1050px, so they look soft on large screens.
- [ ] Opened on your own phone over mobile data
