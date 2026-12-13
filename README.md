# Luxury Landing Template

## What it does

A responsive, single-page booking/landing template with a dark + gold luxury aesthetic. It is designed for a small local business (the demo brand is a fictional barbershop) that just needs one striking page: a hero with a logo wordmark, a prominent "Book Now" call to action that links to an external booking provider, an embedded map, and social links.

It is pure static HTML + CSS in a single file. No build step, no dependencies, no JavaScript. The only external resources are Google Fonts (Bodoni Moda for the serif wordmark, Jost for the sans body) and a Google Maps embed iframe.

## What it includes

- A full-viewport hero with an inline gold serif wordmark (no image files needed)
- A decorative engraved border frame and a subtle SVG noise/grain overlay
- A gradient gold "Book Now" button that points to your booking provider
- A footer with an embedded map, a clickable address, and Instagram / Facebook / TikTok icons
- Smooth entrance animations and a mobile layout (single breakpoint at 600px)

## How to use

1. Open `index.html` in any browser to preview it locally.
2. Edit the placeholders listed in the Customize table below.
3. Deploy the folder to any static host (GitHub Pages, Netlify, Cloudflare Pages, an S3 bucket, or plain shared hosting). There is nothing to compile.

## Customize

All placeholders use clearly-fictional demo values. Replace each one with your own:

| What | Demo value | Where in `index.html` |
| --- | --- | --- |
| Brand name (wordmark) | `AURELIA` | `<span class="wordmark">` in the hero |
| Tagline | `Fine Barbering & Grooming` | `<span class="subtitle">` in the hero |
| Page title | `Aurelia — Fine Barbering & Grooming` | `<title>` in `<head>` |
| Meta description | generic blurb | `<meta name="description">` in `<head>` |
| Booking URL | `https://book.example.com/your-booking-id` | `.cta` link `href` (marked with a `TODO` comment) |
| Address text | `123 Example Ave · Anytown, TX 00000` | `.address` link text |
| Map location | `123+Example+Ave,+Anytown,+TX+00000` | `q=` query in the map `<iframe src>` and the `.address` `href` |
| Instagram | `https://instagram.com/yourbrand` | first `.socials` link |
| Facebook | `https://facebook.com/yourbrand` | second `.socials` link |
| TikTok | `https://www.tiktok.com/@yourbrand` | third `.socials` link |
| Footer brand + year | `© 2026 Aurelia · Anytown, TX` | `.footer__bottom` |
| Domain | `yourdomain.example` | `.footer__bottom` link |
| Colors | gold + cream palette | `--gold-light`, `--gold`, `--gold-deep`, `--cream` CSS variables in `<style>` |

The accent color is driven entirely by the `--gold*` CSS variables in the `:root` block, so changing the palette is a few edits in one place. The wordmark, button, frame, icons, and map tint all read from those variables.

A short comment block at the top of `<body>` repeats this customization list inline for convenience.

## Current limitations

- The Book Now button ships with a placeholder link.
- The fonts and the map load from Google, so they need a connection.
- Entrance animations play even when the visitor's device asks for reduced motion.

## What's next

- Turn off animations and smooth scrolling for visitors who ask for reduced motion.

## License

MIT. See [LICENSE](LICENSE).
