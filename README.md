LoCo Pro Wrestling main page
----------------------------

Corporate hub for LoCo Pro Wrestling at `https://mainpage.locopro.pw`
(`locopro.pw` and `www.locopro.pw` forward here through Porkbun). Static
HTML/CSS, no build step. Design: "Broadcast Network", chosen 2026-11-21 from six
options kept in the workspace at `LoCoProWebsites/mainpage-corporate-options/`.

Pages
-----

- `index.html` + `styles.css`: hub page. Next show (Consequences on Coffman
  Street), latest results, roster, every LoCo property and subdomain, event
  archive, timeline.
- `terms.html`, `privacy.html`, `welcome.html`, `hiddendance.html`: carried over
  from the archived repo unchanged.
- `tiktok-auth.html`: `noindex` HTTPS redirect target for the TikTok OAuth flow
  in LoCoProGenFactory/youtube. Keep it at this path.
- `analytics.js`: GA4 with a consent banner (cookie on `.locopro.pw`).

Images are real CMRice Photography event photos (credit required: "Photo by
CMRice Photography", https://www.instagram.com/cmricephoto/) and official logos.
No generated art.

Run locally
-----------

```sh
python3 -m http.server 8080
```

Deploy
------

GitHub Pages via `.github/workflows/deploy-pages.yml`, which runs
`scripts/build-pages.sh . _site`. Push to `main` to deploy.

The previous site lives in the archived private repo
`locoprowrestling/mainpage-archive-2026`.
