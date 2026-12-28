# REVOLTER – Official Website

Official website of the Romanian metal band REVOLTER.

**Live site: [revolterofficial.com](https://revolterofficial.com)**

## Features

- **Music and videos:** embedded Spotify album and YouTube videos
- **Shows page:** upcoming dates with ticket links; past shows are marked as expired
- **Band section:** photos of the band members
- **Contact:** separate options for show requests and for booking
- **Responsive layout** for desktop and mobile

## Built with

- HTML and CSS, with a small amount of vanilla JavaScript for the fade-in animations
- Hosted on Vercel

There is no framework and no build step. Images are served as WebP with JPEG fallbacks, and photos further down the page load lazily.

## Project structure

```text
index.html    Home page: music, videos, live, band, contact
shows.html    Show dates and tickets
terms.html    Legal notice and terms of use
styles.css    Styles for all pages
assets/       Logos and photos
```

## Run locally

```bash
git clone https://github.com/tibirevo/revolter_website.git
cd revolter_website
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Author

Built by [Tiberiu Gagea](https://github.com/tibirevo).

The band's name, logo, photos and music belong to REVOLTER and may not be reused without permission.
