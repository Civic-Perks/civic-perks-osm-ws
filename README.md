# Samoa — OpenStreetMap places and cities

The named places and the cities of **Samoa** (WS), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 5,111 places in 1 part(s) of this repository
- 645 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **27 towns** and 617 smaller settlements, 645 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Apia | city | -13.8345 | -171.7631 |
| A'opo | town | -13.5392 | -172.5189 |
| Afega | town | -13.7998 | -171.8524 |
| Aleipata | town | -14.0181 | -171.4665 |
| Asau | town | -13.5154 | -172.6274 |
| Falealili | town | -14.0015 | -171.6946 |
| Falease'ela | town | -13.9296 | -171.9683 |
| Falelatai | town | -13.8930 | -172.0066 |
| Faleālupo | town | -13.5379 | -172.7389 |
| Lalomanu | town | -14.0414 | -171.4485 |
| Lefaga | town | -13.9345 | -171.9304 |
| Lepa | town | -14.0394 | -171.5225 |
| Leulumoega | town | -13.8265 | -171.9614 |
| Lufilufi | town | -13.8777 | -171.6008 |
| Malua | town | -13.8013 | -171.9029 |
| Mulifanua | town | -13.8484 | -172.0379 |
| Safata | town | -13.9607 | -171.8484 |
| Safotulafai | town | -13.6710 | -172.1886 |
| Safune | town | -13.4809 | -172.4306 |
| Salamumu | town | -13.9813 | -171.9271 |
| Sale'aula | town | -13.4525 | -172.3334 |
| Saleimoa | town | -13.8145 | -171.8932 |
| Samamea | town | -13.9353 | -171.5300 |
| Satapuala | town | -13.8324 | -171.9848 |
| Satupa'itea | town | -13.7414 | -172.3407 |
| Si'umu | town | -14.0080 | -171.7793 |
| Sālelologa | town | -13.7434 | -172.2186 |
| Vailoa | town | -13.7509 | -172.3108 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
