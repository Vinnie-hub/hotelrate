# HotelRate

Static landing page (HTML/CSS/JS, no build step) that introduces visitors to LipaHub.

- `js/data.js` holds the hotel listings and registration steps.
- Serve over HTTPS or `python3 -m http.server` to test the service worker and install button.
- `dashboard.html` (`/dashboard`) is the reviewer dashboard (`css/dashboard.css`, `js/dashboard.js`). It shares `js/data.js` with the landing page, so hotel ids match. Visitors pick their country on first open; the landing page's **Review this hotel** buttons open `dashboard.html#review/<hotel id>` and **Explore all hotels** opens `dashboard.html#hotels`.
- In the dashboard, exchange rates and per-country minimum withdrawals are fixed; Register / Login go to `lipahub.com/register.php` / `login.php` (the referral from `js/ref.js` is added to register links); withdrawals need a Lipahub sign-in (`isSignedIn()` in `js/dashboard.js` returns `false` until connected to a Lipahub session check).
