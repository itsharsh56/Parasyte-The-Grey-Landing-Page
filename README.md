# Parasyte: The Grey Landing Page

A single-page, static fan-style landing page inspired by Netflix's **Parasyte: The Grey**. The project combines HTML, CSS, and a small amount of JavaScript to create a cinematic hero section, a full-screen navigation overlay, and a responsive layout built around poster-style imagery.

## Project Overview

This project is a front-end landing page for the series **Parasyte: The Grey**. It is designed to feel like a promotional streaming-service splash page with a dark visual theme, large title artwork, supporting description text, and trailer thumbnails.

The page currently uses:

- **HTML** for page structure and content
- **CSS** for layout, styling, responsive behavior, and menu animation
- **JavaScript** for the hamburger menu toggle

There is no build step, framework, or external dependency. The site can be opened directly in a browser.

## Features

- Full-screen hero section with a dark cinematic background
- Large title artwork positioned as the main focal point
- Short descriptive paragraph introducing the series
- Two trailer/image cards displayed in the lower area of the layout
- Hamburger menu icon in the header
- Full-screen navigation overlay with a circular reveal animation
- Hover effect on navigation links
- Responsive layout adjustments for tablet and mobile screens

## File Structure

- `index.html` - Main page markup and inline menu-toggle script
- `styles.css` - All visual styling, layout rules, and responsive breakpoints
- `app.js` - Present in the project but currently empty
- `images/` - Static image assets used by the page

### Image Assets

- `images/bg.jpg` - Main background image used by the hero section
- `images/menuBg.jpg` - Background image for the navigation overlay
- `images/logo.png` - Header logo image
- `images/title.png` - Large title artwork shown in the content area
- `images/trailer1.jpg` - First trailer thumbnail
- `images/trailer2.jpg` - Second trailer thumbnail

## How It Works

### Header and Navigation

The header contains the logo and a hamburger button. Clicking the hamburger toggles the `active` class on both the icon and the navigation container. The CSS uses that class to animate the three lines of the hamburger into an “X” and to expand the menu overlay using `clip-path`.

### Main Content

The main content area is split visually into two sections:

- A text block with the title image and description
- A trailer image block with two preview cards

### Responsive Behavior

The layout adapts at multiple breakpoints:

- **Below 1100px**: the content centers, the text width increases, and the trailer images reflow
- **Below 800px**: the header logo shrinks, the menu centers, and the trailer cards stack vertically
- **Below 550px**: paragraph and image sizing are reduced for smaller screens

## Local Usage

Because this is a static site, you can run it in any of the following ways:

1. Open `index.html` directly in your browser.
2. Use a local development server such as Live Server in VS Code.
3. Serve the folder with any simple static file server.

## Customization Ideas

You can easily adapt this project by changing:

- The background artwork in `images/bg.jpg`
- The overlay menu artwork in `images/menuBg.jpg`
- The logo and title images
- The descriptive paragraph text
- The navigation links
- The trailer thumbnails

If you want to expand the project, a natural next step would be moving the inline JavaScript from `index.html` into `app.js` and wiring the page behavior from there.

## Browser Support

This project relies on standard HTML, CSS, and vanilla JavaScript features and should work in modern desktop and mobile browsers.

## Notes

- The menu currently uses placeholder navigation links with `#` targets.
- The image alt text is minimal and could be improved for accessibility.
- The `app.js` file exists but is not used yet.

