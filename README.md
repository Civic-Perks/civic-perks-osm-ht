# Haiti — OpenStreetMap places and cities

The named places and the cities of **Haiti** (HT), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 42,559 places in 4 part(s) of this repository
- 5,252 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **24 cities**, **122 towns** and 5,106 smaller settlements, 5,252 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Anse-à-Galets | city | 18.8334 | -72.8656 |
| Cap-Haïtien | city | 19.7595 | -72.2008 |
| Carrefour | city | 18.5345 | -72.4093 |
| Comendador | city | 18.8767 | -71.7051 |
| Croix-des-Bouquets | city | 18.5775 | -72.2296 |
| Dajabón | city | 19.5501 | -71.7039 |
| Delmas | city | 18.5519 | -72.2920 |
| Fort-Liberté | city | 19.6636 | -71.8367 |
| Hinche | city | 19.1445 | -72.0088 |
| Jacmel | city | 18.2353 | -72.5375 |
| Jérémie | city | 18.6446 | -74.1139 |
| Les Cayes | city | 18.1944 | -73.7512 |
| Les Gonaïves | city | 19.4461 | -72.6884 |
| Léogâne | city | 18.5111 | -72.6334 |
| Miragoâne | city | 18.4448 | -73.0886 |
| Ouanaminthe | city | 19.5485 | -71.7258 |
| Pedernales | city | 18.0372 | -71.7442 |
| Port-au-Prince | city | 18.5473 | -72.3396 |
| Port-de-Paix | city | 19.9390 | -72.8308 |
| Pétion-Ville | city | 18.5132 | -72.2860 |
| Saint-Marc | city | 19.1020 | -72.6995 |
| Saint-Michel-de-l'Attalaye | city | 19.3740 | -72.3332 |
| Sainte Anne | city | 19.6093 | -72.6165 |
| Tabarre | city | 18.5620 | -72.2507 |
| Acul-du-Nord | town | 19.6822 | -72.3184 |
| Anse-d'Hainault | town | 18.4859 | -74.4519 |
| Anse-Rouge | town | 19.6320 | -73.0551 |
| Anse-à-Pitres | town | 18.0420 | -71.7623 |
| Anse-à-Veau | town | 18.5035 | -73.3453 |
| Aquin | town | 18.2809 | -73.3945 |
| Arcahaie | town | 18.7702 | -72.5118 |
| Arnaud | town | 18.4470 | -73.3885 |
| Arrecife | town | 18.1040 | -71.8248 |
| Aubry | town | 18.7217 | -72.3755 |
| Bahon | town | 19.4702 | -72.1155 |
| Baie-de-Henne | town | 19.6639 | -73.2098 |
| Bainet | town | 18.1849 | -72.7517 |
| Banane | town | 18.1442 | -71.7609 |
| Bannique | town | 19.0865 | -72.6901 |
| Baradères | town | 18.4829 | -73.6387 |
| Bas-Limbé | town | 19.7700 | -72.3832 |
| Bassin-Bleu | town | 19.7805 | -72.7992 |
| Belladère | town | 18.8660 | -71.7636 |
| Belle-Anse | town | 18.2383 | -72.0662 |
| Beraca | town | 19.9469 | -72.7757 |
| Bois Neuf | town | 19.0209 | -72.7448 |
| Bombardopolis | town | 19.6911 | -73.3375 |
| Boucan Carré | town | 18.9249 | -72.1473 |
| Boucan Guillaume | town | 18.1639 | -71.7906 |
| Bánica | town | 19.0811 | -71.7022 |
| Cabaret | town | 18.7364 | -72.4171 |
| Camp-Marie | town | 19.0403 | -72.7335 |
| Cange | town | 18.9319 | -71.9936 |
| Capotille | town | 19.4461 | -71.6932 |
| Caracol | town | 19.6939 | -72.0179 |
| Carice | town | 19.3783 | -71.8313 |
| Cavaillon | town | 18.2996 | -73.6537 |
| Cayes-Jacmel | town | 18.2313 | -72.3965 |
| Cerca-la-Source | town | 19.1660 | -71.7905 |
| Chalon | town | 18.4101 | -73.0897 |

The other 86 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
