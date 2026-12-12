# Luca Endorf — portfolio draft

Open `index.html` in any modern browser after extracting the entire ZIP. All media and CSS are local; no build system or dependency installation is required.

## Publishing on GitHub Pages
1. Create a public repository named `luca24-28.github.io` in your GitHub account (or use another repository for a project site).
2. Upload the contents of this folder, including `assets/`, to the repository root.
3. In Settings → Pages, choose Deploy from a branch and select the main branch and root folder.
4. Verify the deployed pages and media before adding the URL to your résumé.

## Before publishing
- Review project text, numerical metrics, and team/course attribution. Confirm that CERAS images and course videos/plots can be shared publicly.
- Rocket page now includes verified 500-trial batch-validation figures and summary statistics; review wording before publishing.
- Add a headshot and preferred public email only if desired. The public-facing draft intentionally does not expose the résumé phone number or email.
- The résumé page is a web summary, not the original downloadable résumé; use its print button or add a reviewed public PDF.
- No course source code or private Drive links are embedded.
- Videos are compressed and muted for web playback.

## Editing
Each project is a standalone HTML file; shared styles are in `style.css`. Add media to `assets/` and new links to the homepage project grid.

Version 6 adds the Northwestern Medical Makers wheelchair project. Review team/partner attribution and confirm the supplied prototype images can be publicly shared. The ESP32 migration is described as team progress; the included firmware description is based on the earlier Pico implementation.

## Style reliability
Every HTML page includes an embedded copy of the shared stylesheet, followed by the normal stylesheet link. If the browser cannot load the separate stylesheet, the embedded copy preserves the design. When editing the design, update style.css and synchronize the embedded copies before publishing. Always extract the full ZIP before opening index.html; images, videos and navigation still need the original folder structure.
