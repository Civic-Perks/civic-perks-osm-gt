# Guatemala — OpenStreetMap places and cities

The named places and the cities of **Guatemala** (GT), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 58,436 places in 5 part(s) of this repository
- 10,841 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **27 cities**, **280 towns** and 10,534 smaller settlements, 10,841 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Aldea Maczul | city | 14.9317 | -91.2156 |
| Antigua Guatemala | city | 14.5568 | -90.7337 |
| Chimaltenango | city | 14.6613 | -90.8194 |
| Chiquimula | city | 14.8006 | -89.5459 |
| Ciudad de Guatemala | city | 14.6416 | -90.5133 |
| Coatepeque | city | 14.7026 | -91.8656 |
| Cobán | city | 15.4702 | -90.3735 |
| Cuilapa | city | 14.2768 | -90.2989 |
| Don Justo | city | 14.5421 | -90.4543 |
| Escuintla | city | 14.3023 | -90.7866 |
| Flores | city | 16.9298 | -89.8915 |
| Guastatoya | city | 14.8547 | -90.0687 |
| Huehuetenango | city | 15.3184 | -91.4723 |
| Jalapa | city | 14.6344 | -89.9898 |
| Jutiapa | city | 14.2882 | -89.8935 |
| Mazatenango | city | 14.5331 | -91.5060 |
| Mixco | city | 14.6307 | -90.6062 |
| Puerto Barrios | city | 15.7275 | -88.5952 |
| Quetzaltenango | city | 14.8465 | -91.5194 |
| Retalhuleu | city | 14.5360 | -91.6781 |
| Salamá | city | 15.1021 | -90.3145 |
| San Marcos | city | 14.9644 | -91.7943 |
| Santa Cruz del Quiché | city | 15.0295 | -91.1496 |
| Sololá | city | 14.7722 | -91.1833 |
| Totonicapán | city | 14.9118 | -91.3600 |
| Villa Nueva | city | 14.5309 | -90.5963 |
| Zacapa | city | 14.9707 | -89.5297 |
| Acatenango | town | 14.5539 | -90.9423 |
| Agua Blanca | town | 14.4982 | -89.6499 |
| Aguacatán | town | 15.3423 | -91.3134 |
| Almolonga | town | 14.8150 | -91.4947 |
| Alotenango | town | 14.4863 | -90.8045 |
| Amatitlán | town | 14.4792 | -90.6195 |
| Asunción Mita | town | 14.3332 | -89.7111 |
| Atescatempa | town | 14.1763 | -89.7409 |
| Ayarza | town | 14.4134 | -90.0658 |
| Barberena | town | 14.3070 | -90.3611 |
| Boca del Monte | town | 14.5450 | -90.5271 |
| Caballo Blanco | town | 14.4952 | -91.8498 |
| Cabañas | town | 14.9344 | -89.7990 |
| Cabricán | town | 15.0747 | -91.6484 |
| Cajolá | town | 14.9227 | -91.6149 |
| Camotán | town | 14.8195 | -89.3723 |
| Canillá | town | 15.1670 | -90.8518 |
| Cantel | town | 14.8112 | -91.4557 |
| Casillas | town | 14.4189 | -90.2433 |
| Catarina | town | 14.8505 | -92.0776 |
| Chajul | town | 15.4849 | -91.0364 |
| Champerico | town | 14.2936 | -91.9118 |
| Chiantla | town | 15.3550 | -91.4578 |
| Chicacao | town | 14.5427 | -91.3267 |
| Chicamán | town | 15.3481 | -90.7993 |
| Chichicastenango | town | 14.9429 | -91.1117 |
| Chiché | town | 15.0093 | -91.0643 |
| Chilascó | town | 15.1222 | -90.1161 |
| Chinautla | town | 14.7029 | -90.5001 |
| Chinique | town | 15.0407 | -91.0266 |
| Chiquimulilla | town | 14.0876 | -90.3808 |
| Chisec | town | 15.8130 | -90.2897 |
| Chuarrancho | town | 14.8197 | -90.5125 |

The other 247 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
