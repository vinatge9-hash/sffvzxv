# Niyantri — Minimalist Coffee Shop Website

This is a simple, modern, minimalist website scaffold for "Niyantri". It includes pages: Home, About, Menu, Gallery, and Contact. The site uses Tailwind CSS classes directly in the HTML and a Google Font comment placeholder for Inter.

Files:
- index.html — Home page with quick-order cards and a client-side cart + mock PayPal checkout.
- about.html — Brand story and details.
- menu.html — Complete sample menu with Add to Cart buttons.
- gallery.html — Placeholder gallery images.
- contact.html — Contact form and reservation form (both mock; saved to localStorage).

Notes & customization:
- Fonts: Each HTML file has a comment like <!-- {{font: Inter}} -->. Replace/add your preferred Google Fonts where desired.
- Tailwind: This project loads Tailwind via CDN (https://cdn.tailwindcss.com). For production, consider building Tailwind locally for performance and control.
- Images: All images use placeholders like src="https://images.unsplash.com/photo-1652458290272-b4b99de25e19?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3ODkyNDZ8MHwxfHNlYXJjaHwzfHxkZXNjcmlwdGlvbnxlbnwwfDB8fHwxNzU2MzY1MzQxfDA&ixlib=rb-4.1.0&q=80&w=1080". Replace these with real image paths or URLs.
- Cart & Checkout: The cart is stored in localStorage under the key `niyantri_cart_v1`. Checkout uses a client-side mock function `mockPayPalPayment()` that simulates a PayPal API call. Replace this with your real PayPal (or other gateway) integration when ready.
  - Example: swap mockPayPalPayment with server-side integration or the official PayPal JS SDK flow.
- Reservations & Contact: Submissions are saved to localStorage as mock records. Replace with real backend endpoints to persist and notify staff.

How to use locally:
1. Open any of the .html files in a browser (e.g., index.html). The site is static and client-side only.
2. To test ordering: add items to cart, open the cart, and click "Checkout (PayPal)" to see the mock flow.
3. To test reservations or contact messages: submit forms on the Contact page and inspect localStorage.

Security & production:
- This scaffold is intentionally client-side and mock-friendly for development. Do not use the mock payment flow in production.
- Integrate proper server-side payment handling, CSRF protection, and input validation for production use.

If you want, I can:
- Replace the mock PayPal flow with a sample integration using the PayPal JS SDK and server-side endpoints (I can provide the server stub code).
- Add a small build process with Tailwind compiled CSS for production.
- Replace placeholders with your real images, logo, hours, and contact info.

Tell me which changes you'd like next and I will update the files.
