# Haiti — OpenStreetMap places and cities

The named places and the cities of **Haiti** (HT), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 42,586 places in 4 part(s) of this repository
- 5,256 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 220 transport stops and 81 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **24 cities**, **123 towns** and 5,109 smaller settlements, 5,256 rows in all:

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
| Pétion-Ville | city | 18.5134 | -72.2869 |
| Saint-Marc | city | 19.1020 | -72.6995 |
| Saint-Michel-de-l'Attalaye | city | 19.3740 | -72.3332 |
| Sainte Anne | city | 19.6093 | -72.6165 |
| Tabarre | city | 18.5620 | -72.2507 |
| Abricots | town | 18.6471 | -74.3074 |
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
| Bassin-Bleu | town | 19.7811 | -72.8003 |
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
| Chansolme | town | 19.8796 | -72.8359 |
| Chardonnières | town | 18.2741 | -74.1625 |
| Cité Soleil | town | 18.5779 | -72.3355 |
| Colline des Chênes | town | 18.2403 | -71.9051 |
| collines des chenes | town | 18.2383 | -71.9062 |
| Colonia Japonesa | town | 19.5850 | -71.7185 |
| Corail | town | 18.5670 | -73.8893 |
| Côteaux | town | 18.2063 | -74.0401 |
| Dame-Marie | town | 18.5613 | -74.4190 |
| Deschapelles | town | 19.0749 | -72.4907 |
| Desdunes | town | 19.2955 | -72.6461 |
| Dessalines | town | 19.2613 | -72.5170 |
| Dlemeche | town | 19.1966 | -72.4891 |
| Dondon | town | 19.5274 | -72.2427 |
| Dérac | town | 19.6551 | -71.8147 |
| Ennery | town | 19.4846 | -72.4849 |
| Fond-des-Blancs | town | 18.2773 | -73.1256 |
| Fonds-des-Nègres | town | 18.3588 | -73.2411 |
| Fonds-Parisien | town | 18.5067 | -71.9818 |
| Fonds-Verrettes | town | 18.3939 | -71.8558 |
| Ganthier | town | 18.5320 | -72.0679 |
| Grand-Bassin | town | 19.5769 | -71.9369 |
| Grand-Gosier | town | 18.1850 | -71.9174 |
| Grand-Goâve | town | 18.4282 | -72.7682 |
| Grande Caille | town | 18.3525 | -73.1179 |
| Grande-Rivière-du-Nord | town | 19.5778 | -72.1693 |
| Grande-Saline | town | 19.2461 | -72.7738 |
| Gros-Morne | town | 19.6704 | -72.6746 |
| Jean-Rabel | town | 19.8557 | -73.1924 |
| Jeanton | town | 19.0749 | -72.7077 |
| Jeanton I | town | 19.0839 | -72.7191 |
| L'Asile | town | 18.3844 | -73.4144 |
| L'Estère | town | 19.3031 | -72.6102 |
| La Chapelle | town | 18.9115 | -72.3120 |
| Lascahobas | town | 18.8299 | -71.9358 |
| Le Borgne | town | 19.8451 | -72.5232 |
| Les Anglais | town | 18.3062 | -74.2170 |
| Liancourt | town | 19.1263 | -72.5409 |
| Limbé | town | 19.7064 | -72.4029 |
| Limonade | town | 19.6704 | -72.1242 |
| Los Arroyos | town | 18.2383 | -71.7527 |
| Los arroyos | town | 18.2406 | -71.7520 |
| Mapou | town | 18.2559 | -71.9526 |
| mapou | town | 18.2622 | -71.9576 |
| Marchand Déssalines | town | 19.2655 | -72.5281 |
| Mare-Rouge | town | 19.8020 | -73.2571 |
| Marigot | town | 18.2312 | -72.3235 |
| Marmelade | town | 19.5174 | -72.3619 |
| Maïssade | town | 19.1748 | -72.1396 |
| Milot | town | 19.6079 | -72.2148 |
| Mirebalais | town | 18.8344 | -72.1048 |
| Mombin-Crochu | town | 19.3698 | -71.9824 |
| Mont-Organisé | town | 19.4097 | -71.7811 |
| Moron | town | 18.5602 | -74.2581 |
| Môle-Saint-Nicolas | town | 19.8070 | -73.3766 |
| Pedro Santana | town | 19.1040 | -71.6960 |
| Pepillo Salcedo | town | 19.7020 | -71.7505 |
| Perches | town | 19.5218 | -71.9227 |
| Pestel | town | 18.5421 | -73.7921 |
| Petit-Goâve | town | 18.4327 | -72.8654 |
| Petit-Trou-de-Nippes | town | 18.5260 | -73.5081 |
| Petite Rivière | town | 19.1241 | -72.4814 |
| Pignon | town | 19.3371 | -72.1158 |
| Plaisance | town | 19.5981 | -72.4704 |
| Pointe-à-Raquette | town | 18.7850 | -73.0605 |
| Pont-Sondé | town | 19.1495 | -72.6156 |
| Port-Salut | town | 18.0768 | -73.9181 |
| Port-à-Piment | town | 18.2502 | -74.0962 |
| Quartier-Morin | town | 19.6972 | -72.1578 |
| Ranquitte | town | 19.4132 | -72.0834 |
| Saint-Louis-du-Nord | town | 19.9334 | -72.7209 |
| Saint-Louis-du-Sud | town | 18.2625 | -73.5461 |
| Saint-Michel-du-Sud | town | 18.3753 | -73.1105 |
| Saint-Raphaël | town | 19.4393 | -72.1994 |
| Sainte-Suzanne | town | 19.5835 | -72.0891 |
| Terre-Neuve | town | 19.6007 | -72.7816 |
| Terrier-Rouge | town | 19.6373 | -71.9545 |
| Thiotte | town | 18.2443 | -71.8420 |
| Thomassique | town | 19.0817 | -71.8406 |
| Thomazeau | town | 18.6521 | -72.0938 |
| Thomonde | town | 19.0170 | -71.9598 |
| Tilory | town | 19.2355 | -71.6832 |
| Trou-du-Nord | town | 19.6168 | -72.0249 |
| Vallières | town | 19.4353 | -71.9208 |
| Verrettes | town | 19.0508 | -72.4674 |
| Étroits | town | 18.8628 | -72.9488 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
