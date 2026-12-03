# Muutosloki

Kaikki merkittävät muutokset Avokartasto-projektiin dokumentoidaan tähän tiedostoon.

## [Julkaisematon]

### Lisätty
- Release-työnkulku liittää GitHub Release -julkaisuun myös suoraan ajettavan Windows-binäärin (`Avokartasto_<versio>_x64.exe`) asennuspakettien lisäksi.

## [1.1.2] - 2026-12-03

### Lisätty
- **Koordinaattihaku hakupalkkiin:** tunnistaa ja jäsentää useita koordinaattimuotoja (esim. WGS84-desimaaliasteet, DMS-muoto sekä ETRS-TM35FIN / KKJ) ja keskittää kartan suoraan annettuun pisteeseen.
- **GitHub Actions -automaatio:** jatkuvan integraation työnkulku (`ci.yml` — tyyppitarkistus, Vitest-testit, tuotantobuild ja Rust `cargo check`/`cargo test`) sekä tagipohjainen Windows-julkaisuputki (`release.yml` — versiosynkronoinnin tarkistus, muutoslokin poiminta ja Draft Release `.exe`- ja `.msi`-asennuspaketeille).

### Muutettu
- Dokumentaation laajennus (`README.md`, `CHANGELOG.md` sekä `GEMINI.md`-ohjeet muutoslokin automaattiseen ylläpitoon).

## [1.1.1] - 2026-11-22

### Lisätty
- **Kuva- ja PDF-karttatasot (`img`) sekä sijainnin säätö kartalla:**
  - Tuki paikallisille ja verkkopohjaisille `.pdf`-, `.jpg`- ja `.png`-tasoille sekä PDF-sivunvalitsin.
  - Dynaaminen korkearesoluutioinen PDF-renderöinti Web Workerissa (`OffscreenCanvas`) lähelle zoomatessa.
  - WGS84-georeferointikentät (`ImageExtentFields`) sekä interaktiivinen 8-kahvainen säätökehys kartalla (siirto, venytys, kuvasuhteen lukitus ja kierto hienosäädöllä).
- **Piirtotasot (`draw`):** vapaakäsi-, viiva-, alue- ja pistetyökalut, olemassa olevien piirrosten muokkaus, väri- ja viivanleveysvalinnat, kumoa-toiminto sekä automaattinen GeoJSON-tallennus.
- **Laajennettu karttatasojen lisäys ja WMTS-tuki:** kaksivaiheinen lisäysvalikko (pohja- ja päällyskartat), WMTS-tuki automaattisella `GetCapabilities`-jäsennyksellä, GeoJSON/GPX/KML/WFS-päällyskartat sekä zoom-offset- ja suurennusasetukset.
- **Usean mittauksen yhdistäminen ja monivalinta:** `Ctrl`/`Cmd`-monivalinta, `MultiMeasurementBar`-hallintapalkki, päätepisteestä jatkettujen mittausten ketjutus ja `"Valitse yhdistetyt"` -toiminto sekä reitityksen hakulistojen näppäimistönavigointi.
- **Live-mittausbadge ja matkamerkit:** kursorin mukana kulkeva reaaliaikainen pituus- ja pinta-alamerkki piirron aikana sekä zoomiin ja UI-tyyliin mukautuvat segmenttimatkamerkit kartalla.
- **Navigointipikanäppäimet:** pikanäppäin edelliseen karttatasoon palaamiseen sekä nuolinäppäimillä zoomaus (`Shift + ↑ / ↓`).
- **API-avainten ja Google-karttatasojen ohjeet:** uusi ohjedokumentti (`API_JA_GOOGLE_KARTTATASOT.md`) sekä laajennettu API-avainosio asetuksissa.

### Muutettu
- **Paneelien ja käyttöliittymän uudistus:** merkkien ja kansioiden raahaus- ja pudotusjärjestely (`useFeatureDrag`), uudet kontekstivalikot kohteille ja kansioille sekä selkeytetyt taso- ja kohderivit.
- **Maastoreitityksen optimoinnit:** kustannusmallin ja reitin tasoituksen parannukset sekä eriytetyt maastoreititysmoduulit.
- **Koodipohjan modulointi:** frontendin ja Rust-backendin jako selkeisiin ominaisuushakemistoihin ja käyttämättömien riippuvuuksien poisto.

### Korjattu
- Kuva- ja PDF-tasojen tuonnin, muunnosten ja sijainnin säädön virheet.
- Kompassin pyörimis- ja palautuskäyttäytymisen virheet.
- Mittaustyökalun, pohjakartan vaihdon (`useBasemapLayer`) ja merkkieditorin reunatapauskorjaukset.

## [1.1.0] - 2026-11-13

### Lisätty
- **Kokeellinen maastoreititys (terrain routing):** korkeusmalliin (DEM) ja esteaineistoon (OSM/Overpass) perustuva A*-reititys Web Workerissa, nousuvertailu sekä maastoreitityksen lisäasetukset mittaustyökalussa.
- **Näppäimistöintegraatio ja muokattavat pikanäppäimet:** globaalit pikanäppäimet, näppäimistönavigointi valikoissa ja dialogeissa, pikanäppäinten muokkaus asetuksissa sekä karttafokuksen automaattinen palautus.
- **Diagnostiikka:** laajennettu `DebugOverlay` ja lisätyt debug-ominaisuudet.

### Korjattu
- Copernicus Sentinel-2 -karttalähteen ja parametrien (pilvisyys/aikaväli) toimintavirheet.
- Sääikkunan (`WeatherModal` / `WeatherForecastView`) ja kohdepaneelin näyttö- ja tilavirheet.

## [1.0.0] - 2026-11-13

### Lisätty
- **Avokartaston ensimmäinen julkaisuversio (Tauri 2 + React + OpenLayers + Rust/SQLite):** työpöydän karttasovellus paikallisille (`.mbtiles`, tiilikansiot) ja verkkokarttalähteille (XYZ, WMS, WFS, vektoritiilet).
- **Oletuskartat ja Copernicus Sentinel-2:** sisäänrakennetut karttalähteet (mm. OpenStreetMap ja laajennetut ArcGIS-kartat) sekä Copernicus Sentinel-2 -satelliittikuvien hallintapaneeli (pilvisyysraja, kerrosvalitsin, päivämäärä- ja aikavälivalinta).
- **Paikkahaku, merkit ja kansiot:** Nominatim-paikkahaku mukaan lukien omat tallennetut merkit, merkkien luonti ja muokkaus, kansiohallinta sekä käänteisgeokoodaus.
- **Mittaustyökalu ja reitinhaku:** etäisyys- ja pinta-alamittaukset, korkeusprofiili, GeoJSON-vienti sekä reitinhaku navigointiohjeineen.
- **Tietolaatikko (InfoBox) ja sääikkuna:** kursorin koordinaatit, korkeus, aurinkoajat sekä päivitetty Open-Meteo-sääennuste.
- **Ulkoasu, asetukset ja diagnostiikka:** vaalea/tumma teema, UI-tyylit (`modern`, `classic`, `retro`), käyttöliittymän skaalaus, sovellusikoni ja Debug-overlay.
