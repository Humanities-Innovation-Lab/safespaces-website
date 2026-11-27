# #safespaces? project site

Source for <https://safespaces.humanitiesinnovationlab.ca>, the site of the SSHRC Insight Development Grant *#safespaces? Speaker-Centred Rights, Discursive Power, and the Changing Stakes in Debates about Academic Freedom* (PI Daniel Paul O’Donnell, Humanities Innovation Lab, University of Lethbridge).

Plain Jekyll, built by GitHub Pages. No theme gem.

## Editing

- Pages: `about.md`, `people.md`, `outputs.md`, `contact.md`, `index.html`.
- News: add a file to `_posts/` named `YYYY-MM-DD-short-title.md` with a `title:` in the front matter.
- Colours and fonts: the tokens at the top of `assets/css/main.css`.
- Logo: `assets/img/logo.svg` is a placeholder. Replace it and update the `src` in `_includes/nav.html`.

## Local preview

```
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

## Domain

`CNAME` holds `safespaces.humanitiesinnovationlab.ca`. DNS for humanitiesinnovationlab.ca is at DreamHost: add a CNAME record `safespaces` → `humanities-innovation-lab.github.io.`
