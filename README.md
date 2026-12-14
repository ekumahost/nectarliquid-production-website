# Nectarliquid website

This repository contains the production files for [nectarliquid.com](https://nectarliquid.com/).

## What's new in v2.0.0

The original single-page site has grown into a four-page website with a redesigned homepage, dedicated Agents and Brand Kit pages, and a custom 404 page.

- Refreshed the copy, illustrations and layouts across phones, tablets and desktops.
- Added an animated orb on Home and an animated robot on Agents, with still images for visitors who prefer reduced motion.
- Added a circular reveal between pages. The full loader runs on direct visits and refreshes.
- Added a cookie notice and a trading risk disclaimer in the footer.
- Updated the sitemap, search metadata and social sharing previews. The `_headers` file includes security and caching rules for the host.

## Deploy

1. Deploy the approved [release tag](https://github.com/ekumahost/nectarliquid-production-website/tree/v2.0.2) directly from GitHub. For a manual upload, extract the release archive and publish the contents of the folder that contains `index.html`.
2. Leave the build command empty. Set the publish directory to the repository root (`.`) and serve it at the domain root over HTTPS. Preserve the folder structure and keep `.git` and `README.md` outside the public files.
3. Serve `index.html` at `/`. Keep `/agents.html` and `/brand-kit.html` accessible. For unknown URLs, serve `404.html` with HTTP status `404`.
4. Apply the security and caching rules in `_headers`. If your host ignores this file, configure those rules on the server or CDN. Include the `?v=` version in cache keys and serve `.webm` files as `video/webm` from the same domain.

## Verify

Open the hosted URL in a browser. Check both hero animations, navigation between pages and the custom 404 page. The full loader should appear on direct entry and refresh. Browsers with reduced motion enabled should show still images.

Check `/sitemap.xml`, `/robots.txt` and the social sharing preview. If the production domain changes, update the URLs in those files and the HTML metadata before launch.

For rollback, redeploy the last known working release tag.

[normalize.css 3.0.3](https://github.com/necolas/normalize.css/tree/3.0.3) by Nicolas Gallagher and Jonathan Neal is distributed under the [MIT licence](https://github.com/necolas/normalize.css/blob/3.0.3/LICENSE.md).
