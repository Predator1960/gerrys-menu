# Gerry's Fish Bar Menu - Handover

Written 4 Oct 2026 so that any developer or AI coding assistant (for example
GitHub Copilot) can pick this project up cold. The owner, Eamonn O'Shea, is
not a programmer: explain changes in plain English, make the change yourself,
test it, and ask before anything risky or public.

- Live: https://gerrys-menu.vercel.app
- Repo: https://github.com/Predator1960/gerrys-menu (branch `main`)
- Hosting: Vercel. **Every push to `main` deploys automatically.**

## What it is
A one-page menu for Gerry's Fish Bar (a Jersey fish and chip shop). Customers
tick what they want and see a running total, and can split the bill. It is
styled in Gerry's colours (logo red, logo green, chip gold, cream paper). It
is a small companion to the Split the Bill app, which also contains Gerry's
menu as a built-in menu.

## Tech
No build step and no packages. The whole app is one file, **`index.html`**
(HTML, CSS and JavaScript together). To test it, open the file in a browser or
run a simple local web server in the folder. To publish, commit and push.
Fonts come from Google Fonts. The QR code uses a small library loaded by the
page.

## Where things are inside `index.html`
- `<style>` block at the top - colours are variables in `:root`.
- `MENU` array (search for it) - the menu. Each category is
  `{ title, icon, note?, items: [[name, price], ...] }`. A row like
  `['#Heading']` starts a sub-section. **To change a price or add a dish, edit
  this array.**
- `PHONE` - Gerry's phone number. It came from a public business listing and
  has **not been confirmed with Gerry's**.
- `APP_URL` - the address the header QR code points to (the menu itself, so
  friends can scan it off someone's screen). Tapping the QR enlarges it.
- `poster/` - printable posters and counter cards (HTML + PDFs). This folder
  is in `.gitignore`, so it is **not on GitHub**; it exists only on the
  owner's PC.

## Conventions
- Prices exactly as Gerry's charges. Never guess a price; ask the owner.
- Keep the Gerry's red/green/gold look.
- Test at phone width (about 375px).

## Safety
Ask the owner before changing prices, the phone number, the domain or the
Vercel project, or anything that would put Gerry's name on something new.
