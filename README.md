# Code Gangen – handleiding voor docenten

Code Gangen is een 3D-game in de browser. De student loopt door een gebouw dat een C#-programma is: elke regel code is een kamer. 

Een (stand-alone)demo is hier te vinden: https://martenschukkink.github.io/c-sharp-learning-game/

De game is ook als app te draaien in [NexEd](https://nexed.com/).
Je uploadt de app één keer naar NexEd en vult per exercise de C#-code in. De game bouwt de kamers zelf op uit de code.

## Wat zit er in deze map

```
app/                  ← dit is de NexEd-app (deze map upload je)
  index.html          scherm en opmaak
  engine.js           de game zelf (niet aanpassen)
  config.schema.json  het veld "C#-code" dat je per exercise invult
  demo.cs             de demo als je de game los opent (niet nodig in NexEd)
voorbeelden/          kant-en-klare levels als .cs-bestand
tests/                automatische tests (zie CLAUDE.md)
tools/                maak_nexed_zip.py: maakt een uploadklare zip
CLAUDE.md             technische notities, voor jezelf of voor Claude Code
NEXED.md              technische notities voor het integreren van de app in NexEd
README.md             deze handleiding
```

## Een level maken

Een level is gewone C#-code met een paar kopregels in commentaar. Schrijf het als `.cs`-bestand in je editor
(dan heb je C#-kleuren), of begin met een bestand uit `voorbeelden/`:

```csharp
// Titel: Variabelen declareren en wijzigen
int leeftijd = 16;
// Uitleg: Sam is jarig! Kijk hoe de oude waarde verdwijnt.
leeftijd = leeftijd + 1;
Console.WriteLine(leeftijd);
```

- `// Titel: …`: verschijnt op het startscherm.
- `// Intro: …` (optioneel): vervangt de introtekst op het startscherm.
- `// Uitleg: …` (optioneel): extra tekst bij de eerstvolgende coderegel, onder de uitleg die de game zelf geeft.
  Je hoeft dus geen regelnummers bij te houden. Meerdere `// Uitleg:`-regels achter elkaar worden één tekst.
- De student ziet de kopregels niet, en de regelnummers tellen zonder ze. Inspringen, witregels en gewoon commentaar
  (`//`) mogen ook.

Plak de hele code in het veld *C#-code* van de exercise (zie *In NexEd zetten*). Zit er een fout in, dan toont de
game welke regel en waarom.

Testen zonder NexEd: open `app/index.html` in je browser (dubbelklikken werkt). Je kiest dan zelf: **Speel de demo**
(`app/demo.cs`), plak of typ code in het tekstvak, of kies een bestand met **Open .cs-bestand**. Bij dubbelklikken
blokkeert de browser het automatisch inlezen van `demo.cs`; kies `demo.cs` dan via **Open .cs-bestand**, of start een
webserver in de map `app` (`python -m http.server`) en open `http://localhost:8000`.

## Welke C# werkt

| Onderdeel | Voorbeeld |
|---|---|
| Declaraties (`int`, `double`, `bool`, `string`) | `int x = 5;` `string naam = "Sam";` |
| Toekenningen | `x = x + 1;` `x += 3;` `x++;` `x--;` |
| Rekenen | `+ - * / %` (int / int geeft een geheel getal, de rest valt weg, net als in C#) |
| Vergelijken | `< > <= >= == !=` |
| Logisch | `&&` `\|\|` `!` |
| Keuzes | `if`, `if … else`, `else if` (genest mag) |
| Herhalen | `for`, `while` (genest mag) |
| Uitvoer | `Console.WriteLine(…)` en `Console.Write(…)` |
| String-interpolatie | `Console.WriteLine($"Aantal: {aantal}");` (alleen in `Console.Write`/`WriteLine`, met losse variabelen tussen `{ }`) |

De game controleert de code vooraf zoals de C#-compiler dat grofweg doet: een variabele die niet bestaat, een dubbele declaratie, een verkeerd type of een conditie die geen bool is, geven een foutmelding met het regelnummer.

**Nog niet ondersteund**: methodes, arrays, `Console.ReadLine`, `switch`, `do … while`, `char`, `var`, berekeningen of opmaak binnen `{ }` in een `$"…"`-tekst (zoals `{a + 1}` of `{prijs:F2}`). Zet in de code ook geen backtick (`` ` ``).

## Hoe de code een gebouw wordt

- Elke regel is een kamer van 10 × 10 meter met een gloeiend vlak. Loopt de student eroverheen, dan wordt de regel uitgevoerd. Pas daarna gaat de glazen schuifdeur naar de volgende kamer open. Terug kan niet.
- **if zonder else**: true = deur linksboven naar het blok, false = deur rechtsboven, met een lopende band langs het blok.
- **if-else**: true = deur linksboven (if-tak), false = deur rechtsboven (else-tak). De takken komen samen in de kamer erboven.
- **for**: init-kamer, dan de conditie. true = deur linksboven naar de body; daarna een lopende band naar `i++` (links van de conditie) en terug de conditie in. false = deur rechtsboven, met een lopende band langs de body naar de regel na de loop.
- **while**: net als for, zonder init- en update-kamer.
- Bij elke conditie kiest de student zelf de deur. Een foute keuze kleurt rood en blokkeert; het eindscherm toont per conditie hoe vaak er fout gekozen is.

Tip: houd een level kort (5 tot 15 regels). Elke regel is een kamer, en een loop met 10 rondes is veel lopen.

## In NexEd zetten

1. **three.js zit erbij.** `app/three.min.js` (three.js r128) hoort bij de app en moet altijd mee in de zip. De game laadt three.js nooit van internet.
2. **Zippen.** Maak een zip van de map `app` (of van de bestanden erin). NexEd pakt één map in de zip vanzelf uit. Of gebruik `python tools/maak_nexed_zip.py`: die maakt `dist/code-gangen.zip` met precies de bestanden die nodig zijn.
3. **Uploaden** als app in NexEd. Dat hoeft maar één keer: de code staat niet in de app, maar in de exercise.
4. **In een exercise zetten** via `/` in de Exercise Editor, of in Markdown:

   ```
   {app id="…" height="720" allowFullscreen="true"}{.endapp}
   ```

   Een hoogte van 700 pixels of meer werkt het best; met `allowFullscreen` kan de student de game schermvullend spelen.
5. **Code invullen** bij de exercise onder *App-configuratie*, in het veld *C#-code*.

In NexEd kan de student zelf geen code invoeren. Is het veld leeg (ook op de probeerpagina *Probeer de app*, daar zijn
de instellingen altijd leeg) of geeft NexEd geen instellingen door, dan toont de game de melding **Geen code**. Zit er
een fout in de code, dan toont de game **Fout in het level** met de regel en de reden. In beide gevallen staat erbij
dat een student het de docent moet laten weten. Let op: studenten kunnen de ingevulde code zien.

## Goed om te weten

- **Rondkijken met de muis**: in een ingebedde pagina werkt het vastzetten van de muis misschien niet. Slepen met de muis en de pijltjestoetsen werken altijd.
- **Inleveren**: als NexEd aangeeft dat er ingeleverd mag worden, verschijnt op het eindscherm een knop *Inleveren*. Bij tekst-inleveren stuurt de game een korte samenvatting mee (foute keuzes per conditie en de console-uitvoer); anders meldt hij alleen dat de opdracht af is. Krijgt de game geen antwoord van NexEd, dan blijft de knop verborgen.
- De game slaat niets op in de browser; elke keer begint de student opnieuw.
- **Geluid**: bij elke uitgevoerde regel, bij uitvoer naar de console en bij goede of foute keuzes klinkt een kort geluid. De geluiden worden in de browser gemaakt (geen audiobestanden). Uitzetten kan met de knop *Geluid aan/uit* of de toets **M**.
