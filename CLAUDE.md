# Code Gangen – notities voor Claude Code

Een 3D-browsergame (three.js r128) die C# uitlegt: het gebouw ís het programma, elke regel code is een kamer. Gemaakt voor MBO Software Developer-studenten en bedoeld om als app in een NexEd-exercise te draaien. Eigenaar: Marten (docent softwareontwikkeling). Communiceer in het Nederlands; teksten in de game en commentaar in de code ook in het Nederlands.

## Structuur
- `app/index.html` – opmaak (CSS) en schermen. Laadt `./three.min.js` (three.js r128, onderdeel van de app; nooit van een CDN laden). Daarna `engine.js`.
- `app/fonts/` – JetBrains Mono en Space Grotesk als woff2 (latin, SIL OFL; licenties ernaast), via `@font-face` in index.html. Geen enkele externe referentie (geen Google Fonts, geen CDN).
- `app/engine.js` – de hele game in één IIFE, zonder build-stap. Secties:
  1. lexer + parser (C#-subset → AST) en `check()` (scopes en types, foutmeldingen met regelnummer)
  2. `ev()` waarden met C#-semantiek (int-deling, string-concat, `True`/`False` bij printen) en `trace()` voor de tussenstappen in de uitleg
  3. `Builder` + `place*()` – zet de AST om in een raster met kamers, deuren, schuifdeuren, lopende banden
  4. level laden (`normalize()` haalt de kopregels eruit) en foutscherm
  5. code-paneel (syntax highlighting, actieve regel, tellers, doorgestreepte overgeslagen regels)
  6. inventory, console (HUD), berichten; 6b. geluid (Web Audio, gesynthetiseerd)
  7. uitvoering als generator: `yield {wait: kamerId}` wacht tot de speler op het vlak komt, `yield {choose, value}` wacht op de goede deur
  8. three.js-scène; 9. speler, botsingen, lopende banden; 10. plattegrond; 11. NexEd-inleveren; 12. schermen en animatielus
- Er is geen `level.js`: de code komt per exercise uit de NexEd-instellingen. `app/config.schema.json` heeft één veld, `code` (verplicht). engine.js vraagt het bij het laden op met `nexed:config` (time-out 3 s).
  - Ingebed (`window.parent !== window`): leeg veld of geen antwoord → melding `#geencode` (geen invoer mogelijk); foute code → foutscherm `#loaderr`.
  - Los geopend → overlay `#codevraag`: **Speel de demo** (`fetch('./demo.cs')`; werkt niet via file://, dan een melding), tekstvak, of **Open .cs-bestand** (FileReader). `vraagCode()` controleert met `parse()`/`check()` en toont een fout met het regelnummer in het tekstvak (`meta.bronregel`).
- `app/demo.cs` – de demo voor een los geopende app; niet in de NexEd-zip.
- Titel, intro en uitleg staan als kopregels in de code: `// Titel:`, `// Intro:`, `// Uitleg:` (hoort bij de eerstvolgende coderegel). `normalize()` haalt ze eruit; de student ziet ze niet en de regelnummers tellen zonder ze.
- `voorbeelden/` – kant-en-klare levels als `.cs`, om in het code-veld te plakken. `README.md` – handleiding voor docenten.
- `tests/` – `speel_level.py` (automatische speler), `run_alles.py` (alle levels + verwachte uitkomst), `three-stub.js` (nep-three.js), `testlevels/` (`.cs`). De tests geven de code door via de testhaak `window.__testConfig` (alleen gelezen als de app niet ingebed is).
- `tools/maak_nexed_zip.py` – zip voor NexEd (zonder level; één app voor alle exercises).

## Testen
```
pip install playwright && playwright install chromium
python tests/run_alles.py            # snel, met nep-three.js (logica, paden, lekken)
python tests/run_alles.py --echt     # echte three.js + WebGL via SwiftShader
python tests/speel_level.py voorbeelden/4-for.cs --fout --echt --screenshot shot.png
```
- De speler loopt via `__game.tp` vak voor vak, respecteert schuifdeuren (richting, op slot) en conditiedeuren, en rijdt mee op banden.
- Lekcontrole: met alle deuren dicht mag geen gebied twee kamers bevatten.
- `window.__game` is een testhaak (posities, wachtende kamer, dump van de indeling). Laat die staan; de tests hebben hem nodig.
- Na wijzigingen in de indeling of uitvoering: altijd `run_alles.py` draaien. Na visuele wijzigingen ook `--echt` met een screenshot bekijken.

## Indeling (vaste afspraken, met Marten besproken)
- Raster van 2 m. Kamers 5 vakken hoog; gewone regels 5 breed met een regel-vlak van 3×3 in de looplijn. Een conditiekamer is in z'n geheel de regel (binnenkomen = vraag stellen).
- Het programma loopt naar het noorden (+y in het raster, −z in de wereld).
- Schuifdeur (`gate`) tussen kamers: `req` = id van de kamer ervoor; op slot tot die regel is uitgevoerd (in een loop: elke ronde opnieuw). Wie er voorbij is, kan niet terug.
- if zonder else: true linksboven (het blok), false rechtsboven + rechte lopende band langs het blok naar de volgende kamer.
- if-else: true linksboven, false rechtsboven; takken komen samen in de volgende kamer.
- for: init-kamer → conditie; true linksboven (body) → band links omlaag → update-kamer links van de conditie → schuifdeur terug de conditie in; false rechtsboven + rechte lopende band langs de body naar de volgende kamer.
- while: true = boven (body) → band links omlaag → terug de conditie in; false = rechts + band.
- Geen portalen/teleports (bewust afgeschaft); overslaan gaat via lopende banden.
- Een genest blok dat met losse uitgangen of banden eindigt, krijgt een lege `}`-kamer (junction). Het programma eindigt in "einde programma".
- `place*()` werkt met `pend = {entries: [x…], belts: [...]}`: de eerstvolgende kamer moet die ingangen omvatten en de banden aan de rechterkant ontvangen. Geneste blokken worden in een eigen `Builder` gebouwd en daarna verschoven (`merge`).
- Scherm: plattegrond, inventory en HUD-console links; code rechts; uitleg midden onder.

## NexEd (docs.nexed.com/ontwikkelen/apps)
Volledige beschrijving van de hand-in-API (protocol, `uploadType`s, `nexed:handin-ack`, voorbeeldcode) staat in `NEXED.md`. Lees die eerst bij werk aan het inleveren (sectie 11 van engine.js) of de sandbox.
- Zip met `index.html` in de root, relatieve paden, max. 5 MB / 1000 bestanden; elke upload is een nieuwe versie. Eén app voor alle levels; de code staat in de exercise.
- Sandbox: geen localStorage/cookies/IndexedDB, geen `alert()`, pop-ups of downloads. Pointer lock is onzeker → slepen en pijltjestoetsen moeten blijven werken.
- Instellingen via `nexed:config` (zie `config.schema.json`). Inleveren via `postMessage`: `nexed:handin-init` → `nexed:handin-config` (`canHandIn`, `uploadType`) → `nexed:handin` (`null` of `{text}`). Controleer `event.origin` tegen `(*.)app.nexed.com` en stuur daarna naar dat adres, niet naar `'*'`.
- three.js wordt altijd meegeleverd als `three.min.js`; nooit van een CDN laden (ook niet als fallback).

## Een nieuw soort statement toevoegen
parser (`simple()`/`statement()`) → `check()` → `exec()` of `runStmt()` (met `hit()` en een `message()`) → `placeStmt()` (kamer + schuifdeur) → highlighting in `highlightCode()` → voorbeeld in `voorbeelden/` + verwachting in `tests/run_alles.py` → README bijwerken.

## Wensen / volgende stappen
- `Console.ReadLine` via het consolevenster (invoer op de plek van de cursor).
- Willekeurige startwaarden per run; methodes; arrays; `switch`, `do…while`.
- engine.js opsplitsen in modules zodra het groeit (zonder build-stap voor NexEd, of met een simpele bundel naar één bestand).
- Touchbediening.
