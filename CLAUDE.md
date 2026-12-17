# CLAUDE.md · Checklist Tool

Dit is de **Checklist Tool** van Savills Valuations: één HTML-bestand waarmee een taxateur een
digitaal dossier (een map op de netwerkschijf, `T:\Archief\…`) naloopt tegen de interne checklist.
Het maakt een A4-pdf met vinkjes voor in het dossier. Eigenaar en gebruiker: Ramon Coppens (RSC),
uitvoerend taxateur. De huidige versie staat in `const VERSIE` en bovenaan `const VERSIES` in `index.html`.

## Belangrijkste afspraken

1. **Alles staat in `index.html`.** Er is geen bronmap en geen build: je wijzigt dit ene bestand.
2. **Eén zelfstandig bestand.** Vanilla JS, CSS en SVG, alles inline. Geen libraries, geen CDN, geen
   netwerk (`fetch`), geen modules. Het bestand moet lokaal (`file://`) werken in Microsoft Edge op
   Windows, ook offline.
3. **Versie bij elke oplevering** (zie Versiebeheer). Noem in je antwoord altijd het versienummer en
   wat er ten opzichte van de vorige versie is veranderd.
4. **Nederlands.** Teksten in de tool en op de pdf, en ook namen van functies en variabelen. Kort en in
   gebruikerstaal, zoals de bestaande teksten.
5. **Privacy.** De repo op GitHub is openbaar. Echte klant- en dossiernamen horen niet in de code, de
   demo's of commits. `voorbeelden/*.html` (echte inventarisaties) staat in `.gitignore`: nooit committen.
6. **De gebruiker beslist.** De tool stelt voor en vinkt alleen zekere punten zelf af; alles is te
   herzien. Parafen worden nooit automatisch gezet. Liever een punt open laten dan verkeerd afvinken.
7. **Blijf in `C:\Users\ramon.coppens\Documents\ClaudeProjects`.** Tijdelijke bestanden (testharnas,
   schermafdrukken, Edge-profiel) in `.werk\` in deze map; die staat in `.gitignore`.

## Mappen

```
index.html            de tool (HTML, CSS en JS in één bestand)
CLAUDE.md             dit bestand
.gitignore            .werk/ en voorbeelden/*.html
versies/              back-ups van eerdere versies ("Checklist Tool V1.3.html"); niet aanpassen
voorbeelden/
  Voorbeeld map Enkel Object\     het sjabloon: zo hoort een dossiermap er nu uit te zien
  Voorbeeld map Portefeuille\     idem voor een portefeuille (objectmap heet hier "Dossiernummer")
  voorbeelden1.html, voorbeelden2.html   echte inventarisaties van twee opdrachtgevers (vertrouwelijk)
.werk/                werkmap van Claude, niet in git
  draai.sh            herkenning draaien op de echte inventarisaties → .werk/uit.json
  vergelijk.py        uit.json naast uit_v13.json: wat is per punt veranderd (python -I .werk/vergelijk.py berekening)
  lijst.sh            per echt dossier de Excel-bestanden en back-testing-namen → .werk/lijst.json
  shots.sh            schermafdrukken op 375 en 1280 px → .werk/shots/, plus rook.txt (consolefouten, te breed)
  maakecht.py         echte flow zonder demo: File-objecten alsof de map gekozen is (rekenmodel met
                      Comparison BTL, rapport-pdf) → .werk/echt_*.html; draai met Edge headless
  pdftest.sh          de pdf-lezer op pdf's van Word, Excel/pypdf, PDFium en Edge
```

## Opbouw van index.html

Van boven naar beneden:

1. **Blok TEAM** (`<script type="text/plain" id="team">`): het echte team, zodat collega's het in
   Kladblok kunnen aanpassen. Zie Team.
2. **`<style>`**: alle opmaak, ook het A4 en de zes pdf-ontwerpen. Kleuren en maten als variabelen in
   `:root`. Smalle schermen onder `@media (max-width:1100px)`, `760px` en `420px`.
3. **HTML**: de kop met de vier stappen en de vier schermen (`#s-dossier`, `#s-controle`,
   `#s-overzicht`, `#s-a4`), plus `#venster`, `#melding` en de verborgen bestandskiezers.
4. **`<script>`** met vooraan de vaste waarden `MODUS` (`"bestand"`), `MERK` (`"logo"`), `VERSIE`,
   `VERSIES`, `MERKNAAM` en `LOGO_D`. Daarna blokken met een kop `/* ===== … ===== */`:
   - **Instellingen**: `INSTELLINGEN`, het team inlezen (`leesTeam`), `SECTIES` en `PUNTEN`
     (de checklist en de herkenning).
   - **Lezers**: zip, xlsx (met celopmaak: percentage en datum), docx, pptx, pdf-tekst (`Pdf`,
     `PdfDoc`), Outlook .msg (CFB) en .eml, zonder libraries.
   - **Voorbeelddossiers** (`DEMO`): twee fictieve dossiers in de mapindeling van het sjabloon.
   - **Kern**: state `S`, inlezen, dossier herkennen, scoren, automatisch afvinken, tellingen,
     aandachtspunten en de map-check (`SJABLOON`, `mapCheck`).
   - **Voorbeeld** van een bestand: pdf, foto's, mail, Excel, Word, PowerPoint, zip.
   - **Nagemaakte voorbeelden** voor de demodossiers (`demoPapier`, op mapnaam, niet op exact pad).
   - **Schermen** en alle events (`koppel`).
   - **Rapport**: het A4, ontwerpen, paginering, afdrukken.
   - **Start**.

De constante `MODUS === "artifact"` (demo opent meteen in Controle, geen afdrukknop) en
`MERK === "neutraal"` (geen logo) zitten nog in de code, maar er wordt nu alleen de bestandsversie gebruikt.

## Testen

Er is geen testsuite. Zo controleer je een wijziging:

```bash
sh .werk/draai.sh     # herkenning op alle 37 echte dossiers uit voorbeelden/*.html → .werk/uit.json
python -I .werk/vergelijk.py [punt …]   # verschil met de vorige stand (.werk/uit_v13.json)
sh .werk/shots.sh     # schermafdrukken op 375 en 1280 px + rooktest → .werk/shots/ (rook.txt)
sh .werk/pdftest.sh   # pdf-lezer op pdf's van verschillende makers
```
- `shots.sh` maakt ook `map` (map kiezen), `dossierp` (portefeuille), `back` en `backrap` (back-testing
  in de demo-portefeuille). `rook.txt` moet overal `"f":[]` tonen. Te brede elementen op 375 px vind
  je met een iframe-pagina en `--allow-file-access-from-files` (lees `contentDocument` uit).
- De echte flow (geen demo, File-objecten) staat in `.werk/maakecht.py`: pad samengesteld, rekenmodel
  in `4.1 Werkmap\Julia` met DRAFT, verborgen tabblad Comparison BTL, back-testing en ondertekening in
  de pdf. Headless Edge toont de pdf zelf niet (grijs vlak); de sprong naar de pagina test je in Edge.
- V1.16 (met de server, na `maak_testomgeving.py`): `.werk/v116_port.py` (portefeuille via PowerShell, huurlijst;
  het deel met de hulp is sinds V1.18 vervallen), `.werk/v116_dash.py` (dashboard per rol), `.werk/v116_blad.py` (lange toelichting, foto's, pad),
  `.werk/v116_a4tel.py` (bladen per demo). Herkenning tegen V1.15: `.werk/vergelijk115.py` (basis `.werk/uit_v115.json`).
  Een enkel object moet zonder eigen toelichting op één pdf-blad passen (`.werk/pdf_maak_test.py`).
- V1.18: `python -I .werk/v118_test.py` maakt `.werk/v118_test.html` (alleen-lezen-venster: pad, animatie loopt en
  pauzeert, Gedaan vinkt af; portefeuille opent het plakvenster); draai met Edge headless `--dump-dom`, uitslag in
  `<pre id="uitslag">`. `maakshots.py` zet de startvensters uit (sessionStorage) en maakt ook `psanim1/3/4`.
- Rondjes met een ikoon: ikoon en rondje even of oneven samen (18/10, 24/12, 16/10), anders staat het een halve pixel
  scheef; tekens als ! en ✓ als svg (`svgUitroep`, `svgVink`), niet als tekst. Nameten: `sh .werk/v122_draai.sh`
  (DOM: dx/dy per soort rondje) en `python -I .werk/v122_pixel.py <3x-png>` (op het beeld; 3x-afdruk met
  `sh .werk/zoomshot.sh <scherm>`).
- V1.20: `sh .werk/v120_draai.sh` (stap voor stap in de demo met Enter doorlopen, stap klaar, pijlen, wisselen naar Lijst;
  uitslag OK/FOUT). `maakshots.py` zet de werkwijze op stap en maakt ook `stapbeslis`, `stapauto`, `stapklaar`,
  `stapeind`, `stapport` en `lijst`; met `SHOTS=a,b sh .werk/shots.sh` alleen die schermen.
- Pdf-tests in headless Edge hebben een ruime `--virtual-time-budget` nodig (200000), anders lijkt het
  alsof ze hangen.

- Beide scripts gebruiken de geïnstalleerde Edge headless. Headless Edge kan niet smaller dan ±500 px:
  de 375-schermafdruk gaat daarom via een iframe van 375 px breed.
- Bestaat `.werk` niet meer, maak de scripts dan opnieuw: de harnas laadt `index.html`, voegt een
  `<script>` toe dat de inventarisaties via `leesInventarisHtml` inleest, per dossier `laadUitInventaris`
  draait en per punt status en gekozen bestanden in een `<pre>` zet; `--dump-dom` haalt dat eruit.
- Na een wijziging in de herkenning: kijk of het aantal automatisch afgevinkte punten per punt niet
  onverwacht verandert, en kijk bij nieuwe automatische vinkjes of het gekozen bestand echt klopt.
- Loop daarna in Edge beide demo's door ("Voorbeeld enkel object" en "Voorbeeld portefeuille").

## Versiebeheer

Bij elke HTML die je oplevert:

1. Gewone wijziging: het laatste cijfer omhoog (1.3 → 1.4).
2. Pas in `index.html` aan: de commentaarregel helemaal bovenaan (`<!-- Checklist Tool V1.4 · dd-mm-jjjj -->`),
   `const VERSIE`, en zet een nieuw blok vooraan in `const VERSIES`
   (`{"versie": "1.4", "datum": "…", "punten": ["Eén regel per wijziging, kort en in gebruikerstaal."]}`).
3. De versie komt dan vanzelf in het (i)-venster en onderaan elke pdf-pagina. Sinds V1.14 staat hij bewust niet
   meer in `<title>` en niet naast de naam linksboven (wens van Ramon).
4. Zet in je antwoord "V1.4" met daaronder dezelfde wijzigingen als in `VERSIES`.

Werk op een nieuwe branch; commit en push alleen als Ramon erom vraagt.

## Team

- **Instellingen** (sinds V1.8, tandwiel in de kop, `toonInstellingen()`): het team aanpassen in de tool:
  initialen, naam, e-mail en de rollen (`ROLLEN`: taxateur, uitvoerend, secretariaat). Met de gekoppelde map
  staat het in `T:\Dossiers\2026\.checklists\instellingen.json` (`{ schema, bijgewerkt, door, team }`) en geldt
  het voor iedereen; `instLaad()` leest het bij elke `akkLaad()` en `teamToepassen()` vervangt de inhoud van
  `TEAM` (zelfde array, dus `teamMet`/`teamLid` werken gewoon). Is het bestand intussen door een ander opgeslagen
  (`bijgewerkt` anders dan bij het openen), dan weigert `instBewaar` en moet je opnieuw openen. Zonder map geldt
  het TEAM-blok; "Kopieer als TEAM-blok" zet het team in dat formaat op het klembord. `TEAM_BRON` zegt waar het
  team vandaan komt. Test: `.werk/inst_cdp.py` (met de lokale server, zie Akkoorden).
- **Instellingen als overzicht** (sinds V1.25): `toonInstellingen()` toont blok Jij (avatar, rollen via `rolTekst`, keuze
  Ik ben) en blok Beheer met tegels Team (`toonTeam()`, de oude teamlijst) en Handtekeningen (`toonHandtekeningen()`, alleen
  als `instMagBewaren()`); beide hebben `terugKnop` naar Instellingen. **Wisselen** van Ik ben (de knoppen bij de eerste
  keuze, `vraagWieBenJe`, en `toonWisselPersoon`) gaat via `wisselIk()`: `zetIk`, venster dicht, `naarThuis()` (taxateur/uitvoerend zonder
  dossier: beginscherm; secretariaat/beheerder of met open dossier: dashboard) en `toonWissel()` (kaartje "Je bent nu …",
  verdwijnt na 2,3 s; avatar in de kop licht op). `zetIk` zelf blijft stil (tests). Test: `.werk/v125_test.py` (met de server).
- **Wisselen is bewust een omweg** (sinds V1.26, wens van Ramon): er is geen keuzelijst Ik ben meer (niet in het dashboard,
  het overzicht of Instellingen). In Instellingen › Jij staat het linkje "Werkt iemand anders op deze pc?" (`#instWissel`) →
  `toonWisselPersoon()`: team als knoppen (`wieKnoppen("data-wiekeus", AKK.ik)`, jijzelf niet), eerst aanwijzen, dan de knop
  "Ja, ik ben …"; ook "log uit". Zonder Ik ben: knop "Kies wie je bent" → `vraagWieBenJe(true)`. Test: `.werk/v126_test.py`.
- **Ingelogd** (sinds V1.9): "Ik ben" (`AKK.ik`, localStorage `checklisttool:ik`, alleen te wisselen in Instellingen) is wie de tool gebruikt. Een nieuw dossier krijgt dat als Checklist ingevuld door (`analyseer`,
  niet bij de voorbeelddossiers); bij wisselen gaat het veld mee als het leeg was of de vorige persoon had. In de kop
  wordt het tandwiel een rondje met de initialen (`ikKnop()`); onder het veld staat `ikHint()`.
- **Rollen en wat je ziet** (sinds V1.10, blok "wie ben je" vóór "één checklist bekijken"): `ikRol()` kiest uit de
  rollen van "Ik ben": `beheerder` > `uitvoerend` > `taxateur` > `secretariaat`. Het overzicht staat achter het tabblad
  Dashboard (zie Kop); het beginscherm is voor iedereen hetzelfde, met in `#akkPaneel` alleen `akkStartRegel()`: één regel
  als er iets op jou wacht of terugkomt (of koppel / geef toegang). In het overzicht ziet de invuller "Terug naar
  jou: niet akkoord" (`terugNaarMij`) en zijn eigen lopende checklists (`vanMij`).
- **Kop** (sinds V1.26, `tekenKopTabs()`): naast het logo twee tabbladen (`#koptabs`): Dashboard (met teller van wat op jou
  wacht, `data-actie="kopdash"` → `naarDashboard`) en de checklist ("Checklist 10482", of "Nieuwe checklist",
  `data-actie="kopcl"`). `inChecklist()` (dossier open, of map kiezen) zet `body.inchecklist`: alleen dan staan de stappen 1-4
  en Opnieuw beginnen in de kop. `opDashboard()` bepaalt welk tabblad aan staat. Het logo gaat buiten een checklist naar het
  dashboard. Op de telefoon (≤560 px) geen stappen in de kop, de tabbladen kort. Rechts: opnieuw beginnen, uitleg, Ik ben.
  Ikonen in de kop zijn 16 px in een rondje van 32 en de lijn onder de kop is een `box-shadow` (anders een halve pixel scheef).
- **Dashboard per rol** (sinds V1.16, blok vóór "één checklist bekijken"): het tabblad Dashboard opent het scherm
  `#s-dashboard` (`naarDashboard()`, `tekenDashboard()`, ook zonder geladen dossier). Per `ikRol()`: taxateur = Te
  checken, Jij gaf niet akkoord, Onlangs door jou akkoord; secretariaat = Te checken (factuur en laatste check), Klaar
  om af te ronden (knop Rond af, `data-dbrondaf`), Ligt nog bij de taxateur, Onlangs afgerond; uitvoerend = Terug naar
  jou, Ligt bij een ander (Herinner na `DB_OUD` = 3 dagen), Akkoord wordt afgerond; beheerder = `akkDashboard()` plus
  alles. Bouwstenen `dbRij`, `dbGroep`, `dbTegel`, `wachtTekst`; `dashboardHtml()` geeft de inhoud als tekst. Het
  secretariaat gaat bij de start één keer naar zijn dashboard (`UI.dashGehad`); de uitvoerende ziet het beginscherm. Test:
  `.werk/v116_dash.py`.
- **Beginscherm van de taxateur** (sinds V1.19): `beginIsDashboard()` (map gekoppeld, toegang, Ik ben, `ikRol()` taxateur)
  → `tekenDossier` toont `beginDashboard()`: `dashboardHtml()` met onderaan `#beginZelf` (Zelf een checklist starten:
  `keuzeTegels()` en `demoRegel()`). `UI.beginDash` zegt of dat zo is; `akkTekenPaneel()` tekent het opnieuw als de stand
  verandert (`akkTekenPaneel(true)` vanuit `tekenDossier`, anders een lus). De knop rechtsboven (`naarDashboard`) en
  Nieuwe checklist (`dbnieuw`, scrolt naar `#beginZelf`) gaan zonder open dossier naar dit beginscherm. Zonder toegang of
  Ik ben: het gewone beginscherm. Test: `.werk/v119_test.py` (met de server).
  Bij het openen: `vraagToegangBijStart()` (na `akkHerstel`) toont meteen een venster "Geef de tool toegang" (of
  "Koppel de map" zonder onthouden map), daarna `vraagWieBenJe()`. "Later" geldt voor de sessie
  (`checklisttool:toegangLater`). `akkVraagBijKlik` blijft als vangnet, maar niet voor klikken in een venster.
  Test: `.werk/v114_test.py` (na `e2e.py`).
  De **beheerder** (rol `beheerder`, nu RSC) krijgt `akkDashboard()` (tellers per fase, "Ligt bij" per persoon) en
  alle lopende checklists, kan herinneren (`akkHerinner`, mailto) en weghalen (`akkVerwijder`, naar
  `.checklistserwijderd`, er gaat niets echt weg). Heeft het team een beheerder, dan kan alleen die het team
  opslaan (`instMagBewaren`); anderen zien de velden uitgeschakeld. Het is vertrouwen, geen beveiliging: iedereen
  kan "Ik ben" kiezen en de map zelf openen.
- In het blok **TEAM** bovenaan `index.html`: één regel per persoon, `Initialen | Rol | Naam | E-mail` (e-mail mag weg).
  Rollen: `taxateur` (1e of 2e taxateur, paraaf dossiercheck), `uitvoerend` (Checklist ingevuld door),
  `secretariaat` (paraaf factuur). Meer rollen met een komma. Regels die met `#` beginnen tellen niet.
- Zegt Ramon dat hij dat blok in zijn eigen bestand heeft gewijzigd, neem de regels dan over in
  `index.html`; anders gaan ze bij de volgende versie verloren.
- Initialen zijn de sleutel (hoofdletters maken niet uit; bij dubbele telt de eerste regel). Afwijkend:
  RSC (Ramon Coppens), JeL (Jesse Luimes) en JuL (Julia Leemans).
- Taxateurs staan in de volgorde waarin je klikt (1e, 2e). De paraaf bij de dossiercheck stelt de
  invuller voor als die taxateur is, anders de 1e taxateur.
- Wie er niet in staat, kan in de tool in het open veld naast de knoppen worden getypt.

## Hoe de tool werkt

**Schermen**: Dossier → Controle → Overzicht → PDF.
- *Dossier*: eerst enkel object of portefeuille (`startTegels`, met `illustratie()`), dan de map kiezen
  (`mapKiezen`; `showDirectoryPicker`, anders `webkitdirectory`), slepen, een inventarisatie laden of
  paden plakken. Daarna links de dossiergegevens en rechts `zijPaneel()`: wat er gelezen is, hoeveel
  al is afgevinkt, het pad en de knop Start de controle. Onder 1100 px staat het paneel bovenaan en
  zit de knop in de voetbalk (`.voetbalk.smal`). Projectnaam staat alleen bij een portefeuille (sinds V1.21, zoals in
  de Excel-checklists: "Projectnaam (klant indien opdrachtgever bank)"); bij een enkel object niet in het formulier,
  op het blad of in de pdf.
- *Indeling van de schijf* (sinds V1.23, `mapIndeling()`, `padVanDossier()`): `<jaar>\<opdrachtgever>\<dossiernummer>` is
  een enkel object, `<jaar>\<opdrachtgever>\<naam>` een portefeuille met die naam, een map daarin (geen dossiernummer) een
  subportefeuille; een dossiernummer in een portefeuillemap is één object. Het pad beslist het soort (`herkenType`, `S.indeling`),
  behalve als een "dossiernummer" zelf objectmappen bevat. Op alle 37 echte dossiers gelijk aan de oude herkenning. Het
  pad komt uit `S.bron.root`, `S.relPad` (gekoppelde map) of een zelf ingevuld pad; bij een gewone gekozen map weet de
  browser alleen de mapnaam. `d.projectnaam` heet in het formulier, op het blad en in de pdf **Portefeuille**,
  `d.subportefeuille` **Subportefeuille**; `portNaam()` geeft "Portefeuille › Sub" (met " - " in pdf-naam en `akkId`, zodat
  twee subportefeuilles elkaar niet overschrijven). `analyseer` onthoudt in `S.autoVeld` wat hij zelf invulde: dat mag
  een latere ronde (na `akkPadUitMap`) verbeteren, wat de gebruiker typte niet. Test: `.werk/v123_test.py` (uitslag in
  `<pre id="uitslag">`, zoals v118).
- *Pad*: de browser geeft bij een gekozen map alleen de mapnaam. Daarom stelt `afgeleidPad()` het pad
  samen: `T:\Archief\<jaar>\<opdrachtgever>\<mapnaam>` (jaar en opdrachtgever uit het pad, anders uit de
  factuurnaam `INV… - jjjj-mm-dd - <opdrachtgever> - <project>`). Bij een inventarisatie of plaklijst is
  het pad bekend. Aanpassen kan bij Pad (`padRij`, `S.dossier.padHand`); leeg = weer automatisch.
- *Controle*: per punt de gevonden bestanden met een voorbeeld. Enter = Dit klopt, N = n.v.t., O =
  ontbreekt, pijlen = vorig/volgend punt of ander bestand. De knoppen staan sinds V1.20 in de beslisbalk onderaan
  (`#beslis`, `tekenBeslis`): toelichting, N.v.t., Ontbreekt en de groene knop **Dit klopt** (`.bk-ok`). Op 760 px
  plakt de balk onderaan het scherm. De lijst links (`.rail`) staat tegen de rand, panelen hebben `--r-werk` (10 px).
- **Werkwijze** (sinds V1.20, `UI.werkwijze`, localStorage `checklisttool:werkwijze`, standaard `stap`; knop
  `werkwijzeKnop()` rechtsboven bij het punt, `zetWerkwijze`):
  - *Stap voor stap* (`.controle.stapmodus`): geen rail en (sinds V1.22) geen tweede balk onder de kop. Linksboven bij
    het punt `#stapKop` (`tekenStapBalk`): de stappenkiezer "Stap 3 van 8 · Objectinformatie" met een menu (`.stapkiezer`,
    `data-actie="stapmenu"`, `sluitStapMenu`; op de telefoon "3/8") en een smalle voortgang per stap (`.sbseg`, licht =
    automatisch, donker = bevestigd). `sectieStand`: klaar = alles besloten én door jou bevestigd. In de kop staat bij
    Controle "stap 3 van 8" (`stapRegel`). Daaronder de punten van de stap als knopjes (`stapChips`). Na een besluit gaat `verder()` naar het volgende punt in volgorde, ook als het al
    automatisch is afgevinkt: dat staat als voorstel ("Voorstel: klopt dit?") en Dit klopt bevestigt het (`auto` uit).
    `nogTeDoen()`/`eersteOpen()` tellen automatische punten in deze werkwijze als nog te doen. Na het laatste punt van
    een stap: `toonStapKlaar` (`UI.stapKlaar`, `.klaarstand`, `tekenStapKlaar`) met de besluiten van de stap en
    Volgende stap (`volgendeStap`, Enter of →); na Checks naar het overzicht. Enter op een punt dat je zelf al besliste
    verandert niets en gaat door.
  - *Lijst*: zoals voor V1.20: de rail links, na een besluit naar het volgende open punt (`volgendeOpen`).
- *Overzicht*: alle punten op een rij, en "Viel op in de map": tijdelijke bestanden, te lange paden
  en de map-check tegen het sjabloon.
- *Akkoord* (stap 4, sinds V1.10; heette PDF): "Stuur ter akkoord" en "Bekijk de pdf zoals hij wordt"
  (`akkPdfVoorbeeld`). Zijn beide akkoorden binnen, dan maakt `akkRondAf()` zelf de pdf (`maakChecklistPdf`) met
  een voortgangsvenster (PDF maken → Dossiermap zoeken → Opslaan in het dossier → Naar afgerond), zet hem in
  `06. Checklist` van het dossier (`dossierMapVan` via `relPad`, `checklistSubmap`) en verplaatst de checklist naar
  afgerond. Lukt schrijven niet, dan Download de pdf en blijft de checklist "klaar" (later opnieuw met "Maak de pdf
  en rond af"). Zelf afdrukken en de andere ontwerpen staan onder Geavanceerd. Zonder akkoordmap blijft Maak PDF.

**Inlezen** (zodat grote mappen op `T:\` snel blijven):
1. `leesMap()` leest alleen namen, met voortgangsbalk en Stoppen (`STOP.aan`).
2. `vulDetails()` haalt datum en grootte op, alleen van bestanden die bij een punt gevonden zijn.
3. `haalFile()` opent een bestand pas als het voorbeeld getoond wordt.
4. Foto's (sinds V1.16): `toonFotos` zet alleen vakjes met "Bekijk" neer; `laadFoto(fig)` leest één foto bij een klik,
   "Toon de foto's" de eerste 30 (`VB.fotos`).
5. **Portefeuille** (sinds V1.16): niet via de browser maar met PowerShell (`leesViaPowerShell` → `toonPsLijst`:
   kopiëren en plakken, knop "Lees via de browser" als uitweg; sinds V1.18 zonder hulp). De
   lijst gaat in als bron `inventaris` mét de map-handle (`UI.psHandle`), zodat `heeftInhoud` en
   `haalFile` een bestand lui openen via de padstukken. Test: `.werk/v116_port.py` (op de testportefeuille
   Woonfonds Noord, 12 objecten).

**Inventarisatie** (`leesInventarisHtml`): een .html van het inventarisatiescript. Het script maakt nu
alleen de "Mapstructuur" (boom van `details.boom`, per bestand een `<li>`, slotje `stip s-slot` =
alleen-lezen, geen datum per bestand); dat leest `leesInventarisBoom`. Een oude tabel "Alle bestanden"
werkt ook nog. Gaat de inventarisatie over een opdrachtgever (`T:\Archief\<jaar>\<opdrachtgever>`),
dan kies je eerst het dossier (`dossiersInInventaris`, `kiesUitInventaris`, `laadUitInventaris`).

**State** staat in `S`: `bron`, `bestanden` (`id` = relatief pad met `\`), `objecten` en
`objectenAlle` (portefeuille), `dossier` (gegevens voor de pdf), `punten[id]` (`status`
ok/nvt/mist/deels, `gekozen` per object, `toelichting`, `paraaf`, `auto`), `kand` (kandidaten per punt
en object), `type` en `keuze`. Voortgang wordt per dossier in `localStorage` bewaard
(`checklisttool:<soort>:<map>`), net als het gekozen ontwerp. Altijd in try/catch.

**Herkenning**: de punten staan in `PUNTEN`, het scoren in de kern.
- Namen worden genormaliseerd (`normTekst`): kleine letters, zonder accenten, leestekens als spatie,
  mapnummers als `03.` of `3.1` eraf.
- `zoek` per punt: `map` (+`mapW`, standaard 2), `moetMap`, `mapSterk` (+3), `naam` (+4), `zwak`
  (+1,5), `niet` (−6), `nietMap` (−2), `ext`, `extSterk` (+1,5), `roW` (alleen-lezen, alleen in de map).
  Bestanden in een map oud/old/archief/vervallen (`inOudeMap`): −4,5. `alleInMap`: alles in de map
  (ook Oud en submappen) wordt minstens getoond. `enigeKies`: één bestand in de map buiten Oud staat
  klaar. Bij de berekening gaat alleen-lezen voor, maar niet uit Oud. DRAFT staat bewust niet bij
  `niet` van de berekening: het rekenmodel heet vaak `11705-02 <adres> DRAFT.xlsm` (sinds V1.5). Een map
  `back-up` telt als Oud.
- Vanaf `TOON = 2,5` ziet de gebruiker het bestand, vanaf `KIES = 4` staat het klaar (`voorgekozen`).
  Met `voorkeurAlleenLezen` (berekening) staat een bestand op alleen-lezen voor de rest.
  `isZeker()` bepaalt of `autoAfvinken()` het punt zelf afvinkt. Nooit automatisch: `nooitAuto`
  (ondertekend rapport, onderbouwing markthuur, back-testing) en parafen; n.v.t. via `nvtAls` mag wel.
- `eenLijst` (huur, sinds V1.16): bij een portefeuille telt een algemene huurlijst buiten de objectmappen voor elk
  object, als de naam op een lijst lijkt (`lijktHuurlijst`: huurlijst, huuroverzicht, rent roll …, niet met het nummer
  van een ander object). `controleerEenLijst()` (na `laadDossier`) leest de lijst (`tekstVanBestand`: Excel, pdf,
  Word) en kijkt per object of straat + huisnummer erin staat (`adresIn`); dat staat in `S.eenLijst`. Adres erin:
  lijst klaar en zeker; adres niet gevonden: object blijft open. Een eigen huurcontract in de objectmap gaat voor.
- `ookVan` (back-testing): `leenKandidaten()` zet het bestand dat bij die punten klaarstaat bovenaan
  (het rekenmodel van Berekening, het definitieve rapport van Getekend rapport), met een label. Geleende
  bestanden maken een punt niet "van toepassing" (`voorstel`).
- `tabbladen` mag een lijst zijn: de eerste soort gaat voor (`tabRaak`). Back-testing opent zo het
  tabblad Comparison (COM, BTL, resi …), ook als het verborgen is. Met `alleenTabbladen` (sinds V1.17, back-testing)
  staan alleen de tabbladen met comparison of vergelijk in de naam als knop; zonder treffer alle. Toont alle ingevulde cellen
  (lege rijen en kolommen weg, percentages en datums via de celopmaak, `stijlen()`).
- `pdfZoek: { re, label, pagina }`: de tool leest de tekst van de pdf (`Pdf.zoek`) en toont per pagina
  een treffer; de pdf opent op die pagina (`#page=N`, `naarPdfPagina`). `re` gaat over de tekst zonder
  spaties en leestekens (`backtest` vindt ook "Back- testing"). Treffers in de inhoudsopgave (puntjes)
  krijgen "inhoud" en gaan niet als eerste open; `pagina: "laatste"` voor de ondertekening.
- Bestanden met "sjabloon" in de naam tellen nooit als zeker. "Onderbouwing referenties sjabloon.docx"
  staat standaard in elke map en telt helemaal niet mee.
- Andere velden: `scope` (`"dossier"` of `"object"`), `paraaf`, `auto` (padlengte, alleenlezen,
  bestandsnaam), `nvtAls(d)` met `voorwaarde` (type taxatie, high risk), `welke`, `tabbladen`, `fotos`.

**Dossiermappen volgens het sjabloon** (`voorbeelden\Voorbeeld map …`, en `SJABLOON` in de code):

Enkel object: `T:\Archief\<jaar>\<opdrachtgever>\<dossiernummer>`
```
01. Opdracht
02. Correspondentie
03. Object Informatie\3.1 Inspectie Formulier & Foto's · 3.2 Kadaster · 3.3 Bestemming ·
    3.4 Plattegronden - Meetstaten · 3.5 Huurgegevens · 3.6 Eigenaarslasten en Onderhoud ·
    3.7 ESG en Milieu · 3.8 Marktverhaal & Referenties · 3.9 Diversen
04. Berekening\4.1 Werkmap (\Oud) · 4.2 Concept · 4.3 Definitief
05. Rapport\5.1 Werkmap (\Oud) · 5.2 Concept · 5.3 Definitief
06. Checklist\Akkoord mails
```
Portefeuille: `T:\Archief\<jaar>\<opdrachtgever>\<projectnaam>`
```
01. Algemeen Secretariaat · 02. Correspondentie · 03. Algemene Informatie
04. Berekeningen\4.1 Werkmap · 4.2 Concept · 4.3 Definitief
05. Rapporten\5.1 Werkmap · 5.2 Concept · 5.3 Definitief
06. Checklist\Akkoord mails
<dossiernummer per object>\1. Inspectie Formulier & Foto's … 9. Diversen
```
- Een objectmap begint met 5 cijfers, eventueel met versie en adres: `12539`, `12539-01`,
  `12539 Radarweg 256`, `09768 - Albert Cuypstraat 210-H` (`objMapInfo`). Berekeningen en rapporten
  van een portefeuille staan algemeen en horen bij een object via het nummer in de naam (`12539-01 …`).
- Bestandsnamen beginnen vaak met dossiernummer en versie (`12110-02 …`). Een pad mag hoogstens 230
  tekens zijn.
- **In de praktijk** bestaan ook oudere indelingen naast elkaar (`05. Berekening`, `06. Rapport`,
  `09.0 Berekening`, `01.2 Werkmap Berekeningen`, `02.0 Correspondentie Object`, akkoordmails in
  `02. Correspondentie\Akkoord`, `01. Opdracht\Akkoord taxateurs`). De herkenning moet daar ook mee
  werken; de map-check meldt dan alleen dat de indeling afwijkt. De definitieve rekenmodel-Excel staat
  in de praktijk meestal op alleen-lezen in `4.1 Werkmap`.

**Alleen-lezen zetten** (sinds V1.6; zelf in Verkenner sinds V1.18): de browser mag geen bestandskenmerken wijzigen,
ziet bij een gekozen map niet wat alleen-lezen is en kan Verkenner niet openen. `psKaart()` toont bij het punt een balk
(`psMeterHtml`: hoeveel al op alleen-lezen, bekend bij een inventarisatie of PowerShell-lijst) en de knop "Open de map
met berekeningen". `toonPsAlleenLezen()` zet het pad van de map met de rekenmodellen op het klembord (`volPad`, per map
een knop Kopieer) en speelt een animatie af (`vkAnimatieHtml`, `vkSpeel`, stappen in `VK_STAPPEN`, de beweging in CSS
onder `.vk[data-stap]`): Win+E, Ctrl+L/Ctrl+V/Enter, Ctrl+klik op de .xlsm, Eigenschappen, Alleen-lezen › OK. Klik op een
stap = pauze; `prefers-reduced-motion` speelt niet af. Daaronder de rekenmodellen met vinkjes (wat nog niet alleen-lezen
is, Oud alleen als er niets anders is). "Gedaan: zet op In orde" zet `ro` op de aangevinkte bestanden en vinkt het punt af
(`psPuntInOrde`): vertrouwen, de browser kan het niet nakijken.
De hulp (V1.16-V1.17: PowerShell via een eigen protocol `checklisttool:` en de registry) en de PowerShell-opdracht voor
alleen-lezen (`psAlleenLezen`, `psStap2`) zijn in V1.18 weggehaald op verzoek van Ramon: niets op de pc installeren.

**Akkoorden** (sinds V1.7, blok `/* ===== Akkoorden … */` vóór het A4-blok): de checklist gaat ter akkoord
in de gedeelde map `T:\Dossiers\2026\.checklists` (jaar voorlopig vast: `AKK_JAAR`). Iedereen kiest één keer
de jaarmap `T:\Dossiers\2026` (standaard sinds V1.12: daarin `.checklists` en daarin zoekt de dossierlijst). `T:\Dossiers`
of `.checklists` zelf werkt ook (`akkMap()`, `akkIsJaar()`, `akkIsChecklists()`); met alleen `.checklists` kan de browser
niet hoger kijken, dus vraagt de dossierkiezer om de jaarmap. `S.relPad` begint altijd bij `T:\Dossiers` (met het jaar
vooraan), ook als de jaarmap gekoppeld is; `dossierMapVan` slaat het jaar dan over. Test: `.werk/v112_test.py` en
`.werk/e2e_jaar.py` (e2e met de jaarmap). De browser kan Verkenner niet op een vast pad laten openen (`startIn` neemt
alleen een map-handle). De map-handle staat in
IndexedDB (`akkGeheugen`), per sessie vraagt de browser "toestaan" (`akkToegang`). Indeling:
- `data\<id>.json`: de checklist (`soort: "checklisttool"`, `id` = dossiernummer-versie of projectnaam, `ronde`,
  `vraag` = [{pid check1, rol 1e taxateur, ini}, {pid factuur, rol secretariaat, ini}], dossiergegevens, telling,
  punten met bewijs, `pdfNaam`, en `blad`: het A4 zoals het ter akkoord ging, met `.rakkvak[data-pid]`).
- `akkoord\<id> · <rol> · <ini> · <dd-mm-jjjj hh.mm>.json`: één bestand per akkoord (`akkoord` true/false,
  `opmerking`, `tijd`, `ronde`). Er komt alleen iets bij; zo overschrijven twee mensen elkaar nooit. Akkoorden
  van een eerdere ronde tellen niet (`akkLaad` filtert op ronde).
- `afgerond\`: hierheen verhuist de checklist met "Zet in afgerond" (`akkAfronden`: kopie + verwijderen).
Stand per checklist: `akkStand()` (wacht / nee / klaar / afgerond). "Ik ben" (`AKK.ik`, localStorage
`checklisttool:ik`) bepaalt wat op jou wacht; alleen de gevraagde persoon kan voor die rol akkoord geven
(vertrouwen, zoals een paraaf; op de schijf is de eigenaar van elk akkoordbestand te zien).
Schermen: lijst op het beginscherm (`#akkPaneel`, `akkPaneel()`) en achter het tabblad Dashboard (sinds V1.26; eerder `#knopAkkoorden`,
teller); `akkOpen()` toont het blad (`akkVulBlad`) met Akkoord / Niet akkoord (opmerking verplicht);
`toonTerAkkoord()` (knop bij Overzicht en in de PDF-studio) kiest 1e taxateur, secretariaat en invuller,
`akkStuur()` schrijft het bestand en `akkGestuurd()` opent een mailto. Op het blad van het geopende dossier
(`A4.akkoord = akkVoorBlad()`, uit `S.terAkkoord`, dat met het dossier in localStorage staat) komt bij de checks
één vak (`akkBlokHtml`); bovenaan telt "ter akkoord" niet als open. De pdf maakt nog steeds Afdrukken
(`akkPrint` voor een opgeslagen blad); de tool zegt waar hij hoort (06. Checklist).
Testen: OPFS werkt niet op file://. Start `python -I -m http.server 8765 --bind 127.0.0.1` in de map checklist (sinds V1.10) en draai
`python -I .werk/akk_cdp.py` (hele keten, ook niet akkoord en ronde 2) en `.werk/akk_shots_cdp.py`
(schermafdrukken); beide via `.werk/cdp.py` (Edge via het DevTools-protocol). Zet de server daarna uit.
Nog niet getest: een echte netwerkmap op T: (kiezen, toestaan, schrijven, eigenaar van het bestand).

**Dossier uit de lijst en onthouden** (sinds V1.11, blok "dossier kiezen uit T:\Dossiers" vóór `akkPadUitMap`):
- Met de gekoppelde map toont "Kies de dossiermap" `dossierKiezerHtml()`: een zoekvak over alle mappen
  `<jaar>\<opdrachtgever>\<dossier>` (`dossierIndex()`, alleen mapnamen, `PARALLEL` = 16 opdrachtgevers tegelijk, in
  `UI.dosIndex`; "vernieuw" leest opnieuw). Sinds V1.15 onthouden: de lijst met handles staat in IndexedDB (sleutel
  `dosindex`, met de root-handle; `dosCacheLaad` controleert `isSameEntry`). `akkLaad()` roept `dossierIndexVooraf()`
  aan: onthouden lijst klaarzetten en één keer per sessie op de achtergrond bijwerken, dus niet pas bij "Kies".
  `vulDossierLijst` wacht nooit op het lezen; `dosLijstTekenen()` toont de onthouden lijst of wat al gelezen is
  (`UI.dosDeel`), met `#dosStatus` (lezen… / bijwerken… / bijgewerkt …). `akkGeheugen` sluit de database na elke
  transactie (anders bleef hij bezet). Test: `.werk/v115_test.py` (trage schijf nagebootst). Laatst geopend staat bovenaan (`checklisttool:recent`,
  `recentBewaar(S.relPad)`). Enter opent het eerste resultaat. Verkenner ("Andere map kiezen") opent met `startIn: AKK.root`.
  Zoeken gaat op map- en opdrachtgevernaam, niet op inhoud.
- Toestemming: de map-handle staat in IndexedDB, maar de browser vraagt per sessie opnieuw. `akkVraagBijKlik()` vraagt
  het bij de eerste klik of toets op de pagina (niet op knoppen die zelf een browservenster openen: kiesmap, kiesinv,
  akkkoppel, plakpaden, select, bestandkiezer). `akkToegang()` vraagt nooit dubbel (`AKK.vraagt`).
- Wie ben je: `vraagWieBenJe()` na `akkHerstel()` bij de eerste start (team als knoppen per rol; "Later" geldt voor de
  sessie). `zetIk(ini)` is de enige plek die "Ik ben" wijzigt. `navigator.storage.persist()` bij de start.
- Getest: Edge bewaart localStorage en IndexedDB op file:// over herstarts en tussen bestanden. Wist Edge bij sluiten de
  sitegegevens (instelling of beleid), dan is alles weg; daar kan de tool niets aan doen.
- Let op namen: `mappenIn(bestanden)` bestaat al (map-check); de lijst gebruikt `submappenVan(map)`. Test: `.werk/v111_test.py`.

**Pad plakken** (sinds V1.13, blok "pad plakken" vóór `verwerkDrop`): op de kaart "Kies de dossiermap" staat
`padInvoerHtml()` (ook een pad in het zoekvak van de dossierlijst werkt: Enter). `openPad()`: staat het pad in de
gekoppelde map (`handleUitPad`, via `relPadUitPad` + `dossierMapVan`), dan gewoon `leesEnLaad` met de handle. Anders
`toonPsLijst()`: een PowerShell-opdracht (`psLijst`) die alle bestanden met alleen-lezen, datum en grootte op het
klembord zet (`# Checklist Tool lijst<tab>pad<tab>tijd`, dan `R|-<tab>datum<tab>grootte<tab>relatief pad`); plakken in
het vak leest meteen in (`leesPsLijst`, `laadPsTekst`, bron `soort: "inventaris"`, opdrachtgever → dossier kiezen).
PowerShell 5 kan paden boven 260 tekens niet lezen (ook niet met `\\?\` of .NET); zulke mappen komen als `!`-regel in
de lijst en de tool toont ze (`toonOvergeslagen`). "Lijst met paden" leest de PowerShell-lijst ook.
**Koppelen**: koos iemand de schijf `T:\` (heet in de browser `\`) of `T:\Dossiers`, dan gaat `akkNormaliseer()` naar
`Dossiers\2026`; een eerder onthouden verkeerde map zet `akkRootNaarJaar()` om zodra er toegang is. `akkMap(true)` maakt
`.checklists` alleen aan in de jaarmap of in `Dossiers`. Test: `.werk/v113_test.py` (draait de PowerShell-opdracht echt
op de testomgeving, naar `.werk/pslijst.txt` in plaats van het klembord).

**Pad en dossiermap** (sinds V1.10): het pad is `T:\Dossiers\<jaar>\<opdrachtgever>\<map>`. Kies je de dossiermap
binnen de gekoppelde Dossiers-map, dan berekent `akkPadUitMap()` met `AKK.root.resolve(handle)` het exacte pad
(`S.relPad`); dat gaat mee in de checklist (`relPad`), zodat de tool het dossier na het tweede akkoord terugvindt.

**Eigen pdf** (`PdfPen`, `maakChecklistPdf`, blok vóór de Akkoorden): een pdf zonder printdialoog, in de stijl van
Formulier: Helvetica (WinAnsi, breedtes in `PDF_BREEDTE`), vectorvinkjes, het logo uit `LOGO_D`, per akkoord (sinds V1.26
zonder vak, keuze van Ramon uit drie varianten): "Akkoord · naam" en tijd links, de handtekening rechts; geen rand, gele
balk of bestandsnaam (`pdfAkkVak`; op het blad `akkBlokHtml`, in het venster Handtekeningen `htVakHtml`). Enkel object past op één blad (marges `L 13, R 197, ONDER 282`);
een portefeuille krijgt een bijlage per object. Bekijken: `.werk/pdf_maak_test.py` en
`powershell.exe -File .werk/pdf_naar_png.ps1 -Pdf … -Uit …` (Windows-pdf-weergave naar png).

**Testomgeving** (`testomgeving\Dossiers\2026`, in `.gitignore`, alles fictief): gemaakt door
`python -I .werk/maak_testomgeving.py` uit de demo-bestandslijsten (`.werk/demo.json`), met echte pdf's (rapport met
Back-testing en Ondertekening), rekenmodellen (.xlsm met verborgen Comparison), docx, eml en foto's. Drie dossiers:
`Voorbeeldbank N.VD82` (enkel), `Voorbeeldbank N.V\Stadshaven Wonen B.V` (portefeuille) en
`Kade Beheer B.VV69` (DRAFT op alleen-lezen). Opnieuw draaien laat `.checklists` staan. In Edge: koppel
`testomgeving\Dossiers` als T:\Dossiers en kies daarin de dossiermap. Automatisch: server in de map checklist
(`python -I -m http.server 8765 --bind 127.0.0.1`), dan `python -I .werk/e2e.py` (hele keten als AP, MO, DC, KK,
JV en RSC, pdf's naar `.werk/pdf/e2e_*.pdf`) en `.werk/e2e_terugval.py` (laadvenster, map weg → download).
`akk_cdp.py` en `inst_cdp.py` gebruiken nu dezelfde server (`/.werk/…`).

**Handtekeningen** (sinds V1.24, blok "Handtekeningen" vóór het A4-blok): de beheerder koppelt in Instellingen ›
Handtekeningen beheren (`toonHandtekeningen`) een gescande png/jpg aan iemand uit het team; de bestandsnaam raadt de persoon
(`htRaadPersoon`: `daan_klaver_sign.png` → DK). `htVerwerk` maakt het papier doorzichtig, de inkt één kleur, snijdt de rand
eraf en verkleint (±300 px hoog). Per persoon `grootte` (mm), `dx`, `dy`, `dikte` (lijndikte, `htMetDikte`) en `kleur`.
Opslag: `.checklists\handtekeningen.json` (`{ schema, bijgewerkt, door, lijst: { INI: {...} } }`), nooit in `index.html`
(repo openbaar; de map `handtekeningen\` staat in `.gitignore`). `htLaad()` in `akkLaad`, `htBereid` zet ze klaar voor de pdf
(`HT.pdf`, FlateDecode + SMask via `PdfPen.beeld`). In de pdf: in het akkoordvak bij Akkoord (`pdfAkkVak`, kolom Akkoord 50%)
en bij Ingevuld door in de gegevens (twee kolommen, max `HT_CEL` mm hoog), zodat een enkel object op één blad blijft.
Niet bij Niet akkoord of Akkoord gevraagd. TA's = secretariaat. Test: `.werk/v124_test.py` (echte plaatjes, pdf's, proef,
venster op 1280/375) en `.werk/v124_map.py` (opslaan en teruglezen, met de server).
**Map handtekeningen** (sinds V1.26, `htUitMap`, `HT_MAP`): scans in `.checklists\handtekeningen` koppelt de tool bij het laden
(`htLaad`, hoogstens eens per minuut; `htLaad(true)` bij het venster) op bestandsnaam aan een persoon. Bekend = zelfde `bron`
én `bronTijd` in de lijst. Een nieuwe scan houdt grootte, plek, dikte en kleur (`{ ...HT_STANDAARD, ...oud, ...verwerkt }`).
Niet te koppelen namen staan in `HT.losse` en als regel zonder persoon in het venster. Alleen wie `instMagBewaren()` schrijft
`handtekeningen.json` (met de `bijgewerkt`-controle); anderen gebruiken ze alleen in het geheugen. Test: `.werk/v126_test.py`.
**2027** (nog te doen): `AKK_JAAR` staat vast op 2026. Een gekoppelde map `2027` werkt grotendeels, maar teksten noemen 2026
en `instellingen.json` en `handtekeningen.json` moeten dan ook in `2027\.checklists` staan.

**Pdf-tekst** (`PdfDoc`): objecten uit de ruwe bytes, objectstreams, FlateDecode
(`DecompressionStream`), paginaboom, lettertypen met ToUnicode of codering, formulieren (`Do`).
Een verschuiving telt alleen als spatie als de pagina zelf weinig echte spaties heeft. Beveiligde pdf's
(`/Encrypt`) en gescande pagina's leveren geen tekst: dan zegt de tool "blader zelf".

**Beperkingen**: bij een map uit de browser kan `alleenlezen` niet (de browser ziet geen alleen-lezen),
en is het pad samengesteld (zie Pad); met een inventarisatie zijn beide exact.
Een lege map ziet de tool niet (alleen mappen met bestanden). `showDirectoryPicker` werkt niet in een
iframe. Microsoft Print to PDF maakt van tekst vormen: adviseer "Opslaan als PDF".

## PDF

- Het blad is in millimeters (`.a4`, `.a4in`, `.a4voet`) met `@page { size: A4; margin: 0 }`.
  `pagineer()` verdeelt de rijen over bladen met `overloopt()`. Enkel object past op één blad; een
  portefeuille krijgt een bijlage per object (matrix met legenda).
- Standaard het ontwerp Formulier (sleutel `checklisttool:ontwerp`, sinds V1.6). De andere staan in de
  studio onder "Geavanceerd" (`details.geavanceerd`), zodat niet iedereen zomaar wisselt.
- Nieuw in V1.6, volgens de Brand Guidelines en Power BI-richtlijnen (`voorbeelden/*.pdf` in de map
  bronbestand/checklist): Huisstijl (logo 25 mm, marge 12,5 mm, gele type highlight, navy-tinten),
  Kubus (gele kubusachtergrond `kubusBand()`, effen vlakken zodat afdrukken werkt, 4x4-raster
  `rRaster()`), Dashboard (navy balk, tegels met grote cijfers, kopjes in hoofdletters, #F8F7F5 vlakken)
  en Navy en teal (één secundaire accentkleur). Huisstijlregels: logo altijd vierkant (#FFE843/#C90C0F),
  geen tinten van geel, rood alleen als accent, één accentkleur per document.
- Tien ontwerpen in `SJABLONEN`, elk met een plaatje
  in `sjabloonPlaatje()` en CSS onder `.a4.sj-<id>`. Controleer bij een nieuw ontwerp met beide demo's
  dat niets overloopt.
- Bestandsnaam via `pdfNaam()`: `CL_<dossiernummer>_Checklist_<dd-mm-jjjj>`. De pdf hoort in
  `06. Checklist` van het dossier (`checklistMap()`).
- Vinkjes zijn SVG: aanwezig donker navy, n.v.t. lichtgrijs, deels oranje, ontbreekt rood. Onderaan
  alleen "Checklist Tool V… · pad" en het paginanummer.

## Stijl

- Savills-huisstijl met een rustige, Apple-achtige uitstraling, in dezelfde vormtaal als Bronbestand
  (sinds V1.4): navy `#25273A`, geel `#FFDF00`, crème `#EEE8E3`, witte kaarten (`--r-kaart` 18 px),
  koppen 700 en groot, kleine kapitalen als kicker (`.kicker`), knoppen `.k` (`.vol` navy, `.stil`
  grijs, `.spook`, `.cta` geel, `.groot`, pijl `svgPijl()`), stappen in de kop met nummer en een regel
  eronder (`stapRegel`). Illustraties zijn vlakke SVG met klassen `.il-*` op de kleuren `--illu-*`.
  Systeemlettertype. Gebruik de variabelen in `:root`.
- Knoppen zeggen wat er gebeurt ("Maak PDF", "Opnieuw beginnen"). Op de pdf: "aanwezig", "n.v.t.",
  "ontbreekt".
- Altijd bruikbaar op 375 px breed.

## Code-afspraken

- HTML met template strings en `innerHTML`; altijd `esc()` om tekst uit bestanden of invoer.
- Events via delegatie in `koppel()` met `data-`attributen (`data-actie`, `data-stap`, `data-keuze`,
  `data-sjabloon`, `data-invdossier`, …). Geen losse onclick's.
- Teken niet het hele scherm opnieuw terwijl iemand typt: werk bij in plaats van te vervangen, zoals
  `verversPersonen()`.
- Korte functies met Nederlandse namen, een regel uitleg boven een blok, geen nieuwe afhankelijkheden.
- Bij scripts die `index.html` aanpassen: let op backslashes (paden in de JS staan als `\\`).
  De Edit-tool is het veiligst.

## Werken met Ramon

- Hij test het bestand lokaal in Edge en geeft feedback in rijtjes. Pak alle punten op en zeg kort
  wat je hebt gedaan.
- Antwoord in het Nederlands, kort. Lever een nieuwe HTML altijd met versienummer en wijzigingen.
- Twijfel je over de herkenning of de mapindeling: kijk in `voorbeelden\` (sjabloon en echte
  inventarisaties) en in de Excel-checklists in `voorbeelden\…\06. Checklist\`.
