# RS DIWALI COLLECTION

A responsive front-end e-commerce demonstration built with plain HTML, CSS and JavaScript.

## Files
- `index.html` — page structure and UI
- `style.css` — responsive luxury red-and-gold theme
- `script.js` — sample catalogue and interactive demo logic

## Run locally
1. Download and unzip the project.
2. Open `index.html` in a modern browser.
3. For a local development server, open the folder in VS Code and use the Live Server extension.

No build step or package installation is required. Product photos and Google Fonts are loaded from external services, so an internet connection improves the appearance.

## Demo features
- Product search, category, price and sort filters
- Cart quantity controls, totals and demo coupons (`DIWALI10`, `FESTIVE20`)
- Wishlist and theme preference stored in `localStorage`
- Gift box builder
- WhatsApp enquiry with a pre-filled cart summary (opens WhatsApp; does not place an order)
- Demo checkout creates a browser-local demo order; no payment is taken
- Demo order tracking
- Admin panel (demo login: username `admin`, password `diwali2026`) to change sample prices and view locally created demo orders
- Informational fireworks safety note only; cracker products cannot be added to cart or ordered

## Important demo limitations
This is a client-side prototype. Cart, wishlist, theme, demo orders and admin price changes are stored only in the visitor's browser. There is no backend, inventory sync, customer account system, secure admin authentication, email/SMS service or real payment gateway. Do not use the demo credentials for a real store. For production, add a secure server/API, database, authentication, order management, privacy policy, terms, shipping/returns information and a compliant payment provider.

Fireworks are informational only. The website does not sell, reserve or arrange fireworks. Users must check current local laws and authority directions before any fireworks activity.

## Publish with GitHub Pages
1. Sign in at [GitHub](https://github.com/) and choose **New repository**.
2. Name it `rs-diwali-collection`. Choose Public (or configure access as appropriate), then create the repository.
3. On the repository page choose **Add file → Upload files**.
4. Upload `index.html`, `style.css`, `script.js` and `README.md` into the repository root (not inside an extra nested folder).
5. Enter a commit message such as `Add RS Diwali Collection website`, then select **Commit changes**.
6. Open **Settings → Pages**.
7. Under **Build and deployment**, choose **Deploy from a branch**.
8. Select branch `main` and folder `/ (root)`, then click **Save**.
9. Wait for GitHub Pages to publish. The public URL will appear in the Pages section, usually `https://YOUR-USERNAME.github.io/rs-diwali-collection/`.

Whenever you update the files, commit the changes to `main`; GitHub Pages will redeploy automatically.
