# ANTEKSTROY — website prototype

Static Ukrainian-language B2B website prototype for GitHub Pages.

## Stack
- HTML5, CSS3, vanilla JavaScript
- No backend and no build step
- External interactive 3D experience loads only after user activation

## Local preview
Open `index.html` in a browser, or run:

```bash
python -m http.server 8000
```

Visit http://localhost:8000.

## GitHub Pages
After reviewing and merging the feature branch, open repository Settings → Pages, select **Deploy from a branch**, choose `main` and folder `/ (root)`.

## Important notes
- The RFQ form creates a prefilled `mailto:` message to `sales_dep2@antek-stroy.com.ua`; it does not store or transmit form data to a backend.
- The calculator is an illustrative over-drying mass-loss estimate, not a guaranteed saving or commercial offer.
- The 3D iframe loads the existing Perry interactive prototype only after clicking the launch control.
- Decorative particles are restricted to the hero, do not intercept pointer events, pause when the tab is hidden, and are disabled for reduced-motion preferences.
- Replace the temporary inline Antekstroy mark and partner wordmarks with approved original vector logos when available.
- Verify commercial claims, project descriptions, capacities, contacts and partner marks with the company before public launch.
