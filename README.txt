OUR LITTLE UNIVERSE — SAGNIK & OINDRILA
2026–2027 | A walk through our year

1. ADD YOUR AUDIO
Place these three actual MP3 files in assets/ (case and spaces matter):
    assets/BG Audio.mp3
    assets/Val Audio.mp3
    assets/Durga Audio.mp3
They are not included in this package. No YouTube player is required.
The garden begins when Open Your Gift is tapped. February and Durga Puja
switch to their respective soundtracks, with 1.2-second fades where the
browser supports software volume. The garden resumes from its saved
position after special galleries and continues through the finale.
Walk Again resets the garden track. The original start offsets are 10,
10 and 14 seconds; edit MUSIC_PLAYLIST in index.html to set start:0 for
already trimmed files. Short files automatically start at zero.
If playback is blocked, tap Play. On some phones (especially iPhones),
use physical volume buttons; browser-controlled volume/fades may not work.

2. REPLACE THE SAMPLE IMAGES
All 20 bundled JPGs are the original illustrative samples, not real photos.
Replace them with your own JPGs under the same exact filenames:
    images/valentine/vale1.jpg through vale5.jpg
    images/memories/oin1.jpg through oin10.jpg
    images/durga-puja/dur1.jpg through dur5.jpg
For more or fewer images, edit IMAGE_COLLECTIONS in index.html.
Use optimized JPGs (roughly 1200–1800 pixels wide) for mobile loading.

3. RUN LOCALLY
Extract this ZIP; open a terminal in the folder containing index.html.
    python -m http.server 8000
On Windows, use py -m http.server 8000 if needed.
Visit http://localhost:8000 in Chrome or Edge. Three.js and fonts still
use external CDNs; if Three.js cannot load, a simplified scene is shown.

4. PUBLISH ON GITHUB PAGES
Go to https://github.com/new and create a public repository (e.g.
our-little-universe) with a README to initialize its main branch.
Open the repository, select Add file > Upload files. Drag the extracted
index.html, assets/ and images/ into the upload area. Include .nojekyll
if available (optional for this project). Commit the files to main.
Verify index.html is at the repository root, not inside another folder.
In Settings > Pages, choose Deploy from a branch > main > / (root) > Save.
Once published, copy the website URL shown in Pages, typically:
    https://YOUR-USERNAME.github.io/our-little-universe/
Share that URL, not the repository URL. No installation or login is
needed for a public site. Keep each file below 25 MiB for browser uploads.
A public site is NOT private; upload only photos/audio you are permitted
to share publicly. Use an access-controlled host for private memories.
Official guide: https://docs.github.com/en/pages/quickstart

5. PERSONALISE AND TEST
Search PERSONALISE HERE in index.html for names and year constants.
The opening, letter, finale and memory text can also be edited there.
Check opening, walking, character actions, photo galleries, swipe,
full-screen photo, track changes, play/pause/mute, finale and Walk Again.
Test the published link on the recipient's phone before sending.

VALIDATION
JS syntax checked. Original image files and relative paths preserved.
In a 390x844 emulated mobile Chromium viewport, an inline test copy with
synthetic MP3s and embedded sample images successfully exercised the audio
switches, offsets, garden resume, pause/mute, gallery navigation, full
photo, finale and restart with no reported JS errors. Local HTTP browser
navigation was blocked in the test environment; live hosting, real audio,
3D CDN rendering and physical phone playback have not been verified.

CAMERA AND FINALE UPDATE
All interaction shots stay on the viewer's side. Wave, Crackers and idle
characters face the viewer; paired actions are visible in profile. The
camera adapts to the available screen space. Dance and Spin retain their
natural character rotations. The year sign is lowered and resized, the
countdown is centered, and the finale fireworks are lower and sized for
the screen. The final card waits longer so the celebration remains visible.
Camera geometry checked at six viewport sizes; JS syntax checked.
Actual Three.js rendering and physical phone testing remain necessary.
To update a published site, replace index.html only; keep your audio
and photograph files unchanged.
