Adaptive Bird-Toe Fin Ray Gripper website (Team 20)
Live site: https://sofiaodeh.github.io/birdtoe/

index.html   the whole site (styles and scripts are inside it)
assets/      images referenced by index.html (og-image.png is the link-preview image)

HOSTING
Upload this folder as-is (GitHub Pages: Settings > Pages > main / root).

BOOTH MODE (Capstone Day table)
Open https://sofiaodeh.github.io/birdtoe/#booth on the booth laptop or tablet.
A QR code appears in the hero, the finger demo loops by itself after 20 seconds
without input, and the page scrolls back to the demo after a minute idle.

UPDATING
Search index.html for "UPDATE" comments.
- Prototype results: edit DATA.results near the bottom of index.html.
  Set result to a string (e.g. "12.4 : 1") and status to "met" or "missed".
- Prototype video: put a short MP4 (under ~10 MB) in assets/ as
  prototype-demo.mp4 and uncomment the video block below the hero.
- Photos: a commented-out gallery under "Materials and fabrication" shows the format.
- Status board and "Last updated" date: in the Current status section.

OFFLINE BACKUP
Keep bird-toe-site-preview.html on the booth laptop. It works without internet
(images built in; fonts fall back to system serif and sans).
