# myRights NYC

[myrights.nyc](https://myrights.nyc/) brings together information about police encounters in New York City and a search tool for public records.

## Explore the site

- [During an encounter](https://myrights.nyc/) covers common questions about interactions with police.
- [After an encounter](https://myrights.nyc/after/) explains possible next steps.
- [Public records](https://myrights.nyc/records/) lets readers look up records and inspect their sources.
- [Policies](https://myrights.nyc/policies/) describes the site’s policies.

## How records are linked

The Python data pipeline keeps the source and historical context of each record. Matching names alone can join records for two different people. When the available evidence leaves a match uncertain, the system preserves that uncertainty so readers can evaluate the underlying records.

The public data project also provides a read-only API and versioned bulk downloads. The [MIT license](LICENSE) covers this case study. The production code is private.
