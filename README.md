# WonSeok RYOU

My portfolio at [onestone.is-a.dev](https://onestone.is-a.dev/) covers AI applications, developer tools, and open-source work.

## Preview locally

Run this from the repository root with Python 3:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

On Windows, use `py -3` in place of `python3`. Open [localhost:8000](http://localhost:8000/) and refresh after editing. The site uses plain HTML and CSS with no build step.

## Edit the site

- [Home](index.html) introduces me and links directly to repositories and contributions.
- [Work](projects.html) lists projects, awards, and open-source contributions. Project and award write-ups live in [projects/](projects/).
- [About](about.html) covers my experience and education.

When adding a project, link its write-up from Work and update Home if you want to feature it there. All pages share [styles.css](styles.css).

## Deployment

GitHub Pages publishes the root of the `main` branch on each push. [CNAME](CNAME) sets the custom domain to `onestone.is-a.dev`.

The site serves IBM Plex [Mono](assets/fonts/ibm-plex-mono/OFL.txt) and [Sans](assets/fonts/ibm-plex-sans/OFL.txt) locally under the SIL Open Font License 1.1.
