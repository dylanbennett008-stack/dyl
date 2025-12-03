# Prime Cleaners Tulsa Website

## Overview
Static website for Prime Cleaners Tulsa - a professional cleaning services company. Originally converted from a Miami-based Prime Cleaners website while maintaining the exact same design, structure, and functionality.

## Project Structure
```
www.theprimecleaner.com/
├── index.html           # Homepage
├── about-us.html        # About page
├── book-now.html        # Booking page
├── contact-us.html      # Contact page
├── career.html          # Careers page
├── sign-in.html         # User sign-in
├── assets/              # Local assets
│   ├── the-prime-cleaners-tulsa.svg        # Updated Tulsa logo
│   └── quality-guaranteed-badge-tulsa.svg  # Tulsa trust badge
├── Service Pages:
│   ├── deep-cleaning.html
│   ├── standard-cleaning.html
│   ├── carpet-cleaning.html
│   ├── window-cleaning.html
│   ├── tile-grout-cleaning.html
│   ├── event-cleaning.html
│   ├── move-in-out-cleaning.html
│   ├── post-construction-cleaning.html
│   └── post-fumigation-cleaning.html
├── Legal Pages:
│   ├── terms-conditions.html
│   └── privacy-policy.html
└── coming-soon.html
```

## Recent Changes (December 2025)

### Location Updates
- All Miami references updated to Tulsa
- All Florida references updated to Oklahoma
- Phone number changed from (305) area code to (918) 555-2776
- Google Maps links updated to Tulsa coordinates

### Logo Updates
- Created new Tulsa-branded logo: `assets/the-prime-cleaners-tulsa.svg`
- Maintains rubber duck mascot with "TULSA" badge
- Created Tulsa trust badge: `assets/quality-guaranteed-badge-tulsa.svg`
- Displays "Trusted by Tulsa Locals"

### Social Media Video Sections
- Removed social media reels/video sections from all service pages
- Affected pages: career.html, carpet-cleaning.html, deep-cleaning.html, event-cleaning.html, move-in-out-cleaning.html, post-construction-cleaning.html, post-fumigation-cleaning.html, standard-cleaning.html, tile-grout-cleaning.html

### Testimonials
- Updated reviewer names with Tulsa-based names:
  - Diane Fargale → Sarah Mitchell
  - Ryan Wilner → James Thompson
  - Irene B → Michelle R.

## Technical Details
- Original site exported from Webflow
- CSS served from Webflow CDN
- Some images still reference Webflow CDN
- Local assets stored in `/assets/` directory
- Python HTTP server for development (port 5000)

## Running Locally
```bash
cd www.theprimecleaner.com && python -m http.server 5000
```

## User Preferences
- Keep exact same design/structure as original
- Remove social media video sections
- Use realistic Tulsa-based testimonial names
- Maintain rubber duck mascot branding style
