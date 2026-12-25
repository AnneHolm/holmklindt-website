# HolmKlindt.dk

Anne Holms portfolio om elektronik, programmering og 3D-print, med speciale i CAN-bus i varebiler og arbejdskøretøjer.

Siden er én statisk side uden byggeproces, framework eller eksterne JavaScript-afhængigheder. Den udgives med GitHub Pages fra branch `main` på domænet holmklindt.dk.

## Design

Siden er bygget som et teknisk datablad: roligt, nøgternt og uden reklamesprog.

- Lys baggrund (`#f8f7f3`) med mørkegrøn (`#2f5d46`) som eneste accentfarve.
- Skrifterne er IBM Plex Sans til tekst og IBM Plex Mono til etiketter, teknologier og billedtekster. De hentes fra Google Fonts.
- HK-monogrammet står i headeren, og stregtegningerne er sidens personlige præg.

## Sidens indhold

1. **Forside:** navn, overskrift, kort præsentation og stregtegningen af pickup og kassevogn.
2. **Mine kompetencer:** én række pr. område med nummeretiket, beskrivelse, eventuel stregtegning og links til de projekter, der viser kompetencen. Under rækkerne står listen over teknologier.
3. **Udvalgte projekter:** foldbare rækker med en kort beskrivelse og eventuelle skærmbilleder eller billeder.
4. **Footer:** mail, GitHub, LinkedIn og et link til budgettet.

## Filer

- `index.html`: hele siden og alle tekster.
- `styles.css`: design og mobilvisning.
- `script.js`: mobilmenu, årstal i footeren, billedforstørrelse og udfoldning af projekter, når der linkes til dem.
- `budget/index.html`: budgetberegner bag login. Indholdet er krypteret, så filen kan ikke redigeres direkte.
- `assets/logo/`: HK-monogrammet i hvid og grøn (`holmklindt-monogram-groen.svg` bruges i headeren) samt favicon.
- `assets/praesentation/`: stregtegninger til forsiden og kompetencerne.
- `assets/projekter/can-bus/`: billeder og skærmbillede fra CAN-REngineer og CAN-bus-modulet.
- `assets/projekter/port-control/`: skærmbilleder fra Port Control-appen.

De øvrige mapper i `assets/` stammer fra tidligere versioner af siden og bruges ikke længere.

## Sådan tilføjes indhold

**En ny kompetence:** kopiér en `<article class="skill">` i `index.html` og ret nummer, overskrift, tekst og projektlinks. Skal rækken have en stregtegning, bruges klassen `skill has-art` med en `<figure class="skill-art print-card">`. Husk at rette antallet af områder ("05 områder") i sektionens overskrift.

**Et nyt projekt:** kopiér en `<details>` under "Udvalgte projekter" og giv den et unikt `id`. Et link fra en kompetence til `#det-id` folder projektet ud. Billeder lægges i en ny mappe under `assets/projekter/` og indsættes som `<figure class="print-card">`, så de kan forstørres. Brug WebP, og giv alle billeder en beskrivende `alt`-tekst.

**En ny teknologi:** tilføj den i listen under "Teknologier", adskilt med ` · `.

## Lokal visning

Åbn `index.html` direkte i en browser.

## Afgørelser om indhold

- Projekter, som tilhører en tidligere arbejdsgiver, vises kun som kompetence, uden produktnavne og layouts.
- Siden indeholder ikke private billeder, adresse eller telefonnummer.
- IT-drift, hjemmesider og AI er ikke med.
