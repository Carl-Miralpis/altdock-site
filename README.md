<p align="center">
  <img src="logo.svg" alt="altdock logo" width="80">
</p>

<h1 align="center">altdock website</h1>

<p align="center">
  The landing page for <a href="https://github.com/Carl-Miralpis/altdock">altdock</a>, a local, security-first
  account manager for Roblox alt accounts on Windows.
</p>

<p align="center">
  <a href="https://altdock-site.vercel.app">Live site</a> ·
  <a href="https://github.com/Carl-Miralpis/altdock">App repository</a> ·
  <a href="https://github.com/Carl-Miralpis/altdock/releases/latest">Latest release</a>
</p>

## What this is

A single static page that explains what altdock does and links to the download. There is no framework,
no build step and no dependencies: just HTML, CSS and a few lines of JavaScript.

- Follows the visitor's light or dark system setting automatically.
- Uses the altdock brand: graphite surfaces, warm ivory text and one muted teal accent.
- Works without JavaScript. The script only upgrades the Download button.

## How the Download button works

The page asks GitHub for the latest release of the [altdock](https://github.com/Carl-Miralpis/altdock)
repository, finds the installer (`altdock-X.Y.Z-setup.exe`) and points every Download button at it.
The version number on the button is filled in from the release tag.

If GitHub cannot be reached, or has no release yet, the buttons open the
[latest release page](https://github.com/Carl-Miralpis/altdock/releases/latest) instead.

**Shipping a new version needs no change here.** Publish a new release in the altdock repository and the
site picks it up on its own.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | The whole page, including the small download script |
| `style.css` | Styles, with light and dark themes |
| `logo.svg` | The altdock logo |
| `favicon.svg` | Browser tab icon |

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deployment

The site is hosted on [Vercel](https://vercel.com) from the `main` branch. Every push to `main` redeploys
automatically.

To deploy your own copy: import this repository in Vercel, set the framework preset to **Other**, leave
the build command and output directory empty, and deploy. If you fork the project, search `index.html` for
`Carl-Miralpis/altdock` and change it to your repository.

## Disclaimer

altdock is an independent project. Roblox is a trademark of Roblox Corporation, which is not affiliated with
altdock.
