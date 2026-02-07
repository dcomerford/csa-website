# CSA Website Rebuild

Modern rebuild of www.csa-trw.com.au for Complete Steering Australia.

## Tech Stack

- **Framework**: Astro 5.x
- **Styling**: Tailwind CSS 4.x
- **Forms**: Netlify Forms (data-netlify="true")
- **Maps**: OpenStreetMap (no API key required)
- **Deployment**: Configured for Netlify (netlify.toml included)

## Brand Colors

```css
--color-csa-blue: #1e3a5f
--color-csa-red: #c41e3a
```

## Project Structure

```
src/
├── components/
│   ├── ContactForm.astro      # Netlify Forms integration (contact + parts variants)
│   ├── FeatureCard.astro      # Feature highlights with icons
│   ├── Footer.astro           # Site footer with partner logos
│   ├── Header.astro           # Sticky header with mobile menu + CSA logo
│   ├── Hero.astro             # Hero with truck background + parts search
│   ├── PageHeader.astro       # Page headers with breadcrumbs
│   ├── ProductCard.astro      # Product cards with icons
│   └── ProductImageCard.astro # Product cards with images
├── data/
│   └── parts.json             # 24 sample parts for search functionality
├── layouts/
│   └── Layout.astro           # Base layout
├── pages/
│   ├── index.astro            # Homepage with hero search
│   ├── about.astro            # Company history + divisions
│   ├── contact.astro          # Contact form + OpenStreetMap embeds
│   ├── parts-search.astro     # Parts search with client-side filtering
│   ├── training.astro         # Training courses
│   ├── service-centre.astro   # Service offerings
│   └── products/
│       ├── index.astro
│       ├── steering-gears.astro
│       ├── steering-pumps.astro
│       ├── steering-linkage.astro
│       ├── steering-components.astro
│       └── steering-wheels.astro
└── styles/
    └── global.css             # Tailwind + brand colors

public/images/
├── hero/
│   ├── csa-hero.jpg           # Truck background (266KB)
│   └── mitre-box.png
├── logos/
│   ├── csa-logo.png           # Main logo
│   ├── zf-trw.png             # Partner
│   ├── capricorn.jpg          # Partner
│   ├── thk.png                # Partner
│   └── steering-creations.jpg # Partner
├── products/
│   ├── steering-gears.jpg
│   ├── steering-pumps.jpg
│   ├── steering-linkage.jpg
│   ├── steering-components.jpg
│   └── steering-wheels.jpg
└── catalogue.png
```

## Commands

```bash
npm run dev      # Start dev server (localhost:4321)
npm run build    # Build for production
npm run preview  # Preview production build
```

## Features Implemented

- [x] Responsive header with mobile menu
- [x] Hero section with truck background image
- [x] Parts search on homepage (redirects to /parts-search with query)
- [x] Client-side parts search with 24 sample parts
- [x] Product pages with real images
- [x] Contact form with Netlify Forms
- [x] Parts enquiry form with Netlify Forms
- [x] OpenStreetMap embeds for VIC and QLD offices
- [x] Partner logos (ZF TRW, Capricorn, THK, Steering Creations)
- [x] All images downloaded from original site

## TODO / Future Enhancements

- [ ] Update parts search to show results inline on homepage (like original - see screenshot)
- [ ] Add more parts to parts.json (currently 24 sample parts)
- [ ] Connect to real parts database/API
- [ ] Add "Latest Offers" page/section
- [ ] Add downloadable catalogue/brochure links
- [ ] SEO meta tags and Open Graph images
- [ ] Google Analytics integration
- [ ] Consider headless CMS for content management

## Netlify Deployment

1. Push to GitHub
2. Connect repo to Netlify
3. Build settings are in `netlify.toml`
4. Forms will auto-detect (contact, parts-enquiry)

## Office Locations

**Victoria**: 101A Fitzgerald Road, Laverton North, VIC 3026
**Queensland**: 32 Christensen Road, Stapylton, QLD 4207
**Phone**: 1300 270 370
**Email**: sales@csa-trw.com.au / brisbane@csa-trw.com.au

## Original Site Reference

- Production: https://www.csa-trw.com.au
- Note: Original uses WordPress with Gravity Forms
