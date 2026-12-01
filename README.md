# Avokartasto (Tauri v2 + React + OpenLayers)

## Esivaatimukset (Windows 10/11)
1. **Microsoft C++ Build Tools** (Visual Studio Installer → "Desktop development with C++")
2. **Rust**: https://rustup.rs (valitse MSVC-toolchain)
3. **Node.js 18+**
4. **WebView2** (Windows 11:ssa valmiina)

## Käynnistys
```
npm install
npm run icons                   # luo src-tauri/icons tiedostosta app-icon.png
npm run tauri dev               # kehitystila (ensimmäinen Rust-käännös kestää useita minuutteja)
npm run tauri build             # asennuspaketti: src-tauri/target/release/bundle/
npm test                        # tyyppitarkistus (tsc) ja yksikkötestit (Vitest)
```
`npm run dev` käynnistää pelkän frontendin selaimessa (localhost:1420) – SQLite ja paikalliset kartat toimivat vain Taurissa.

## API-avaimet (Asetukset-ikoni oikeassa yläkulmassa)
- Maanmittauslaitos: https://www.maanmittauslaitos.fi/rajapinnat/api-avaimen-ohje
- Lantmäteriet Topo: Lantmäteriet-käyttäjän sähköposti ja salasana
- OpenWeatherMap: openweathermap.org/api
- Copernicus Data Space: dataspace.copernicus.eu (WMS/WFS Instance ID)

Lisää käyttöönotosta [API_JA_GOOGLE_KARTTATASOT.md](API_JA_GOOGLE_KARTTATASOT.md)

API-avaimet ja Lantmäteriet-tunnukset tallennetaan Windowsin suojattuun
käyttöjärjestelmän tunnussäilöön, eivät sovelluksen SQLite-tietokantaan.

## Projektirakenne

```text
karttasovellus/
├── src/                        # React + TypeScript -frontend
│   ├── app/                    # Sovelluksen runko, työkalupalkki, dialogit ja pikanäppäimet
│   ├── features/               # Ominaisuusmoduulit (components, hooks, domain, model, services)
│   │   ├── debug/              # Diagnostiikkanäkymä ja pyyntö-/tiiliseuranta
│   │   ├── layers/             # Karttatasot, ryhmittely, piirtotyökalut ja editorit
│   │   ├── location-info/      # Koordinaatti-, korkeus-, aurinko- ja säätiedot
│   │   ├── map/                # OpenLayers-karttanäkymä, vuorovaikutukset ja Copernicus-ohjaimet
│   │   ├── markers/            # Merkkikansiot, merkkipaneeli ja merkkien haku
│   │   ├── measurements/       # Mittaukset, GeoJSON-vienti ja korkeusprofiili
│   │   ├── routing/            # Reitinhaku ja reittiohjeet (Valhalla + OSRM)
│   │   ├── search/             # Paikkahaku (Nominatim) ja käänteinen geokoodaus
│   │   └── settings/           # Asetustyypit, lomakkeet ja oletusasetukset
│   ├── infrastructure/         # Ulkoiset integraatiot
│   │   ├── export/             # Tiedostojen vienti
│   │   └── tauri/              # Tauri-rajapinnat (tiilet, lähteet, maasto, Nominatim, asetukset)
│   ├── shared/                 # Yhteiset apurit, projektiot ja tyypit (async, geo, types)
│   ├── store/                  # Zustand-tilanhallinta (mapStore.ts ja slices/)
│   ├── index.css
│   └── main.tsx
├── src-tauri/                  # Tauri v2 / Rust -backend
│   ├── capabilities/           # Taurin oikeusmääritykset (default.json)
│   ├── icons/                  # Sovellusikonit eri alustoille
│   ├── resources/              # Oletuskarttalähteet (default_maps.json)
│   ├── src/
│   │   ├── db/                 # SQLite-tietokanta, migraatiot ja oletusdata
│   │   ├── sources/            # Karttalähteiden hallinta, validointi ja välimuisti
│   │   ├── tiles/              # Paikallisten ja etätiilien haku
│   │   ├── export.rs           # Tiedostojen tallennus ja vienti
│   │   ├── features.rs         # Omien kohteiden ja merkkien hallinta
│   │   ├── lib.rs              # Tauri-komentojen rekisteröinti ja alustus
│   │   ├── main.rs             # Rust-sovelluksen käynnistyspiste
│   │   ├── nominatim.rs        # Nominatim-geokoodaus
│   │   ├── secrets.rs          # Käyttöjärjestelmän suojattu tunnussäilö
│   │   ├── settings.rs         # Asetusten tallennus
│   │   └── terrain.rs          # Maasto- ja korkeustiedot
│   ├── Cargo.toml
│   └── tauri.conf.json
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## Frontendin rakenne

Frontend on jaettu ominaisuuksien ja integraatioiden mukaan:

- `src/app` sisältää sovelluksen rungon, työkalupalkin, latausnäkymän ja yleiset dialogit.
- `src/features/map` sisältää karttanäkymän, OpenLayers-integraation ja kartan tyylit.
- `src/features/search` sisältää paikkahaun (Nominatim) ja käänteisen geokoodauksen.
- `src/features/layers` sisältää karttatasojen listan, ryhmittelyn ja editorit (oletuslähteet: `src-tauri/resources/default_maps.json`).
- `src/features/markers` sisältää merkkikansiot, merkkipaneelin ja omien merkkien haun.
- `src/features/measurements` sisältää mittausten muotoilun, GeoJSON-viennin ja korkeusprofiilin.
- `src/features/routing` sisältää ilmaisen reitinhaun ja reittiohjeet (Valhalla + OSRM).
- `src/features/location-info` sisältää koordinaatti-, korkeus- ja säätiedot.
- `src/features/settings` sisältää asetustyypit, lomakkeet ja oletusasetukset.
- `src/features/debug` sisältää diagnostiikkanäkymän ja pyyntö-/tiiliseurannan.
- `src/store` sisältää Zustand-tilanhallinnan (`mapStore.ts` ja `slices/`).
- `src/infrastructure/tauri` sisältää Tauri-, tile-, lähde-, maasto-, Nominatim-, asetus- ja feature-rajapinnat.
- `src/infrastructure/export` sisältää tiedostojen viennin (`exportFile.ts`).
- `src/shared` sisältää ulkoisista ominaisuuksista riippumattomat yhteiset apurit, projektiot ja tyypit.
