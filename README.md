# browser.gainratio.com

The website for [`@gainratio/browser`](https://www.npmjs.com/package/@gainratio/browser), a library that lets a web app check its data files before using them. The library itself is in [gainratio/edgeproc-browser](https://github.com/gainratio/edgeproc-browser).

Say your web app downloads a price list. If a server sends an old copy or a damaged one, your app will probably use it anyway. With this library, you sign the file when you publish it, and the browser refuses it if it was changed or is older than the one it already has.

The site is plain HTML and CSS. It has no JavaScript, no trackers and nothing loaded from other sites.

## Check your changes

You need Node 22 or newer. There's nothing to install.

```sh
npm run gate
```

This builds `dist/` and checks the HTML, links, page descriptions, structured data, `llms.txt` and security headers. It ends with `EdgeProc Browser site contract passed`.

To look at the site, serve that folder:

```sh
python3 -m http.server -d dist 8000   # then open http://localhost:8000
```

## What's in here

| Path | What it is |
|---|---|
| `index.html` | Home page: what it's for, a five-step example, limits and questions |
| `docs/index.html` | Full documentation |
| `examples/index.html` | Code to copy |
| `security/index.html` | What is checked, what isn't protected, how to report a problem |
| `404.html` | Page for broken links |
| `llms.txt` | A short summary of the site for AI tools |
| `_headers` | Security and caching headers for Cloudflare Pages |
| `scripts/build.mjs` | Copies the listed public files into `dist/`. Add new public files to that list |
| `scripts/check.mjs` | The checks that `npm run gate` runs |
| `scripts/live-probe.mjs` | Checks the live site (`npm run probe:live`) |

When a new version of the library comes out, update the version number on every page that shows it.

## Publish the site

Merging doesn't publish the site. After a merge, run:

```sh
npm run gate
npx wrangler pages deploy dist --project-name browser-docs --branch main
```

## License

[MIT](./LICENSE)
