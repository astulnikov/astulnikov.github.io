# astulnikov.github.io

Static pages served by GitHub Pages from the `main` branch. There is no build step: what is
in the repository is what is served.

| Path | Page |
| --- | --- |
| `/bpmmeter/` | Landing page for BPM Meter, with links to the App Store and Google Play |
| `/` | Forwards to `/bpmmeter/` while that is the only page |

To look at a page before pushing, serve the repository and open the address it prints:

    python3 -m http.server 4173 --bind 127.0.0.1

`bpmmeter/` is one HTML file with its styles inline, the app icon, and the two typefaces the
app itself uses (see `bpmmeter/fonts/LICENSE.md`). It loads nothing from other sites.
