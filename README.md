# Sladi

Rallin aikahaaste kavereita vastaan. Pystysuuntainen 3D-rallipeli puhelimen selaimeen: auto kulkee valmista reittiä,
ja pelaaja säätää vain vauhtia kaasulla ja jarrulla. Liian kova vauhti mutkassa vie ulos.

## Ominaisuudet
- Kolme rataa: Japani (asfaltti), Suomi (sora) ja Ruotsi (lumi)
- Kolme autoa: Jokkis, F-ryhmä ja A-ryhmä
- Lähtövalot ja kierrosmittari: täydellinen lähtö voittaa noin 0,3 s
- Mitalit, haamuauto ja ennätykset jokaiselle radan ja auton yhdistelmälle
- Kaksintaistelu linkillä: kumpikin ajaa uuden kisan (3 yritystä), ajat paljastuvat kun molemmat ovat ajaneet.
  Ajot lasketaan aina uudelleen painalluksista, joten aikaa ei voi väärentää.
- Asennettava kotinäytölle (PWA), toimii myös ilman verkkoa viimeisimmän latauksen jälkeen

## Tiedostot
| Tiedosto | Sisältö |
|---|---|
| `index.html` | Koko peli (three.js ladataan jsDelivr-CDN:stä) |
| `assets/tracks/` | Ratakorttien kuvat |
| `assets/cars/` | Autokorttien kuvat |
| `assets/audio/` | Valikkomusiikki |
| `icons/` | Sovelluskuvakkeet |
| `manifest.webmanifest` | Kotinäytölle asennuksen tiedot |
| `sw.js` | Välimuisti offline-käyttöön |

## Julkaisu Cloudflare Pagesiin
1. Vie kaikki tiedostot GitHub-repon juureen.
2. Cloudflare → Workers & Pages → Create → Pages → yhdistä repo.
3. Build command: tyhjä, output directory: `/` (juuri).
4. Jokainen push GitHubiin päivittää pelin automaattisesti.

## Testaus omalla koneella
Peli tarvitsee paikallisen palvelimen (ES-moduulit eivät toimi suoraan tiedostosta):
```
python3 -m http.server 8000
```
ja avaa `http://localhost:8000`.

## Seuraavaksi
- Supabase: kirjautuminen, toplistat ja kaksintaistelujen tulokset automaattisesti
