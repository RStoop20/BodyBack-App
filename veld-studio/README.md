# Veld Studio — website prototype

A working prototype for **veldstudio.co.za** — the botanical design practice of
Ryan Findley, Cape Town.

- `index.html` — the whole site: six views, all styling, all behaviour, one
  self-contained file with no build step and no dependencies beyond Google Fonts.
- `BRAND.md` — positioning, brand hierarchy, site map, art direction and the
  list of things still needed from Ryan.

## Viewing it

Open `index.html` in a browser, or serve the folder:

```bash
npx serve veld-studio
```

## Notes

- Navigation is hash-based (`#work`, `#spaces`, `#events`, `#editorial`,
  `#ryan`, `#contact`), so it works from the file system and from any static
  host without server rewrites.
- Imagery is placeholder. Each plate is drawn by a seeded generative botanical
  engine — same seed, same composition; different seed, different composition.
  These come out when Ryan's photography goes in.
- Copy that would be a factual claim about Ryan — biography, rates, press,
  handles — is marked inline in a dotted accent style rather than invented.
- The enquiry form is not wired to an inbox.

This folder is independent of the BodyBack app in the rest of this repository.
