# myRights — case study (production source remains private)

**Live product:** [myrights.nyc](https://myrights.nyc)
**Private source:** `myrights.nyc` (Python 435k) — not public. This repo is the public legibility layer.

myRights is the private source repository for the provenance-preserving public-data product at `myrights.nyc`, plus the future civilian workflow around police encounters, evidence, records, deadlines, routing, and case tracking. The public identity graph is released through the website, read-only API, and versioned bulk downloads.

> Provenance-preserving — every fact with source, not just a name.

## How to verify

- **Live site:** https://myrights.nyc
- **Bulk:** versioned downloads (see site)
- **Detailed documentation:** remains in the private source repository

## Architecture (excerpt)

```
src/       — Python
data/      — public-data snapshots
config/    — worker
tests/     — pytest
```

Python, `pyproject.toml`, with `KNOWN_LIMITATIONS.md` and `DECISIONS.md` as the public honesty layer.

## Tests & Maintenance

```bash
# In private checkout
pytest -q
```

## Source boundaries

Private `myrights.nyc` remains private. This public repo is MIT and points at the public bulk + API — verify there.

## License

MIT

## Links

- Private: `myrights.nyc` (Python 435k, pushed 2026-08-15)
- Live: https://myrights.nyc
