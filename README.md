# Sunny Steps Playschool Website

A colourful, illustrated one-page website for a playschool or preschool.
Plain HTML, CSS and JavaScript. No build step and no frameworks.

## Features
- Hero with a hot air balloon and animal friends that say hello when tapped
- Class finder: a slider picks the class for the child's age
- "A day at school": swipeable scenes where the sky changes from dawn to sunset
- Doodle wall: children draw on a canvas and save the picture to their own device
- Admissions steps, parent FAQ and enquiry form
- Mobile menu and a bottom call/WhatsApp bar on phones
- Fonts bundled locally, so there are no external requests
- Respects reduced-motion settings; keyboard and screen-reader friendly

## Run it
Open `index.html` in a browser, or use the VS Code Live Server extension.

## Customise
Edit `config.js` to set the school name, tagline, phone, WhatsApp, email,
address, map link, timings, photos, team and parent quotes.
Anything left empty is hidden or shows the sample text.

## Enquiry form
- `formEndpoint` set: sends to that form service (JSON)
- else `whatsapp` set: opens WhatsApp with the message
- else `email` set: opens the visitor's email app
- all empty: preview mode, nothing is sent

## Before going live
- Replace all sample text (classes, routine, FAQ) with the school's real details
- Update `<title>`, the description lines and `og.jpg` in `index.html`
- Edit `privacy.html` to match how enquiries are handled
- Get written parent permission before using children's photos

## Files
index.html, config.js, privacy.html, favicon.svg, apple-touch-icon.png, og.jpg, fonts/

## Credits
Fonts: Bagel Fat One and Figtree (SIL Open Font License) via Fontsource.
Illustrations are original SVG drawings made for this project.
