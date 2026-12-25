# 3dbag-slim

Afgeslankte (compacte) tegels van de **3DBAG**, gemaakt voor de webtool
[windbelasting.nl](https://windbelasting.nl). Elke tegel bevat per gebouw alleen de
voetafdruk en de gebouwhoogte; alle overige 3DBAG-gegevens en alle 3D-geometrie zijn
weggelaten. Dit maakt het opvragen ongeveer 45 keer kleiner dan de originele tegels.

*Compact tiles derived from 3DBAG for windbelasting.nl: per building only the footprint
and the height are kept.*

## Bronvermelding / Attribution

Deze data is afgeleid van de **3D BAG** van **TU Delft** en **3DGI**
(<https://3dbag.nl>, <https://docs.3dbag.nl>), release **15 december 2026 (v20261215)**.

> 3DBAG by tudelft3d and 3DGI, https://3dbag.nl

De 3DBAG is zelf samengesteld uit de BAG (Kadaster) en de AHN (Rijkswaterstaat /
waterschappen). Voor de actuele licentievoorwaarden en de volledige bronvermelding van de
originele dataset: zie <https://docs.3dbag.nl>. Deze afgeleide dataset wordt aangeboden
onder dezelfde voorwaarden als de bron, met behoud van bovenstaande vermelding.

Er wordt **geen garantie** gegeven op juistheid of volledigheid. De afgeleide data is
uitsluitend bedoeld voor gebruik in windbelasting.nl; gebruik voor andere doeleinden is voor
eigen risico. De originele, volledige data is te vinden bij 3DBAG.

## Inhoud

```
v20261215/
  index.json              lijst met tegels en hun begrenzing (RD New, meters)
  tiles/<z>/<x>/<y>.json  afgeslankte tegel
```

### Formaat van een tegel

```json
{ "v": 1, "release": "v20261215", "tile": "7/680/16", "crs": "EPSG:28992",
  "b": [ [h_cm, x0_cm, y0_cm, dx1, dy1, dx2, dy2, ...], ... ] }
```

- `h_cm`: gebouwhoogte in centimeters (70e percentiel dakhoogte min maaiveld,
  `b3_z_dak_70p − b3_z_maaiveld`).
- `x0_cm, y0_cm`: eerste hoekpunt van de buitenring van de voetafdruk, in RD New
  (EPSG:28992), in centimeters.
- `dx, dy`: overige hoekpunten als verschil ten opzichte van het eerste hoekpunt, in
  centimeters.
- Afronding op 1 cm; bij vergelijking met de originele tegels is het maximale verschil
  5 mm in hoogte en 7 mm in positie.

## Hoe wordt dit gemaakt

Met het script `scripts/slim-3dbag.mjs` uit de repository van windbelasting.nl. De regels
voor het kiezen van de hoogte en de voetafdruk staan in `src/tileSlim.js` en worden zowel
door dat script als door de webtool gebruikt.

Bij een nieuwe 3DBAG-release wordt een nieuwe map (bijvoorbeeld `v2027xxxx/`) naast de
bestaande toegevoegd.
