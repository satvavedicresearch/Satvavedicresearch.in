# Satvavedicresearch.in

Static website for Satva Vedic Research Vedic astrology consultations.

## Deploy

The site is deployed to GitHub Pages by `.github/workflows/pages.yml` whenever changes are pushed to `main`. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**. The first deployment publishes the site at the URL shown in the Pages settings.

## Booking

The booking form opens WhatsApp and prepares a message using the birth details entered by the visitor. The destination number is configured in the `WHATSAPP_NUMBER` constant in `index.html`; use the international country code followed by digits only.
