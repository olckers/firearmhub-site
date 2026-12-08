# FirearmHub — landing page and Android downloads

This is the public home of [FirearmHub](https://olckers.github.io/firearmhub-site/), a
private, offline-first firearm register and licensing helper for South African owners.

The repository does two jobs and nothing else:

- it serves the landing page (plain HTML and CSS, no build step);
- it hosts the Android APK releases that page links to.

The app itself lives in a private repository, together with the API and the design
documentation. Nothing from there is published here except the logo.

## What is in here

| Path | What it is |
| :-- | :-- |
| `index.html` | The whole page. Content, semantics, and the one release switch. |
| `style.css` | All styling. Colours, type and radii follow the app's design system. |
| `images/` | The Hub Ring logo, copied from the app's icon assets, plus its PNG and icon sizes. |
| `docs/RELEASING.md` | How to publish an APK release and turn the download button on. |

## Previewing it

There is no toolchain. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8777
```

then visit <http://127.0.0.1:8777/>. Nothing is fetched from anywhere else: the fonts
are the operating system's own, and there are no scripts except the six lines that
turn the download button on once a release exists.

## Hosting

GitHub Pages, deployed from the `main` branch root. A push to `main` is live within a
minute. The page carries `<meta name="robots" content="noindex">` while it is being
shown to testers; remove that line to let search engines index it.

## Downloads

`https://github.com/olckers/firearmhub-site/releases/latest/download/firearmhub.apk` is
the permanent download URL. GitHub serves the `firearmhub.apk` asset of the newest
release at that address, so the link never changes — only the release does. The button
on the page points there once `DOWNLOAD_RELEASED` in `index.html` is set to `true`.
See [docs/RELEASING.md](docs/RELEASING.md).

## Brand

The logo is the app's own icon (logo direction A, "the Hub Ring"), copied from the
private repo's `apps/mobile/assets/icon-only.svg`. The palette, type scale and tone come
from the app's brand and design system document: Bone `#F7F4EC`, Ink `#14181F`, Veld
`#3D5A1E`, Slate `#1E293B`, Brass `#8A4B0F`. The page keeps those colours and switches
to the matching dark-mode values when the phone or browser asks for dark.

## Disclaimer

The page states, and the app repeats, that FirearmHub gives *general information about
South African licensing, not legal advice*.
