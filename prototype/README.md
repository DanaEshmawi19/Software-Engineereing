# Nabbihni | Product Expiry Tracker

A front-end student prototype for the Nabbihni product expiry tracking concept.

## Run locally

[Download the runnable prototype ZIP](Nabbihni_Prototype.zip). Extract it and open the `Nabbihni_Prototype` folder.

Open `index.html` in a modern browser. No installation or build step is required.

## Prototype features

- Dashboard with product totals, expiry summary, and upcoming items.
- Inventory list with search, category filtering, sorting, and remove action.
- Add product form with name, category, expiry date, and optional notes.
- Reminder view for products expiring within 30 days.
- Seven project categories: Food, Medicine, Supplements, Makeup, Skincare, Hair Products, and Household Items.
- Browser localStorage persistence for demo products added or removed.
- Responsive desktop and mobile layouts.

## Important scope notes

This is a clickable front-end demonstration, not a production mobile application. It does not send operating-system push notifications, perform live barcode/QR product lookups, synchronize across family accounts, or authenticate users. The sample products are demonstration data. Expiry dates and product details must be entered and confirmed by the user. The reminder screen is a visual list only; it does not schedule operating-system notifications.

## Suggested GitHub Pages setup

1. Create a public repository named `nabbihni-prototype` on GitHub.
2. Upload `index.html`, `style.css`, `app.js`, and this README to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
5. GitHub Pages will provide a public website URL after deployment.

## Suggested screenshots for the SRS
Capture the dashboard, inventory, add-product form, and reminders screens in a browser. Do not describe the screenshots as proof of push notifications or live barcode lookup.

## Barcode scanning and notifications
- **Barcode scanning:** In supported browsers, choose **Add a product → Scan barcode → Start camera**. Camera access requires HTTPS (or localhost) and user permission. The browser's BarcodeDetector API reads common barcode formats when supported. A barcode is captured as a code; the prototype does not connect to a product catalogue, so the product name and expiry date still need to be entered/confirmed.
- **Browser notifications:** Open **Reminders**, choose **Enable notifications**, allow permission, then choose **Send a test notification** to see a real browser notification. The screen also shows an in-app example of the alert design.
- **Important limitation:** This static front-end can show a test browser notification while the app is open. Reliable scheduled push notifications when the app is closed require a service worker, push subscription, server/API, and push provider. Those backend services are not included in this student prototype.
