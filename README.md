# caddiebot-packs

Course data packs for **CaddieBot**, a personal phone-only Android golf GPS app. The app downloads these files; nothing here is an app build.

## What is published
Each course is one zip, attached to a [GitHub release](../../releases) (not stored in the git tree):

- `<course>-v<N>.zip`: `manifest.json` (per-file sha256), `course.json` (green / bunker / fairway / water / tee outlines, hole lines), `greens.json` (front / middle / back), `card.json` (scorecard), `elev.json` (elevation grid), `hole_images.json` (image frames) and `holeN.webp` or `holeN.jpg` (per-hole aerial image; both supported).
- `index.json`: list of courses with id, name, version, size, sha256, first-tee coordinates and the pack download URL. The app fetches it from `releases/latest/download/index.json`.

New pack versions are published as new releases with an updated `index.json`.

## Courses (v2 prepared locally, NOT yet published; published release is v1)
v2 (2026-10-11) adds `bunkerHoles`/`bunkerTag` (hole-tagged bunkers) to `course.json`; publish as release `packs-v2` with both zips + `index.json` (urls point at packs-v2).

## Courses (v1)
Orchard Hills Golf Course (9 holes) and Paramus Golf Course (18 holes), Paramus, NJ. Paramus scorecard yardages are third-party and marked unverified.


## West/Paramus update (2026-11-07)
Published in [packs-v3](https://github.com/lionelnggrok-netizen/caddiebot-packs/releases/tag/packs-v3): Preakness Valley Golf Course (West) v1, 18 holes, official2026 card verified; Paramus v3 with four traced fairways on3/6/7/18 (par3s5/12/15/17 have no fairway). Orchard Hills v2 and Preakness East v2 remain at their existing packs-v2 URLs.

## NAIP 2023 photo update (2026-11-14)
Published in [packs-v4](https://github.com/lionelnggrok-netizen/caddiebot-packs/releases/tag/packs-v4): every course's per-hole aerial photos rebuilt from NAIP 2023 imagery (brightened, more contrast and colour, lightly sharpened) and shifted to line up with the existing outlines. Outlines, scorecards and elevation unchanged. Orchard Hills v3, Paramus v4, Preakness Valley East v3, Preakness Valley West v2; packs-v4 is now the latest release.

## Licence and attribution
- Course geometry: (c) [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The geometry in these packs is a derived database (aligned/corrected against imagery) and is offered here under the ODbL.
- Aerial imagery: USDA NAIP 2023 (public domain) since packs-v4, enhanced, resampled and cropped per hole; earlier packs used NJ OGIS 2020 orthophotography (State of New Jersey, public data).
- Elevation: USGS 3DEP (public domain).
- Scorecard data: yardage, par and handicap facts with their source noted in each `card.json`.

No personal data and no secrets are stored here.

## Kasumigaseki Country Club (2026-12-23)
Published in [packs-v5](https://github.com/lionelnggrok-netizen/caddiebot-packs/releases/tag/packs-v5): Kasumigaseki Country Club East v1 (par 71) and West v1 (par 72), Kawagoe, Saitama, Japan, 18 holes each. Pars and tee yardages follow the club's own course pages; the handicap order is from GolfPass, and the cards are marked unverified. packs-v5 also carries the packs-v4 courses unchanged in its `index.json` (their zips stay on packs-v4).

- Course geometry: (c) OpenStreetMap contributors, ODbL 1.0, aligned against the aerial photos.
- Aerial photos and elevation: 出典：国土地理院 (Geospatial Information Authority of Japan), seamless aerial photo tiles (zoom 17) and DEM1A elevation. 国土地理院の空中写真・標高データを加工して作成 (photos resampled, rotated and cropped per hole; elevation resampled to a 20 m grid).
