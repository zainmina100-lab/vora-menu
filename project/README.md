# Vora Restaurant Menu & Ordering

A bilingual (Arabic/English), responsive restaurant menu and order-building website. The project uses plain HTML, CSS, and JavaScript; no build step or framework is required.

## Run the project

1. Keep `index.html`, `styles.css`, and `script.js` in the same folder.
2. Open `index.html` in a modern browser. For the most reliable clipboard behavior and browser testing, serve this folder from a local web server (for example, VS Code Live Server).
3. Choose a menu item, configure its size/add-ons if available, and add it to the cart.
4. Choose delivery or pickup, fill in the customer details, select a payment method, and press **Send order on WhatsApp**. WhatsApp opens with the order text prepared; the customer must press Send there.

## Project files

- `index.html` — semantic page shell, metadata, and external CSS/JS links.
- `styles.css` — theme, layout, responsive rules, dialogs, and interaction states.
- `script.js` — restaurant/menu data, bilingual text, rendering, cart, validation, persistence, and WhatsApp order generation.
- `docs/requirements-and-uml.md` — requirements specification and UML diagrams.

## Existing restaurant configuration

The supplied restaurant details and menu values have been retained in `script.js`: Vora / ڤورا, opening hours, WhatsApp number, InstaPay handle, delivery fee, free-delivery threshold, minimum order, menu names, descriptions, and prices. Confirm that the WhatsApp and InstaPay accounts are controlled by the restaurant before publishing the site publicly.

## Main features

- Arabic RTL and English LTR interface switch.
- Menu categories, item search, popular/sold-out states, sizes, extras, and item notes.
- Cart quantity controls, delivery/pickup selection, order notes, cash/InstaPay display, delivery fee and total calculation.
- Customer name, Egyptian mobile number, delivery address, and delivery minimum validation.
- WhatsApp order message generation.
- Cart, language, and customer form persistence in browser local storage.
- Responsive layout, visible keyboard focus, reduced-motion support, keyboard-operable item cards, modal Escape handling, and modal tab focus containment.

## Important limitation

This is a front-end demonstration. It does not send orders to a server, process payments, verify InstaPay transfers, calculate live delivery coverage, or provide an admin dashboard. Orders are only handed off to WhatsApp for the restaurant to confirm. A real production ordering service would need a secure backend and server-side validation.

## Verification

The delivered project was checked for JavaScript syntax, HTML/CSS parsing, and basic desktop/mobile browser interactions. See `docs/requirements-and-uml.md` for the test checklist and project requirements.
