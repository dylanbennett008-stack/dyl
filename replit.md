# BetterMaids Website

## Overview
Static website for BetterMaids - a professional cleaning services company in Tulsa, Oklahoma. Originally converted from a Miami-based Prime Cleaners website while maintaining the design, structure, and functionality.

## Project Structure
```
www.theprimecleaner.com/
├── index.html           # Homepage
├── about-us.html        # About page
├── book-now.html        # Booking page (rebuilt with full form)
├── contact-us.html      # Contact page
├── career.html          # Careers page
├── sign-in.html         # User sign-in
├── assets/              # Local assets
│   ├── bettermaids-logo.svg              # Header logo (blue text)
│   ├── bettermaids-logo-inverse.svg      # Footer logo (white text)
│   ├── the-prime-cleaners-tulsa.svg      # Legacy Tulsa logo
│   └── quality-guaranteed-badge-tulsa.svg # Tulsa trust badge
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

### Company Rebranding to BetterMaids
- Updated company name from "Prime Cleaners" to "BetterMaids" across all pages
- Created new BetterMaids logos with rubber duck mascot:
  - Header logo: `assets/bettermaids-logo.svg` (blue text)
  - Footer logo: `assets/bettermaids-logo-inverse.svg` (white text)
- Updated all logo references in headers and footers

### Footer Updates
- Removed rubber ducky (gerald) icon from footer on all pages
- Updated footer logo to use new BetterMaids branding
- Updated copyright text to "BetterMaids"

### Book Now Page Rebuild
- Completely rebuilt book-now.html with native form functionality
- Form includes:
  - Zip Code and Email Address inputs
  - Type of Cleaning dropdown
  - Frequency options (One-Time, Weekly, Every 2 Weeks, Monthly)
  - Property details (Bedrooms, Bathrooms, Square Feet)
  - Add-Ons checkboxes (17 options including Inside Fridge, Inside Oven, etc.)
  - Property Condition dropdown
  - Pets dropdown
- Interactive Booking Summary with real-time price calculation
- Popular Questions FAQ section
- Matches original design exactly

### Location Updates (Previous)
- All Miami references updated to Tulsa
- All Florida references updated to Oklahoma
- Phone number: (918) 555-2776
- Google Maps links updated to Tulsa coordinates

### Social Media Video Sections
- Removed social media reels/video sections from all service pages

### Testimonials
- Updated reviewer names with Tulsa-based names:
  - Sarah Mitchell, James Thompson, Michelle R.

## Technical Details
- Original site exported from Webflow
- CSS served from Webflow CDN
- Local assets stored in `/assets/` directory
- Python HTTP server for development (port 5000)

## Running Locally
```bash
cd www.theprimecleaner.com && python -m http.server 5000
```

## User Preferences
- Keep exact same design/structure as original
- Remove social media video sections
- Remove rubber ducky from footer
- Use BetterMaids branding with rubber duck mascot logo
- Maintain Tulsa location references
