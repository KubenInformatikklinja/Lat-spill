# 古代人生 – Ancient Life

Et tekstspill i det gamle Kina. Hele spillet ligger i én fil: `index.html`. Ingen installasjon eller internett kreves.

## Slik starter du

### Alternativ 1: Dobbeltklikk (enklest)
1. Åpne spillmappen.
2. Dobbeltklikk på `index.html`.
3. Spillet åpnes i standardnettleseren din.

### Alternativ 2: Fra terminalen (Windows PowerShell)
```powershell
cd "<spillmappen>"
start index.html
```

### Alternativ 3: Lokal server (valgfritt)
Hvis du har Node.js:
```powershell
cd "<spillmappen>"
npx serve
```
Åpne adressen som vises (vanligvis http://localhost:3000).

## For andre
- Kopier hele mappen (eller bare `index.html`) til din egen maskin.
- Åpne `index.html` i en moderne nettleser (Chrome, Edge, Firefox, Safari).
- Du kan også legge filen på GitHub Pages eller en annen nettside-vert.

## Språk
Velg norsk, engelsk eller ukrainsk i startmenyen.

## Dokumentasjon

### Spillet
- Trykk **Start** for å få et tilfeldig liv (kvinne eller mann) i en tilfeldig epoke (Han, Tang, Song, Ming).
- Livet starter som spedbarn og varer til 30 år. Karakteren vokser og utseendet (hanfu, chibi-stil) endres.
- Trykk **Lev et år** for å gå ett år fram. Hvert år kan en tilfeldig hendelse oppstå. Noen har valg, andre skjer bare.
- Fullførte hendelser logges under **Livshistorie** med år og alder.

### Egenskaper (0–100)
Helse, Intelligens, Skjønnhet og Dyd (omdømme).

### Relasjoner
Fanen **Relasjoner** viser familie (foreldre, søsken, ektefelle, barn) og venner med utseende og en relasjonsmåler fra 0 til 100.

### Kongelig liv
- 18 % sjanse for å bli født som prins eller prinsesse.
- Faren er keiseren. Moren er tilfeldig keiserinne, keiserens kone eller konkubine.
- Egne hoffhendelser (besøk, lærere, intriger, gjestebud, jakt, kampen om tronen).
- Mulighet for forlovelse med en adelig.

### Tidslinje og generasjoner (v7)
- Livet varer inntil 100 år (tidslinje 140 år). Karakteren kan dø av alderdom, sykdom eller barselsfeber, og får da et navneskilt, et ettermæle og en oversikt over ryktet.
- Etter døden kan du fortsette som ektefelle, barn eller barnebarn (arver egenskaper, rykte og familiens makt).
- 600 statushendelser (100 per status), laget av 20 situasjoner × 5 omgivelser/personer per status. De er kombinerte, ikke 600 håndskrevne.
- Egenskapene styrer utfallet av valg: under 20 gir som regel fiasko, 40–50 nøytralt, 90+ lykkes oftest. Dyd og skjønnhet kan skjule ondskap.

### Utvelgelse av konkubiner
- Adelige jenter (16–20 år, ugifte) har 60 % sjanse for en utvelgelse med 3–6 prøver over ett år, til slutt audiens hos keiseren. Feiler du et viktig trinn, sendes du hjem.

### Haremet
- Rangene: konkubine av 3. og 2. rang, keiserlig konkubine (med prefiks som Xian, Shu, De, Wan, Rong), gemalinne (maks 4), adelig gemalinne (maks 2) og keiserinne.
- Innflytelsesskala: familiens makt (viktigst), oppførsel, sønn (+30) eller datter (+10), keiserens besøk.
- Relasjoner: keiseren (hage, evnukk, arbeidsværelse, te, mat, Go, musikk, poesi), enkekeiserinnen og en personlig tjenestepike (straffe, tilgi, avskjedige). Hver handling koster en av tre handlinger per år.
- Knappen **Haremet** viser keiserinnen, gemalinner og konkubiner med innflytelse og omdømme, og lar deg spre rykter, intrigere, forgifte keiserinnen (20 %), få en gemalinne degradert eller sendt til Det kalde palasset, eller vente.
- Skjulte krav for å bli keiserinne: rang som gemalinne, keiserens og enkekeiserinnens gunst, nok innflytelse og ledig plass (eller en vellykket utfordring).
- Knappen **Keiserens barn** viser prinser og prinsesser, fødselsrekkefølge, mor, egenskaper og kronprinsen. Dør keiseren og sønnen din er kronprins, blir du keisermor; ellers kan du bli enkekeiserinne.

### Filer
- `index.html`: hele spillet (HTML, CSS og JavaScript).
- `ru.js`: russiske oversettelsestabeller.
- `README.md`: denne dokumentasjonen.

### Teknisk
- Ren HTML/CSS/JavaScript uten avhengigheter.
- Tekster ligger i en `TXT`-struktur per språk. Hendelser ligger i `hendelser`-listen med felles logikk og oversatte tekster.
- Ny hendelse: legg til et objekt i `hendelser` med `id`, `fra`, `til`, valg/utfall og tekster for `no`, `en` og `uk` (like mange tekster som utfall).

## v8
- Russisk lagt til med egen lesbar skrifttype for uk/ru. Russiske tekster er oversatt på nytt, setning for setning, til rent russisk uten ukrainske ord (tabellene `RUT`/`RUP` i `ru.js`, brukt av `RU()`), og alle russiske tekster bruker høflig «вы».
- Arvefølge: når en ny keiser tar tronen, er det hans egne sønner som er arvinger; søsken av den nye keiseren vises ikke lenger. Spillerens eget barn blir keiser → egne barn vises under «Keiserens barn».
- Keisermor, enkekeiserinne og stor enkekeiserinne (太皇太后, keiserens bestemor) har egne relasjoner med handlinger (besøk, gave, lese). Enkekonkubiner ser bare de som faktisk finnes, og aldri en «keisermor» hvis sønnen ikke er keiser. Oversikten «Keiserfamilien» vises øverst på prinsesiden.
- Flere utseendevalg: oyeformer, frisyrer, klaer (krage, moenster, plisse, slor), hudtoner. Kinesiske utseender har aldri blaa oyne eller hvitt haar.
- Relasjonskort har en enkelt knapp Handlinger: hushjelp, foreldre (tilbring tid, hils), ektefelle (tid, faa barn), venner (tid).
- Hushjelpen gjoer feil av og til; Gi sjanse/Straff vises bare etter en feil.
