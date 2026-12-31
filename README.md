# [justinko.dev](https://www.justinko.dev/)

Edit `public/index.html` for content and `public/style.css` for styles.
GitHub Pages publishes `public/` directly on pushes to `master`.

## Local preview

From the repository root, run

```sh
python3 -m http.server 4321 --bind 127.0.0.1 --directory public
```

Open [the local homepage](http://127.0.0.1:4321/). Cloudflare Web Analytics
loads only on `https://www.justinko.dev`.
