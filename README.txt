CUSTOM NAME PREVIEW - VERSION 8

INSTALLATION
1. Extract this ZIP.
2. Upload every file in this folder to the ROOT of your GitHub repository.
3. Replace files with the same names, including CutePersonalUse.ttf.
4. Commit the changes and wait for GitHub Pages/Cloudflare Pages to redeploy.
5. Refresh the website with Ctrl+F5.

VERSION 8 CHANGES
- Replaced the old bundled font with the exact TTF file uploaded by the user: cute-Peronal Use.ttf (renamed to CutePersonalUse.ttf for the website).
- Height calculation uses the actual visible glyph outline bounds from this exact font, not the CSS line box.
- Waits for the custom font to finish loading before calculating dimensions, preventing measurements with a fallback font.
- Displays and sends estimated height to four decimal places.
- Retains all room scenes, suggested starting ruler positions, draggable lettering, ruler-follow checkbox, and colour choices: Black, Red, Blue, Natural Wood, and Golden.
- Retains width choices: 6, 10, 12, 16, 18, 24, and 30 inches.

LIGHTBURN VALIDATION
The exact uploaded font's visible outline width/height ratios were compared with six LightBurn SVG exports:
Nachiket: 24.0000 x 5.7373 in
Alexandra: 24.0000 x 4.6806 in
William: 24.0000 x 6.1448 in
gypqj: 23.9999 x 9.0603 in
ALL CAPS: 24.0000 x 4.0307 in
Mary Jane: 24.0000 x 5.4010 in

Independent font-outline measurements reproduce the LightBurn SVG ratios to within approximately 0.0015 mm in height at 24 inches wide for these six test strings.

IMPORTANT
This is a browser-based outline measurement using the exact font file. Different browser/font rasterizers and unsupported characters may still produce small differences. Preview dimensions are estimates and must be checked in LightBurn before cutting. The room images and wall rulers are illustrative, not calibrated installation drawings.

The "Use this name and size" button still sends a postMessage to a parent page and shows a local confirmation alert. It is not yet connected to Jotform or a live order database.
