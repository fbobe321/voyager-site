# Voyager website (`web/`) — local candidate

A lightweight, static website for the **Voyager**.
Plain semantic HTML + one CSS file. **No JavaScript, no build step, no database, no
accounts, no trackers, no external fonts or CDNs.**

> **Status: LOCAL PREVIEW ONLY — NOT PUBLISHED.**
> This directory is a deployment *candidate* prepared for maintainer review. Nothing here
> has been deployed, and no domain has been registered or pointed at a server by this work.
> Publication requires explicit maintainer approval (PRD §12).

## Pages

| File | Page |
|---|---|
| `index.html` | Home — headline, mission, approach, current focus, links, contact placeholder |
| `research.html` | Research — workstreams, ongoing vs demonstrated |
| `methods.html` | Methods — simulation, SNNs, observation models, inference, plasticity, validation, falsification |
| `results.html` | Results — evidence-classified findings mirroring the scoreboard (incl. the BV01 negative) |
| `benchmarks.html` | Benchmarks — the Voyager Reconstruction Challenge and its categories |
| `publications.html` | Publications & Reports — technical report + experiment records (not peer-reviewed) |
| `about.html` | About & Contact — independent initiative; contact/author placeholders |
| `assets/style.css` | The single stylesheet |

Content mirrors the repository's source of truth: `docs/SCOREBOARD.md`,
`docs/Voyager_RC_SPEC.md`, `docs/PRD_v2.1_PLASTICITY.md`, and the records under
`docs/research/`. If those change, update the site to match.

## Local preview

The site is fully static, so any static file server works. From **this `web/`
directory**:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/> in a browser. (Press `Ctrl+C` to stop.)

Alternatively, open `index.html` directly in a browser — all links are relative, so it
works from the filesystem too. A quick render check:

```bash
python3 -m http.server 8000 &
curl -sS -o /dev/null -w '%{http_code}\n' http://localhost:8000/index.html   # expect 200
```

## Accessibility & performance notes

- Semantic landmarks (`header`/`nav`/`main`/`footer`), a skip link, `aria-current` on the
  active nav item, and visible focus outlines.
- Responsive single-column layout; readable measure; respects `prefers-reduced-motion`.
- No render-blocking scripts; one small CSS file; system/served-local fonts only.

## Deployment — WHEN APPROVED (do not run without maintainer sign-off)

The canonical URL, once the maintainers approve publication, is **https://openbrainri.org**
(domain purchased; **not yet pointed at any host by this work**).

Recommended host: **GitHub Pages** (static, free, HTTPS, no server to maintain). Other
static hosts (Netlify, Cloudflare Pages, any object store + CDN) work identically since the
site is plain files.

### Option A — GitHub Pages from `/web` (recommended)

1. Maintainers approve publication (PRD §12).
2. Add a `CNAME` file in this directory so Pages serves the custom domain:
   ```bash
   echo 'openbrainri.org' > web/CNAME
   ```
   (Intentionally **not** created yet — adding it signals intent to publish.)
3. In the repository's **Settings → Pages**, set the source to the `master` branch, folder
   `/web` (or move `web/`'s contents to the repo root of a dedicated `gh-pages` branch).
4. Configure DNS for `openbrainri.org` at the registrar:
   - An apex `ALIAS`/`ANAME` (or the four GitHub Pages `A` records) pointing to GitHub
     Pages, and a `CNAME` for `www` → `<org-or-user>.github.io`.
5. Enable **Enforce HTTPS** in Settings → Pages once the certificate is issued.
6. Verify the live site renders and that all internal links resolve.

### Option B — any static host

Upload the contents of `web/` as the site root; point `openbrainri.org` at the host per its
instructions; enable HTTPS.

### Before going public — checklist

- [ ] Maintainer approval obtained (PRD §12).
- [ ] Replace the **contact placeholder** with a verified, monitored address
      (e.g. provision `research@openbrainri.org`, then fill it in `index.html` / `about.html`).
- [ ] Replace the **maintainer/author placeholder** with verified names (`about.html`,
      `publications.html`), consistent with `CITATION.cff`.
- [ ] Re-sync `results.html` against `docs/SCOREBOARD.md` so no result is stale.
- [ ] Confirm no claim overstates evidence; negatives (esp. BV01) remain visible.
- [ ] Confirm no secrets, internal hostnames, private IPs, usernames, or absolute local
      paths are present in the shipped files.
- [ ] Add `web/CNAME` containing `openbrainri.org`.

## Content/claims guardrails (keep these true on every edit)

- No promotional or overstated language ("reconstructed a brain", "solved learning",
  consciousness, mind uploading).
- Synthetic results are never presented as biological reconstruction.
- Every result carries an evidence classification; negatives stay visible.
- Contact and author details remain placeholders until maintainers supply verified values.
- No institutional affiliation, org status, advisory board, or credentials are asserted.
