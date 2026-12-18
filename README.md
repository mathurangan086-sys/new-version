# EUT Modern Furniture Website

A seven-page static website for EUT Modern Furniture, built with HTML5, CSS3 and Vanilla JavaScript.

## Pages
- `index.html` — Home
- `about.html` — About EUT
- `products.html` — Product categories and filters
- `custom-furniture.html` — Custom furniture process and enquiry form
- `services.html` — Manufacturing and furniture services
- `projects.html` — Filterable project inspiration gallery
- `contact.html` — Contact details placeholder and enquiry form

## Run locally
From this directory, run:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Required launch configuration
1. Open `assets/js/booking.js`.
2. Replace `REPLACE_WITH_EUT_NUMBER` with EUT's WhatsApp number in international format, digits only (no `+`, spaces or punctuation).
3. Replace `REPLACE_WITH_EUT_EMAIL` with EUT's verified business email address.
4. Replace `REPLACE_WITH_EUT_DOMAIN` in `robots.txt`, `sitemap.xml`, and each page's canonical URL with the verified production domain.
5. Add the verified showroom address, phone number, business hours and Google Maps embed after EUT confirms them.
6. Replace illustrative stock imagery with EUT-owned or properly licensed photographs of actual products, showroom, staff, facilities and completed projects. Do not describe stock imagery as EUT's own work.
7. Add the final image-source and attribution details to `IMAGE-SOURCES.md`.

## Enquiry form behaviour
The form validates required fields, creates an enquiry ID, creates a device submission timestamp, and prepares a WhatsApp or email message. Customers must press Send in WhatsApp or their email application. This frontend-only project does not store enquiries, upload attachments, send emails directly, or confirm appointments.

## Important limitations
- No backend, database, admin dashboard, file upload or server-side email service is included.
- The current form does not transmit customer data until the customer opens WhatsApp/email and sends the prefilled message.
- The map section is a placeholder pending a verified showroom or business map location.
- Product and project photos currently use illustrative Unsplash image URLs; they are not verified EUT products or completed projects.
- Canonical URLs are intentionally placeholders until the real domain is known.

## Design system
- Prussian Blue `#17324D`
- Warm Ivory `#F7F5F0`
- Charcoal `#17191B`
- Walnut `#765238`
- Bronze `#B18A52`
- Light Wood Beige `#E9DFD0`

## Accessibility and performance notes
The site uses semantic page landmarks, responsive layouts, labelled form fields, keyboard-operable buttons, reduced-motion CSS and lazy-loaded below-the-fold images. Run a final Lighthouse, accessibility and cross-browser audit after real content and domain configuration are added.
