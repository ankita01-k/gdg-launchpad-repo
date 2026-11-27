# GDG RVCE Launchpad (UI Design Challenge: Interface Unlocked)

A community website concept for GDG RVCE with three pages: **Home**, **Events** and **Team**. Theme: every event is a launch, every member is crew.

**Live demo:** ADD-YOUR-LIVE-LINK-HERE

## Screenshots
Add 4 screenshots in `/screenshots`: Home (desktop), Events (desktop), Team (desktop), Home + Events (phone).

## What is in it
- **Home:** hero with a click-the-rocket cinematic launch (countdown, dimmed screen, liftoff to orbit), next launch with countdown, upcoming events, latest mission log, the four event types, community links. A "Skip the launch" button is always there.
- **Events:** search, filter by event type, a 3D constellation of launches, and an event detail page with date, time, venue, payload and a registration link (sample link).
- **Team:** a field of crew rockets in random positions. Click one to pull out its crew pass. Shuffle button and a list view for easy reading.
- **Both light and dark themes**, Calm mode (switches off 3D and effects), optional sound, mobile layout, keyboard focus states, skip link, reduced-motion support.

## Technologies
Plain HTML, CSS and JavaScript in a single file, three.js r128 (MIT, from cdnjs) for the 3D scene, Google Fonts: Unbounded and JetBrains Mono (SIL Open Font License). All icons, shapes and sounds are original or generated in code. No backend, no tracking, sample content only.

## Setup
No build step. Open `index.html` in a browser, or run `npx serve .` in this folder. To deploy, upload the folder to Vercel, Netlify or GitHub Pages.

## Logo
The supplied GDG logo is used as given (`assets/gdg-logo.jpg`, embedded in `index.html`), unaltered and with space around it. If the organizers send an updated official file, replace the image in the header.

## Notes
Community-run concept, not an official Google product. Sample names and data are made up.
