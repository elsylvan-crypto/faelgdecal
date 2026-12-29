# Fælgdecal

Lav et billede af en tekst eller et logo om til skæreklare decals til carbonhjul. Alt kører i browseren, og billeder bliver ikke sendt til en server.

1. Vælg et billede, gerne med tydelig kontrast.
2. Beskriv størrelsen, for eksempel "700c, 50 mm profil, 200 mm lang, 3 stk. pr. side, 4 hjul".
3. Juster krumning og stregtykkelse.
4. Hent filen.

## Filer til skæring

| Fil | Til |
|---|---|
| EPS | Roland GS2-24 med CutStudio |
| PDF med `CutContour` | Roland BN-20A med VersaWorks |
| SVG og DXF | Andre skæreprogrammer |
| PDF på A4 | Prøvetryk i 1:1 |

Filerne er kontrolleret for mål og lukkede konturer, men endnu ikke prøvet på en maskine. Skær altid én prøve først.

Brug kun logoer, som du har ret til at bruge.

## Teknik

`index.html` er hele programmet og kræver ingen installation. `clipper.js` er [Clipper](https://www.npmjs.com/package/clipper-lib) 6.4.2, som bruges til stregtykkelsen. Licensen står øverst i filen.
