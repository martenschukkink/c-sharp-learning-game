# Regels voor een NexEd-app

## Hoe een NexEd-app draait

- Een NexEd-app is een statische webapp (HTML, CSS, JavaScript) met een `index.html` in de hoofdmap.
- NexEd laat de app draaien in een iframe met `sandbox="allow-scripts allow-forms"`, zonder `allow-same-origin`.
  De app heeft dus een "opaque origin". Gevolgen:
  - `window.localStorage`, `sessionStorage`, IndexedDB en cookies werken NIET (ze gooien een fout of zijn leeg).
    Gebruik de opslag van NexEd (zie "Gegevens bewaren").
  - `alert()`, `confirm()`, `prompt()`, pop-ups, downloads en navigeren naar een andere pagina werken niet. Toon
    meldingen in de app zelf.
  - Verwijs naar eigen bestanden met relatieve paden (`./app.js`).
- De app praat met NexEd via `window.parent.postMessage`. NexEd antwoordt met een bericht terug. Er zijn drie
  koppelingen, elk met eigen berichttypes:
  - `nexed:handin-*`: een exercise afronden of werk inleveren;
  - `nexed:localstorage-*`: gegevens bewaren;
  - `nexed:config`: de instellingen ophalen die de docent per exercise heeft ingevuld.
  Elke helper hieronder negeert de berichten van de andere koppelingen, dus je kunt ze naast elkaar gebruiken.
- Accepteer alleen berichten waarvoor `event.source === window.parent`.
- Gebruik bij elk verzoek een time-out (bijvoorbeeld 3 seconden). Komt er geen antwoord, dan draait de app niet in
  NexEd (bijvoorbeeld los geopend). De app moet dan gewoon blijven werken, zonder die koppeling.
- Test de app in NexEd op de probeerpagina (`Probeer de app` in de app-instellingen). Los geopend werken de koppelingen
  niet.

==========================================================================================================

## 1. Afronden en inleveren (hand-in-API)

De app vraagt alleen óf er iets ingeleverd mag worden en stuurt het werk op. NexEd bepaalt bij welke exercise dat
hoort en voert het inleveren uit. De app geeft dus nooit een exercise-id of cursus mee.

Een app wordt op twee manieren gebruikt. De hand-in-API werkt in beide, maar wat er mag verschilt:

| Waar draait de app?                                   | `uploadType` dat de app krijgt                        |
|-------------------------------------------------------|-------------------------------------------------------|
| Als eigen exercise (app exercise)                     | `EVENT` (afronden) of `FILE_UPLOAD` (bestanden), afhankelijk van de instelling `Afronden` van de app; `null` als de app niets inlevert. |
| In de omschrijving van een theorie-exercise           | `EVENT`                                               |
| In de omschrijving van een praktijk-exercise          | Het inlevertype van de exercise: `TEXT`, `FILE_UPLOAD` of `GIT`. |

Bouw de app daarom zo dat hij leest wat NexEd toestaat en zich daaraan aanpast, in plaats van één type aan te nemen.

### Protocol

| Bericht               | Richting     | Inhoud                                                                                   |
|-----------------------|--------------|------------------------------------------------------------------------------------------|
| `nexed:handin-init`   | App → NexEd  | `{ type: 'nexed:handin-init' }`. Vraag wat er ingeleverd mag worden.                      |
| `nexed:handin-config` | NexEd → App  | `{ type, canHandIn, uploadType, requiredFiles }`                                         |
| `nexed:handin`        | App → NexEd  | `{ type: 'nexed:handin', payload }`, zie hieronder.                                      |
| `nexed:handin-ack`    | NexEd → App  | `{ type, accepted }`, met `accepted` `true` of `false`.                                  |

`nexed:handin-config`:

- `canHandIn` (boolean): mag er nu ingeleverd worden? `false` als een docent of beheerder de exercise bekijkt, als de
  exercise al is afgerond of in review is, of als de app niets inlevert.
- `uploadType`: `'EVENT'`, `'FILE_UPLOAD'`, `'TEXT'`, `'GIT'` of `null`.
- `requiredFiles` (array van strings): bestandsnamen die de exercise verplicht stelt. Vaak leeg.

`payload` van `nexed:handin`, per `uploadType`:

| `uploadType`  | `payload`                                         | Regels                                                      |
|---------------|---------------------------------------------------|-------------------------------------------------------------|
| `EVENT`       | `null`                                            | Rondt de exercise af. Niets anders meesturen.                |
| `FILE_UPLOAD` | `{ files: [{ name, content }, …] }`               | Minstens één bestand. `name` is een niet-lege string. `content` is een string, `Blob`, `ArrayBuffer` of typed array. |
| `TEXT`        | `{ text }`                                        | `text` is een string van 1 t/m 20.000 tekens.                |
| `GIT`         | —                                                 | Niet inleveren. De student levert in via Git. Verberg de inleverknop. |
| `null`        | —                                                 | Niet inleveren.                                              |

Een ongeldig verzoek, of een verzoek terwijl `canHandIn` `false` is, krijgt `accepted: false`.

### Belangrijke regels

- **Stuur `nexed:handin-init` zodra de app geladen is** en wacht op `nexed:handin-config`. Toon de inleverknop alleen
  als `canHandIn` `true` is en het `uploadType` iets is wat de app ondersteunt.
- **Gebruik een time-out** op `nexed:handin-init`. Komt er geen antwoord, dan kan er op deze pagina niet worden
  ingeleverd: verberg de knop.
- **Stuur naar het exacte adres.** Onthoud `event.origin` van `nexed:handin-config` en stuur `nexed:handin` naar dat
  adres, niet naar `'*'`. NexEd draait op meerdere adressen (`app.nexed.com`, `<school>.app.nexed.com`); hardcode er
  geen.
- **Gebruik precies de namen uit `requiredFiles`** als de exercise die verplicht stelt. Ontbreekt er een, dan toont
  NexEd de student een melding en wordt er niet ingeleverd.
- **`accepted: true` betekent alleen dat NexEd het verzoek heeft aangenomen**, niet dat het inleveren gelukt is. NexEd
  toont het resultaat zelf aan de student (een afrond-dialoog of een foutmelding, zoals te veel pogingen, een te groot
  bestand of ontbrekende bestanden). De app krijgt daar geen bericht over. Toon na `accepted: true` dus iets als
  "Verstuurd naar NexEd", niet "Ingeleverd!".
- **De config wordt niet vanzelf bijgewerkt.** Na het inleveren verandert `canHandIn` meestal naar `false`, maar NexEd
  stuurt geen nieuwe config. Stuur opnieuw `nexed:handin-init` als je de actuele stand nodig hebt, en voorkom dubbel
  inleveren door de knop na het versturen uit te schakelen.
- NexEd sluit het volledige scherm als de app vanuit een exercise inlevert.

### Kant-en-klare helper

```js
const nexedHandIn = (() => {
    const TIMEOUT_MS = 3000;
    let nexedOrigin = null;
    let configWaiter = null;
    let ackWaiter = null;

    window.addEventListener('message', (event) => {
        if (event.source !== window.parent) return;
        const data = event.data;
        if (data?.type === 'nexed:handin-config' && configWaiter) {
            nexedOrigin = event.origin;
            configWaiter({
                canHandIn: data.canHandIn === true,
                uploadType: data.uploadType ?? null,
                requiredFiles: Array.isArray(data.requiredFiles) ? data.requiredFiles : [],
            });
            configWaiter = null;
        } else if (data?.type === 'nexed:handin-ack' && ackWaiter) {
            ackWaiter(data.accepted === true);
            ackWaiter = null;
        }
    });

    function wait(setWaiter, fallback) {
        return new Promise((resolve) => {
            const timer = setTimeout(() => { setWaiter(null); resolve(fallback); }, TIMEOUT_MS);
            setWaiter((value) => { clearTimeout(timer); resolve(value); });
        });
    }

    /** Vraagt NexEd wat er mag. Geeft { canHandIn, uploadType, requiredFiles } terug. */
    function getConfig() {
        const none = { canHandIn: false, uploadType: null, requiredFiles: [] };
        if (window.parent === window) return Promise.resolve(none);
        const result = wait((w) => { configWaiter = w; }, none);
        window.parent.postMessage({ type: 'nexed:handin-init' }, '*');
        return result;
    }

    /** Stuurt een inlevering. Geeft true terug als NexEd het verzoek heeft aangenomen. */
    function send(payload) {
        if (!nexedOrigin) return Promise.resolve(false);
        const result = wait((w) => { ackWaiter = w; }, false);
        window.parent.postMessage({ type: 'nexed:handin', payload }, nexedOrigin);
        return result;
    }

    return {
        getConfig,
        complete: () => send(null),
        handInText: (text) => send({ text: String(text) }),
        handInFiles: (files) => send({ files }),
    };
})();
```

### Voorbeeld

```js
const button = document.querySelector('#inleveren');
const status = document.querySelector('#status');
button.hidden = true;

let config = await nexedHandIn.getConfig(); // in een <script type="module">
const supported = ['EVENT', 'FILE_UPLOAD', 'TEXT'];
button.hidden = !(config.canHandIn && supported.includes(config.uploadType));

button.addEventListener('click', async () => {
    button.disabled = true;
    let accepted = false;
    if (config.uploadType === 'EVENT') {
        accepted = await nexedHandIn.complete();
    } else if (config.uploadType === 'TEXT') {
        accepted = await nexedHandIn.handInText(maakVerslag());
    } else if (config.uploadType === 'FILE_UPLOAD') {
        const name = config.requiredFiles[0] ?? 'resultaat.json';
        accepted = await nexedHandIn.handInFiles([{ name, content: JSON.stringify(resultaat()) }]);
    }
    status.textContent = accepted ? 'Verstuurd naar NexEd.' : 'Inleveren kan nu niet.';
    if (!accepted) button.disabled = false;
});
```

==========================================================================================================

## 2. Gegevens bewaren (localStorage-API)

Gegevens zoals de voortgang bewaar je via NexEd. De API lijkt op `localStorage`, maar is asynchroon.

### Protocol

Elk verzoek is een object met een `type` en de velden die bij het type horen. Stuur het naar `window.parent` met
target origin `'*'` (de app kent het adres van NexEd niet vooraf; NexEd draait op meerdere adressen).

| Verzoek (app → NexEd)                                     | Antwoord `result`                                  |
|-----------------------------------------------------------|----------------------------------------------------|
| `{ type: 'nexed:localstorage-getItem', key }`             | de opgeslagen waarde, of `null` als die er niet is |
| `{ type: 'nexed:localstorage-setItem', key, value }`      | `true`                                             |
| `{ type: 'nexed:localstorage-removeItem', key }`          | `true`                                             |
| `{ type: 'nexed:localstorage-clear' }`                    | `true`                                             |
| `{ type: 'nexed:localstorage-key', index }`               | de naam van de n-de sleutel, of `null`             |
| `{ type: 'nexed:localstorage-length' }`                   | het aantal bewaarde sleutels (getal)               |

Antwoord (NexEd → app), met hetzelfde `type` als het verzoek:

- gelukt: `{ type, result }`
- mislukt: `{ type, error }`, met `error`:
  - `'invalid-request'`: `key` is geen string, of `index` is geen geheel getal ≥ 0;
  - `'not-logged-in'`: er is niemand ingelogd in NexEd.

Regels:

- NexEd beantwoordt verzoeken in de volgorde waarin ze binnenkomen. Koppel een antwoord daarom aan het oudste
  verzoek van hetzelfde `type` dat nog geen antwoord heeft. Verzoeken mogen tegelijk lopen.
- Een onbekend `type` krijgt GEEN antwoord. Gebruik daarom altijd een time-out.
- `length` is geen eigenschap maar een verzoek: je krijgt het aantal sleutels als antwoord. Alle sleutels ophalen doe
  je met `length` en daarna `key(0)` t/m `key(length - 1)`.

### Wat je moet weten over de opslag

- **Per student, per exercise en per app.** Elke ingelogde gebruiker heeft per exercise en per app een eigen opslag.
  Gebruiken twee exercises dezelfde app, dan ziet de app in de ene exercise niets van wat in de andere is bewaard.
  Dat geldt zowel voor een app-exercise als voor een app in de omschrijving van een exercise. Nieuwe versies van de app
  gebruiken dezelfde opslag; wil je per versie apart bewaren, zet de versie dan zelf in de sleutelnaam. Op de
  probeerpagina (`Probeer de app`) is er geen exercise; daar is er één opslag per app.
- **In de browser van de student.** NexEd bewaart de gegevens in de `localStorage` van NexEd zelf, op het apparaat van
  de student. Er is geen opslag op de server. Daardoor:
  - zijn de gegevens er niet op een andere computer, in een andere browser of op een ander NexEd-adres;
  - zijn ze weg als de student de browsergegevens wist, of als iemand anders in dezelfde browser inlogt in NexEd;
  - deel je de ruimte (meestal ongeveer 5 MB) met de rest van NexEd. Bewaar dus kleine hoeveelheden.
  Bewaar niets wat de student niet kwijt mag raken; lever belangrijk werk in via de hand-in-API.
- **Waarden.** Anders dan bij gewone `localStorage` zet NexEd een waarde niet om naar een string. NexEd bewaart hem als
  JSON. Bewaar daarom alleen strings en zet objecten zelf om met `JSON.stringify` en `JSON.parse`. Functies, DOM-nodes
  en dergelijke kunnen niet met `postMessage` mee (dan gooit `postMessage` een `DataCloneError`).
- **Geen geheimen of persoonsgegevens.** Alles wat je bewaart, is leesbaar voor NexEd en voor wie op die computer
  inlogt.
- **Geen `storage`-event.** Je krijgt geen melding als de opslag verandert.
- **Buiten NexEd** (de app los geopend, `window.parent === window`) is er geen opslag. Laat de app dan gewoon zonder
  opslag werken.
- Sla op na een betekenisvolle stap (bijvoorbeeld na elk afgerond onderdeel), niet bij elke toetsaanslag.

### Kant-en-klare helper

```js
const nexedStorage = (() => {
    const PREFIX = 'nexed:localstorage-';
    const TIMEOUT_MS = 3000;
    const pending = new Map(); // per type: wachtende verzoeken, oudste eerst

    window.addEventListener('message', (event) => {
        if (event.source !== window.parent) return;
        const data = event.data;
        if (typeof data?.type !== 'string' || !data.type.startsWith(PREFIX)) return;
        const request = pending.get(data.type)?.shift();
        if (!request) return;
        clearTimeout(request.timer);
        if ('error' in data) {
            request.reject(new Error(data.error));
        } else {
            request.resolve(data.result);
        }
    });

    function send(operation, fields = {}) {
        if (window.parent === window) {
            return Promise.reject(new Error('not-embedded'));
        }
        const type = PREFIX + operation;
        return new Promise((resolve, reject) => {
            if (!pending.has(type)) pending.set(type, []);
            const queue = pending.get(type);
            const request = { resolve, reject };
            request.timer = setTimeout(() => {
                queue.splice(queue.indexOf(request), 1);
                reject(new Error('timeout'));
            }, TIMEOUT_MS);
            queue.push(request);
            window.parent.postMessage({ type, ...fields }, '*');
        });
    }

    return {
        getItem: (key) => send('getItem', { key: String(key) }),
        setItem: (key, value) => send('setItem', { key: String(key), value: String(value) }),
        removeItem: (key) => send('removeItem', { key: String(key) }),
        clear: () => send('clear'),
        key: (index) => send('key', { index }),
        length: () => send('length'),
        async keys() {
            const count = await send('length');
            return Promise.all(Array.from({ length: count }, (_, index) => send('key', { index })));
        },
    };
})();
```

### Voorbeeld: voortgang bewaren en terugzetten

```js
const STATE_KEY = 'state';
let state = { level: 1, score: 0 };

async function loadState() {
    try {
        const saved = await nexedStorage.getItem(STATE_KEY);
        if (saved !== null) {
            state = { ...state, ...JSON.parse(saved) };
        }
    } catch (error) {
        // Geen opslag (buiten NexEd, niet ingelogd, time-out): start met een lege staat.
        console.warn('NexEd-opslag niet beschikbaar:', error.message);
    }
    render();
}

async function saveState() {
    try {
        await nexedStorage.setItem(STATE_KEY, JSON.stringify(state));
    } catch (error) {
        console.warn('Opslaan mislukt:', error.message);
    }
}

loadState();
```

==========================================================================================================

## 3. Instellingen per exercise (config-API)

Een docent kan een app per exercise instellen, bijvoorbeeld met een moeilijkheidsgraad of een eigen tekst. De app
beschrijft welke instellingen er zijn in een bestand `config.schema.json` in de hoofdmap, naast `index.html`. NexEd
maakt daar een formulier van voor de docent (`App-configuratie`). De app vraagt de ingevulde waarden op met
`nexed:config`.

### config.schema.json

Het bestand is één JSON-object. Elke sleutel is een veld; onder die sleutel krijgt de app later de waarde terug.

```json
{
  "niveau": {
    "type": "select",
    "name": "Niveau",
    "description": "Hoe moeilijk zijn de sommen?",
    "options": { "makkelijk": "Makkelijk", "moeilijk": "Moeilijk" },
    "required": true
  },
  "intro": {
    "type": "string",
    "name": "Introductietekst",
    "multiline": true
  }
}
```

| Eigenschap    | Verplicht    | Betekenis                                                                       |
|---------------|--------------|---------------------------------------------------------------------------------|
| `type`        | ja           | `"string"` (tekstveld) of `"select"` (keuzelijst). Andere types worden genegeerd. |
| `name`        | nee          | Label voor de docent. Zonder `name` toont NexEd de sleutel.                      |
| `description` | nee          | Hulptekst onder het veld.                                                       |
| `required`    | nee          | `true` als de docent het veld moet invullen. Standaard `false`.                  |
| `multiline`   | nee          | Alleen bij `"string"`: `true` voor een tekstvak met meerdere regels.             |
| `options`     | bij `select` | Object `{ "waarde": "Label" }`. De app krijgt de waarde, de docent ziet het label. Een `select` zonder `options` wordt genegeerd. |

Regels:

- De hoofdwaarde moet een JSON-object zijn. Anders weigert NexEd de upload van de app.
- Gebruik korte, stabiele sleutels zonder spaties (bijvoorbeeld `niveau`, `intro`). De app leest de waarden op die
  sleutels.
- NexEd toont de velden en de `options` in de volgorde van het bestand. Uitzondering: sleutels die een heel getal
  zijn (zoals `"1"` of `"10"`) zet de browser altijd vooraan, oplopend. Gebruik daarom tekst als sleutel
  (`"stap1"`, `"klein"`).
- Er zijn alleen tekstvelden en keuzelijsten. Voor een ja/nee-keuze gebruik je een `select` met twee opties, voor een
  getal een `string` die de app zelf omzet en controleert.

### Protocol

| Bericht                            | Richting    | Inhoud                                           |
|------------------------------------|-------------|--------------------------------------------------|
| `{ type: 'nexed:config' }`         | App → NexEd | Vraag de ingevulde instellingen op.              |
| `{ type: 'nexed:config', result }` | NexEd → App | `result` is een object met de ingevulde waarden. |

- Stuur het verzoek naar `window.parent` met target origin `'*'`. Er zit geen gevoelige data in het verzoek, en NexEd
  draait op meerdere adressen.
- Accepteer alleen antwoorden waarvoor `event.source === window.parent` en `event.data.type === 'nexed:config'`.
- Komt er binnen de time-out geen antwoord, start dan met de standaardwaarden.

### Wat je moet weten over de waarden

- **Alle waarden zijn strings.** Bij een `select` is het de waarde (de sleutel uit `options`), niet het label.
- **Lege velden ontbreken.** Een veld dat de docent leeg laat, staat niet in `result`. Kies voor elk veld een
  standaardwaarde in de app.
- **Geen instellingen ingevuld:** `result` is `{}`. Op de probeerpagina van NexEd (`Probeer de app`) is `result` altijd
  `{}`.
- **Controleer de waarden.** Een nieuwe versie van de app kan een ander schema hebben, terwijl bestaande exercises hun
  oude waarden houden. Een sleutel kan dus ontbreken, of een waarde hebben die de huidige versie niet kent. Val dan
  terug op de standaardwaarde.
- **Studenten kunnen de waarden zien.** NexEd stuurt ze naar de browser van de student. Zet er geen antwoorden of
  andere geheimen in.
- De waarden veranderen niet terwijl de app open is. Eén keer opvragen bij het laden is genoeg.

### Kant-en-klare helper

```js
/**
 * Haalt de instellingen op die de docent in NexEd heeft ingevuld.
 * Geeft altijd een object terug: de ingevulde waarden over de standaardwaarden heen.
 */
function nexedConfig(standaard = {}, timeoutMs = 3000) {
    return new Promise((resolve) => {
        const timer = setTimeout(() => {
            window.removeEventListener('message', onMessage);
            resolve({ ...standaard });
        }, timeoutMs);

        function onMessage(event) {
            if (event.source !== window.parent || event.data?.type !== 'nexed:config') return;
            clearTimeout(timer);
            window.removeEventListener('message', onMessage);
            const result = event.data.result;
            const waarden = result && typeof result === 'object' && !Array.isArray(result) ? result : {};
            resolve({ ...standaard, ...waarden });
        }

        window.addEventListener('message', onMessage);
        window.parent.postMessage({ type: 'nexed:config' }, '*');
    });
}

// Gebruik
nexedConfig({ niveau: 'makkelijk', intro: '' }).then((instellingen) => {
    if (!['makkelijk', 'moeilijk'].includes(instellingen.niveau)) {
        instellingen.niveau = 'makkelijk';
    }
    startApp(instellingen);
});
```

==========================================================================================================

## Checklist

- Geen `window.localStorage`, `sessionStorage`, IndexedDB, cookies, `alert()`, `confirm()` of `prompt()`.
- Elke koppeling met een time-out; de app werkt ook als NexEd niet antwoordt.
- Inleverknop alleen tonen als `canHandIn` `true` is en het `uploadType` past; uitschakelen na versturen.
- `nexed:handin` naar de onthouden `event.origin`, niet naar `'*'`.
- Bij bestanden precies de namen uit `requiredFiles`.
- Voor elke instelling een standaardwaarde; onbekende waarden vervangen door de standaardwaarde.
- Meldingen in de app zelf tonen.