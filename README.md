# egdentals.com

Website of Clínica EGdentals (Dra. Elisabet Gallifa, Puigcerdà).

Plain static site: `index.html`, `styles.css`, images in `assets/`. No build step.

## Edit and publish

1. Edit the files.
2. Commit and push to `main`.
3. GitHub Pages publishes the change within about a minute.

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Custom domain (pending)

When ready to switch from the old Nominalia site builder:

1. Repo Settings → Pages → Custom domain: `www.egdentals.com`.
2. At Nominalia DNS: A records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; CNAME `www` → `student-annaesteve.github.io.`. Remove the old A records and the `www` → `m.simply.site` CNAME. Do not touch MX (email) records.
3. Once DNS resolves, tick "Enforce HTTPS".
