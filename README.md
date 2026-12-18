# tailorboys_concept# Tailorboys

Storefront prototype for Tailorboys, a South African wordmark clothing brand. The site is one page: shop, product details, bag, checkout, contact, and the policy pages.

## View it

Open `index.html` in a browser, or serve the folder so image paths load reliably:

```bash
python -m http.server 8765
```

Then go to [http://127.0.0.1:8765](http://127.0.0.1:8765).

## What’s on the site

- Home, with a hero, the four newest pieces, the Loud Letters banner, and shop by category
- Product cards grouped by style, with colour swatches on the same card
- Size choice before a sized piece can be added. Hats, the cap, the beanie, and the tote add as one size
- Bag, checkout, and order tracking on this device
- Contact, returns, FAQ, and the policy pages
- Forms check names, email, South African phone numbers, order numbers, and required fields before they send

## Delivery and contact

These are the details used in the prototype:

- Free delivery in Kwaggafontein, Tweefontein, and Kwamhlanga
- Nationwide delivery across South Africa is R120
- Studio address: Kwaggafontein A, Magic Main Street 567, Mpumalanga
- Email: hello@tailorboyssa.co.za
- Orders and messages open in WhatsApp on 072 074 6800 for review before they are sent

Pieces without a listed price show “Price to be confirmed”.

## How an order works

This is a front-end prototype. There is no payment gateway and no server.

1. Add pieces to the bag.
2. Checkout asks for name, phone, email, delivery area, and street address.
3. Placing the order saves it in this browser under `tb-orders` (the latest 20 orders) and opens a WhatsApp message with the order.
4. Track my Order looks up that saved order number on the same device.

## Project layout

```
index.html          The whole site
favicon.svg         TB monogram used as the tab icon
assets/product/     Logo, campaign, and product photos
```

Styling is Tailwind from the CDN, plus the CSS in `index.html`. Behaviour is vanilla JavaScript in the same file.

## Notes

- Sized pieces are XS–XXL. XS and XXL are shown as unavailable.
- Refresh the page to see the latest `index.html`. The bag itself is kept in memory until the tab is closed. Orders stay in local storage.
