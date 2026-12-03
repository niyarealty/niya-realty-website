# Niya Realty — static website (free hosting)

Plain static HTML/CSS, no build step, no external requests: fonts and images
are all self-hosted under `assets/`. Black background, white text, emerald
accent (#10B981). No property addresses, no phone/email on the site.

## Pages
- `index.html` — Home. Hero image has NO text on it; "Niya Realty" is large
  type below the hero. Opening paragraph, credibility strip, About, What We Do,
  Our Commitment, Start the Conversation.
- `portfolio.html` — 7 images in a grid, no captions, no addresses.
- `contact.html` — inquiry form. GitHub Pages has no form backend, so the
  existing Google Form is embedded
  (`1FAIpQLSdiydJcgDQehPwI24HvuWn09wM5P0P156nUs1m2JoMGe4pfQA`, the same form
  already on the live Google Sites site). Submissions go to that form's
  responses — confirm the owner still receives them there.

## Images (all verified real Niya property photos from Drive, EXIF/GPS stripped)
- Hero: `assets/img/hero.jpg` — white modern apartment building (Pexels free
  license, photo by Lennard 18153132; the crop Kranti picked Dec 3).
- `project-1.jpg` — 1214 Ohio, winter front (Drive `09109194_0.jpg`).
- `project-2.jpg` — 1214 Ohio, summer front with blue car
  (Drive `20180615_125033.jpg`, rotation fixed).
- `project-3.jpg` — 1214 Ohio, front from across the street
  (Drive `1front4.jpg`).
- `project-4.jpg` — 1214 Ohio living room with fireplace (Drive `1liv1.jpg`).
- `project-5.jpg` — 1214 Ohio kitchen/living (Drive `1kit1.jpg`).
- `project-6.jpg` — 1214 Ohio living room, windows (Drive `09109194_2.jpg`).
- `project-7.jpg` — Kendall kitchen (Drive `kitchen1_lot5.png`).

Not sourced (live only inside Google Sites, no file in Drive, not extractable
from the live site's HTML): the grey modern 4-storey building, the red-door
building with arched stone surround, and the 1432 Western storefront from the
old carousels. If Kranti supplies those files, they can replace grid images.

## Deploy to GitHub Pages (free) — needs the owner
1. GitHub account: use an existing free account, or create one at github.com.
2. Sign in on this machine: `gh auth login` (device/browser flow), then verify
   with `gh auth status`.
3. Create a repo, e.g. `niya-realty-website` (public, free):
   `gh repo create niya-realty-website --public --source=. --remote=origin`
   run from this folder, or create it on github.com and add the remote.
4. Push: `git init && git add -A && git commit -m "Niya Realty site" && git push -u origin main`
5. Enable Pages: repo Settings → Pages → Build and deployment → Source:
   "Deploy from a branch", Branch `main`, folder `/ (root)`. Save.
6. Preview URL: `https://<github-username>.github.io/niya-realty-website/`
   (visible within a few minutes of the first push).

## Go live on niyarealty.com — ONLY after the owner approves the preview
1. Repo Settings → Pages → Custom domain: enter `niyarealty.com`, save.
   (Enforce HTTPS after the certificate is issued.)
2. At the domain registrar, point the domain at GitHub Pages (A records
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
   `185.199.111.153` and a `www` CNAME to `<github-username>.github.io`),
   replacing the current Google Sites mapping.
3. The Google Sites draft stays untouched as a fallback until the new site
   is verified live.

## Editing later
Changes go through Hana (per Kranti's decision): edit the HTML/CSS or swap
an image in `assets/img/`, commit, push — Pages rebuilds automatically.
