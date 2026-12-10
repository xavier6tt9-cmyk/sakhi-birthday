SAKHI — A Little Birthday Journey
=================================

OPEN
1. Extract sakhi_birthday_site.zip.
2. Keep index.html and the assets folder together.
3. Open index.html in a modern browser. No build step is required.

MOBILE-FIRST EXPERIENCE
- Each chapter is a full-screen scene. Scroll to reveal the next scene.
- Smooth reveal animations are triggered as scenes enter the viewport.
- Scroll snapping is deliberately set to proximity, so it does not trap mobile scrolling.
- The supplied couple image is held back until the final gift reveal.
- The route is an illustration/simulation, not live GPS or road navigation.
- The supplied `assets/Barsaat.mp3` track plays as background music and autoplay is attempted as soon as the page opens. There is no add-song picker or music control. Mobile browsers may block audible autoplay; the page retries on the first tap/keypress/scroll gesture.

EDIT YOUR PERSONAL CONTENT
Open index.html in a text editor and find the section named:
PERSONALISE YOUR STORY HERE

1. CHAT_MESSAGES: edit the chat bubbles. Each item has:
   { speaker: 'me' or 'her', text: 'Your message here' }
   Add or remove items by duplicating/deleting an object. Keep commas between objects.
2. LETTERS: edit the four letter entries. Each item has label, heading and text.
3. Locations are preset and read-only: A = Panda (22.735722, 88.827518); B = Sakhi (23.003139, 90.009000). To change them, edit the values in the inputs with IDs locA and locB in the HTML.
4. Final photo: replace assets/Bairan.webp with your chosen image, keeping the same filename, or change the image src in index.html.
5. Music: replace `assets/Barsaat.mp3` to use a different local song. The page attempts autoplay on page load and retries after the first user gesture if the browser blocks sound autoplay. Browser autoplay restrictions cannot be overridden by website code.

At the final portrait reveal, the original बैरन title is covered by an animated parchment wipe, then सखी is revealed. The original image file is preserved unchanged.

DEPLOY
Upload index.html and the assets folder to any static hosting provider (for example GitHub Pages, Netlify, or Cloudflare Pages).
