# Design note: GDG RVCE Launchpad

**Idea.** A GDG event is a launch, so the site works like a launch pad. You light the rocket to enter, events are stars in a constellation, and members are rockets on a field. It is playful but still easy to scan.

**Style.** A blend of dark and neon (space sky, soft glow) with neo-brutalist touches (thick outlines, flat colour pills, hard shapes). It suits a developer community that likes building and showing things.

**Colour.** Blue, red, yellow and green are used as the four "engines" for the four event types, for the nav, and for accents, always the same way. Dark text sits on the four colours and light text on dark panels. Measured contrast ratios: dark text on yellow 11.8, on green 6.6, on blue 5.6, on red 5.1; body text on dark panel 16.3 and muted text 8.6; on light panel 17.7 and 7.4; white on the launch button red 6.5.

**Type.** Unbounded for headings, system sans for body text, JetBrains Mono for labels and numbers. Body text is 17px.

**Brand rules.** Four Google colours used consistently; the supplied official logo used unaltered with room around it; chapter name "GDG RVCE" (to confirm with organizers); friendly developer tone; footer says it is not an official Google product; GitHub, Instagram and LinkedIn icons used as social-link symbols only (to confirm with organizers); fonts and three.js credited in the footer.

**Usability and accessibility.** Light and dark themes, visible focus rings, skip link, labelled buttons, "Skip the launch" always visible, Calm mode and reduced-motion support, list view on the Team page, mobile layouts for all pages.

**Buildable.** Static HTML, CSS and JS with mock data. Colours, type and components are reusable tokens, so it ports to Next.js and Tailwind.
