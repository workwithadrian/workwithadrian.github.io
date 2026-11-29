# Flip Fifteen (prototype)
Classic 15 puzzle; tiles flip to reveal a hidden public-domain photo when they reach home. Guess the person early for more points.
- Live: https://workwithadrian.github.io/flip-fifteen/
- Edit `puzzles.json` + `template.html`, then `python3 build.py` -> `index.html`. Answers are base64-encoded in the page (light anti-spoiler, not security).
- Photos: 720px square crops in `img/`, shipped as `.b64` text (deploy tool only pushes text) and decoded to a blob URL in the page.
- Tests: `cd test && node t.js` (local) or `node t.js https://workwithadrian.github.io/flip-fifteen/?v=123` (live).
## Photo credits (all public domain, via Wikimedia Commons)
- 11-28: Alexander Gardner, 1863. https://commons.wikimedia.org/wiki/File:Abraham_Lincoln_O-77_matte_collodion_print.jpg (PD-old / PD-US-expired)
- 11-29: Ferdinand Schmutzer, 1921. https://commons.wikimedia.org/wiki/File:Einstein_1921_by_F_Schmutzer_-_restoration.jpg (PD-Austria / PD-US-expired)
- 11-30: Underwood & Underwood, 1937. https://commons.wikimedia.org/wiki/File:Amelia_Earhart_standing_under_nose_of_her_Lockheed_Model_10-E_Electra,_small_(cropped).jpg (PD-US-no notice)
