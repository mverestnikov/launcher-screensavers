# launcher-screensavers

Seasonal screensaver collection for LG webOS launcher.

## Catalog

- `screensavers-catalog.json` — monthly catalog (12 months, 12 entries each; 144 entries total).
- Sources: Peapix / Bing and Unsplash. Each month includes one photo of Saint Petersburg and one of Moscow from Unsplash.
- Schema version: 1. Catalog version: `2026-12-08.3`.

Raw catalog URL:

```text
https://raw.githubusercontent.com/mverestnikov/launcher-screensavers/main/screensavers-catalog.json
```

## Format

`months` contains month keys `01`–`12`. Each month has a `title`, `theme` and `items` array. Each entry has an `id`, `title`, `sourcePage` and `previewUrl`.

Currently 0 entries lack direct preview URLs. The launcher should skip unresolved entries. Image availability on the TV has not been verified.

## Updates

Preserve unique IDs and the existing schema, update `catalogVersion` when editing the collection, and retain source links. Images remain hosted by their respective providers; this repository contains metadata only. Respect each provider's image rights and terms of use.
