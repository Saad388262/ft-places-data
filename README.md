# ft-places-data

Static, read-only place-name index served with GitHub Pages. It holds public
geographic reference data only: no application code, no user data.

## Layout

- `manifest.json`: points at the current data version (`v1-20261202/`).
- `ATTRIBUTION.txt`: source and licence notice.
- `v1-20261202/`: per-country index and shard JSON files (195 countries,
  4,971,717 places).

Files in a version directory are never changed in place. A new build gets a
new version directory and an updated `manifest.json`.

## Source, licence and changes

Place data © GeoNames (https://www.geonames.org/), licensed under
CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).

Built from the GeoNames `allCountries.txt` and `alternateNamesV2.txt` dumps
(https://download.geonames.org/export/dump/). The data has been modified:
filtered to populated places, alternate names selected, names folded for
search, and coordinates rounded to 4 decimal places. The derived index is
offered under the same CC BY 4.0 licence.

The data is provided "as is", without warranty of any kind; GeoNames does not
endorse this index.
