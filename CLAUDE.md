# recipes

**Recipes** — Familien-Rezept-App von Laurent (Luxemburg): Rezepte aus PDF, Screenshot, Foto oder Reel
(Bildschirmaufnahme mit Ton) per KI in ein Standardrezept verwandeln, Personen umrechnen, Zutaten in die Listen-App (`rizziapps/listen`).
Umgezogen am 08.11.2026 aus `strakekine/panini-wm-2026` (dort nur noch ein Verweis), vom Nutzer gewählt: eigenes Repo,
Adresse **https://strakekine.github.io/recipes/** (GitHub Pages aus `main`, Wurzel).

Dateien: `index.html` (die App, Einzeldatei, kein Build), `worker.js` (Cloudflare Worker `recipes`, vom Nutzer
von Hand bei Cloudflare eingefügt — **nach jeder Änderung an `worker.js` sagen: „Worker neu einfügen nötig“**),
`test/` (drei Tests, siehe unten).

**Umgang mit dem Nutzer:** Deutsch, Du-Form, keine Fachsprache ohne Erklärung, Vorschläge mit Begründung, Widerspruch
erwünscht. Änderungen gehen nach Absprache direkt auf `main` (Pages baut von dort), Pull Requests sind ihm zu umständlich.
**Fassung:** `FASSUNG` in `index.html` (unten in der App) bei jeder Änderung hochzählen; am iPhone läuft nach einem Push
oft noch die alte Datei. Die Testseite des Workers hat ihre eigene Fassung.

**iPhone-Regeln** (aus den anderen Apps des Nutzers übernommen, dort am Gerät gelernt): kein `viewport-fit=cover`; ein
fokussiertes Feld nie per `.value` überschreiben und keinen Kasten mit fokussiertem Feld per innerHTML neu bauen (sonst
klappt die Tastatur bei jedem Zeichen zu); Zahlenfelder mit `inputmode`; Home-Icon als PNG (iOS nimmt kein SVG);
Safari und Home-Bildschirm haben getrennte Speicher (Code dort je einmal eingeben).
**App-Symbol** (vom Nutzer gewählt, 08.11.2026): Pop-Art-Pfanne mit Spiegelei auf Giftgrün/Lila mit rotem Play-Knopf;
Vorlage `bilder/icon.svg`, als 180-px-PNG eingebettet. iOS merkt sich das Symbol beim Anlegen — neues Symbol heißt
vom Home-Bildschirm löschen und neu hinzufügen.

## Stand und Regeln
Nutzer: Laurent (Familie). Name vom Nutzer: „Recipes“ (zuerst „Recipies“ geschrieben, auf seinen Wunsch korrigiert).
**Kern, vom Nutzer so festgelegt (08.11.2026):** PDF, Screenshot/Foto oder Reel einsetzen → Standardrezept;
Personenzahl einstellen → Mengen; Einkaufsliste → **Bring!** zum Teilen mit der Familie. Alles andere
(Küchenmodus, Woche, Bewertung, Kurzbefehl in der Teilen-Leiste) erst, wenn er es vermisst.
**Rezepte liegen auf dem Server** (vom Nutzer gewählt: Cloudflare D1), nicht nur im Handy — anders als
Pizza/Brot, weil eine Sammlung der Datenschatz selbst ist. Bewusst nicht: Nährwerte, Vorrat mit Ablaufdatum,
Sprachsteuerung, Video-Download bei Facebook/Instagram (Meta sperrt; das Handy liefert das Video selbst als
Bildschirmaufnahme). Erstes Rezept: ein Facebook-Reel, in dem nur gesprochen wird — darum der Video-Weg.

**KI: Gemini** (eine KI für PDF, Bild, Video mit Ton; Claude-Schnittstelle kann kein Video). Modell über
`MODELL`, Standard `gemini-flash-latest` (Alias, wandert mit). Auftrag `AUFTRAG` + `responseSchema`:
**Mengen nie erfinden** (`menge: null` + `hinweis`), Gesprochenes zählt, US-Maße umrechnen, Gang aus `GAENGE`,
Einheit aus `EINHEITEN`. `saeubern()` prüft jede KI-Antwort und jedes gespeicherte Rezept.
**Ablauf:** Je Datei holt der Browser beim Worker nur eine Upload-Adresse (`POST /api/datei-start`, Gemini
Files API resumable; die Adresse trägt eine Sitzungsnummer, nicht den Schlüssel) und lädt **selbst direkt zu
Google** hoch (Google erlaubt CORS, am 08.11. per Preflight geprüft; bis 1 GB). Anlass: **Fehler 524** beim
ersten echten Reel (Cloudflare bricht nach 100 s ohne Antwort ab). Rückfall bis 95 MB: durch den Worker
(`POST /api/datei`, `FixedLengthStream`). Dann `POST /api/rezept`; solange Gemini ein Video verarbeitet →
**202**, der Browser fragt alle 3 s neu. Die KI-Antwort selbst geht **als Strom** zurück: sofort Kopfzeilen,
alle 10 s ein Leerzeichen, am Ende das JSON (`{rezept}` oder `{fehler}`, dann mit Status 200) — sonst 524 bei
langer KI-Zeit. Erstes Byte sofort, dann alle 5 s; `no-transform`. **Protokoll** (`notiere`, Tabelle `protokoll`,
14 Tage, `GET /api/protokoll`, aufklappbar unten auf der Testseite): „KI gestartet“, „✓/✗ nach n s“, „Antwort ging
nicht mehr raus“ — Anlass: am 08.11. kam beim echten Reel „Antwort nicht lesbar (200)“, Ursache noch unbekannt; die
Seite zeigt seitdem Pfad, Länge und die ersten 150 Zeichen der Antwort. **Befund aus dem Protokoll (08.11., 50-MB-Reel):**
Schlüssel und Direkt-Upload gehen; Gemini antwortete einmal 503 „high demand“, einmal **524 nach 125 s** (Cloudflare kappt
Abrufe, die 100 s nichts liefern; das Modell dachte so lange). Seit Fassung e: `streamGenerateContent?alt=sse` mit
`thinkingConfig.includeThoughts` (Denk-Teile halten die Leitung aktiv, gezählt wird nur Text ohne `thought`),
`mediaResolution: MEDIA_RESOLUTION_LOW` (Rezept steckt im Ton und in Einblendungen) und bei 429/5xx/524 ein zweiter
Versuch mit `gemini-flash-lite-latest` (`ERSATZ_MODELL`, „↻“ im Protokoll). **Fassung e (Denk-Teile mitstreamen) scheiterte am
08.11.:** nach ~2 min „Load failed“ am Handy (25 Leerzeichen angekommen), im Protokoll nur „KI gestartet“, kein Ende — der
Worker wurde mit abgebrochen. Seit Fassung f: **Denken aus** (`thinkingBudget: 0`; lehnt ein Modell das mit 400 ab, derselbe
Versuch ohne Einstellung, „↻“), `includeThoughts` raus, Protokoll nennt Modell und „erste Antwort nach n s“. **Befund danach (Protokoll 08.11.):** der Lauf
von Fassung e kam doch noch an — flash-latest 524, dann `gemini-flash-lite-latest` in ~14 s, „Schnelles Croissant-Mozzarella-
Sandwich, 9 Zutaten“; nur das Handy hatte die Verbindung schon verloren. Fassung f scheiterte mit 400 „invalid argument“ beim
gekürzten Video (.mov = `video/quicktime`, Gemini kennt `video/mov`). Seit **Fassung g**: `geminiMime()` (quicktime → mov,
beim Upload und in `file_data`), **bei Videos das leichte Modell zuerst** (flash-latest als zweiter Versuch), jeder 400 mit
Denk-Einstellung → einmal ohne, und **Abholen nach Abriss**: Die Seite schickt eine `auftrag`-id mit, der Worker legt das
Ergebnis einen Tag in `ergebnisse` ab, `GET /api/ergebnis/<id>` (202 = noch nicht da). Reißt die Verbindung ab, fragt die Seite
dort alle 5 s nach (bis 6 min). Browser-Test mit gekappter Verbindung nach 2 s: Rezept kommt an. YouTube-Links im Text gehen als Video an
Gemini. Höchstens 30 Importe je Tag (`importe`). Zugang nur mit `x-code` = Secret `FAMILIEN_CODE`; CORS nur
für `https://strakekine.github.io`.
**Bring!** ist seit 02.01.2027 (Fassung b, vom Nutzer) **aus der App raus**, ersetzt durch „Auf unsere Liste“. Die Brücke liegt noch ungenutzt im Worker
(stört nicht; erst beim nächsten nötigen Worker-Einfügen mit entfernen): `POST /api/bring` legt die Liste 24 h als öffentliche Seite `/bring/<id>` mit schema.org/Recipe ab
und gibt den Deeplink `api.getbring.com/rest/bringrecipes/deeplink?url=…&source=web` zurück (Bring!s Import
für Rezeptseiten, Doku von 2020/2022). **Noch nie echt ausprobiert** — Bring! ist in der Claude-Umgebung
gesperrt; erster Test vom iPhone über die Testseite. Klappt es nicht: Erinnerungen per Kurzbefehl.
**Testseite:** `GET /` des Workers (Code, Datei/Text → Rezept, Personen ±, Speichern, Bring!) — bleibt als Notzugang.
**App `index.html`** (08.11.2026, seit dem Umzug Fassung „08.11.2026 b“; `FASSUNG` bei jeder Änderung hochzählen), Einzeldatei auf
GitHub Pages, spricht `WORKER` (`recipes.rjtp6r9s9h.workers.dev`) mit `x-code` an (CORS nur für strakekine.github.io —
darum lädt der Browser-Test die Seite unter dieser Adresse). **Keine Reiter mehr** (vom Nutzer, 02.01.2027, Fassung c: „Einkauf“ war seit dem Ende von Bring! eine zweite Liste nur auf einem Handy); Tippen auf „Recipes“ oben = Startseite. **Rezepte** (Liste mit Suche über Titel und
Zutaten, „+ Rezept“ = Datei/Text → KI → **Vorschau im Bearbeiten-Formular, erst dann speichern**, „Von Hand eintippen“)
. Rezept-Ansicht: Personen ±, Zutaten (ohne Menge gelb mit „?“), Schritte, Notiz, „▶ Original ansehen“,
„🛒 Auf unsere Liste“, Bearbeiten, Löschen. **Bearbeiten als Text**: eine Zutat je Zeile
(`zeileLesen`: „200 g Mehl“, „2–3 Zehen Knoblauch“, „1 1/2 EL Öl“, „½ TL“, „Salz (nach Gefühl)“), eine Zeile mit Doppelpunkt am Ende ohne Menge = Gruppe („Für die Sauce:“; vom Nutzer gefragt, „## Name“ war zu technisch und wird weiter verstanden);
der Gang bleibt von der KI, neue Zutaten rät `gangRaten`. Mengen: `mengeText` (Personen-Faktor, Prise/Msp skalieren
nicht, ab 100 g/ml auf 5er, ab 1000 → kg/l, Stückiges auf ½). **Zusammenzählen** für die Listen-App (alter Speicher `recipes_einkauf` wird nicht mehr gelesen): `einkaufDazu` zählt gleiche Zutat + Einheitenfamilie (g/kg, ml/l) zusammen, ohne Menge →
„(+ etwas)“, merkt die Rezepte, nach Gängen sortiert; „Hab ich immer da“ (`recipes_vorrat`, Standard Salz, Pfeffer, Öl,
Olivenöl, Wasser, Zucker; ganze Wörter, „Öl“ trifft nicht „Olivenöl“) bleibt weg. Rezepte liegen auf dem Server, Kopie
für offline in `recipes_rezepte`; Code in `recipes_code`. iPhone-Regeln der Pizza-App; Suche liegt außerhalb der neu
gebauten Liste.
**„🛒 Auf unsere Liste“ → Listen-App** (vom Nutzer, 02.01.2027, Fassung a; Repo `rizziapps/listen`): je Rezept eine eigene Liste dort. Einmal je Handy
verbinden mit dem 6-stelligen Code (Listen-App → Stot → „Handy verbannen“; getrennte Speicher, darum nötig), Token in `recipes_listen`. Karte von unten (`#lz`)
mit **allen Zutaten angehakt, Vorrat sichtbar ohne Haken** (vom Nutzer gefragt „alle oder erst Auswahl?“). Steht das Rezept schon auf der Liste: Ersetzen oder
Dazuzählen. Rückgängig auf der Karte. `listenMerken` merkt sich aus dem Abgleich nur Rezept-Listen, nichts anderes. Feste ids je Karte, damit ein zweiter Versuch
nach Netzabriss nichts doppelt einträgt. Leere Listen löscht die Listen-App selbst. `worker.js` unverändert. „Hab ich immer da“ wird in dieser Karte geändert. Am iPhone noch nicht ausprobiert.
**Einrichtung (Nutzer):** Worker bei Cloudflare, Secrets `GEMINI_KEY` (aistudio.google.com) und
`FAMILIEN_CODE`, D1-Binding `DB` (Tabellen legt der Worker an). Stand 08.11.2026: **vom Nutzer eingerichtet**
(`recipes.rjtp6r9s9h.workers.dev`), Gemini-Schlüssel beginnt mit `AQ.` (neues Format, funktioniert mit
`x-goog-api-key`), Direkt-Upload eines 50-MB-Reels geklappt. **Erstes echtes Rezept am 08.11. um 21:50 mit Fassung g angekommen**
(gekürzte .mov-Aufnahme des Facebook-Reels): „Croissant Mozzarella-Sandwich“, 9 Zutaten, 5 Schritte, nur das Croissant mit
Menge — der Koch nennt keine Mengen, also alles gelb statt erfunden, wie gewollt. Bring!-Test steht noch aus.
**Testen** (jeder mit eigenem Rückgabewert): `node test/worker.mjs` (Gemini nachgebaut, D1 über `node:sqlite`:
Zugang, Upload, 202, Säubern, Tagesgrenze, Speichern, Bring!-Seite, Modellwahl, Abholen), `node test/logik.mjs` (Logik
der App, schneidet `Logik`…`Oberfläche` aus) und `node --no-warnings test/oberflaeche.mjs` (Browser, 390 px, gegen
den echten Worker-Code: Code, KI → Vorschau → Speichern, Korrektur, Personen, Listen-App, Neuladen, Suche,
Löschen; `BILDER=<ordner>` speichert Bildschirmfotos). Gegenproben gemacht.

## Zutaten-Editor und Farben (08.11.2026, Fassung e, vom Nutzer gewünscht)

**Editor:** Beim Bearbeiten (und in der Vorschau nach dem KI-Import) je Zutat eine Zeile: **Menge** (Textfeld mit
`inputmode="decimal"`, versteht „2“, „0,5“, „2–3“, „½“, „1 1/2“ — `mengeLesen`/`mengeEingabe`), **Einheit als Klappmenü**
(`EINHEIT_MENU`: –, alle `EINHEITEN`, „nach Geschmack“), **Zutat**, ✕. Dazu „+ Zutat“, „+ Überschrift“ (pinke Zeile =
Gruppe) und „Als Text bearbeiten“ (Textfeld wie vorher, hin und zurück). Anlass: die Schreibregeln des Textfelds
(Zahl vorne, Einheitenliste) „kann ich nicht alles behalten“. **Zeilen werden einzeln angelegt/entfernt, nie alle neu
gebaut** (iPhone-Regel); jede Zeile trägt ihre Ausgangszutat (`_alt`), `zutatAusFeldern` übernimmt daraus Gang (solange
der Name gleich bleibt, sonst `gangRaten`) und Hinweis („Menge nicht genannt“ fällt weg, sobald eine Menge da ist).
Unverständliche Menge → Hinweis, kein Speichern. Einheit ohne Menge wird nicht gespeichert.
**„nach Geschmack“ = grau statt gelb** (`istNachGeschmack`: keine Menge und Hinweis enthält Geschmack/Belieben/Gefühl/
Gusto, auch von der KI). Im Editor blendet die Wahl das Mengenfeld aus. Gelb mit „?“ heißt nur noch: Menge fehlt.
**Farben wie das App-Symbol** (Pop-Art): Grund Dunkellila `#170a2e`, Karten `#25124a` mit harter schwarzer Kante und
Versatzschatten, Knöpfe Giftgrün `#c6ff3d` mit schwarzer Schrift/Kante, Akzente Pink `#ff4f6d` (Gruppen, Zähler),
Gelb `#ffd23f` = Menge fehlt, Grau `#9d8cc4` = nach Geschmack. Symbol klein im Kopf neben „Recipes“.

## Einheiten und Fotos (08.11.2026, App Fassung f, Worker Fassung h — **Worker neu einfügen nötig**)

Befund vom Nutzer: eingescanntes ZDF-Rezept (Foto, mit Handnotiz) — alles erkannt, auch die Handschrift, aber **alle
Einheiten leer** („60 Parmesan“) und fast **120 s**. Ursache Einheiten: `saeubern` ließ nur exakte Kürzel durch, Gemini
schrieb aus. Jetzt `einheitAus()`/`EINHEIT_ALIAS` (Gramm, gr., Esslöffel, Teelöffel, Prisen, Zehen, Scheiben, Packung,
tbsp/tsp …; cl → ml ×10), Einheit am Namensanfang wird herausgelöst („g geriebener Comté“), Auftrag und Schema
(`description`) verlangen die Kürzel. `mediaResolution: LOW` nur noch bei Videos — bei Fotos/PDF würde das Text schlechter
lesbar machen. Gegen die Dauer: die App verkleinert Fotos vor dem Hochladen auf höchstens 2000 px (`verkleinern`, JPEG
0,85; PDF/Video unverändert). Ob das die 120 s wirklich drückt, ist am echten Gemini noch nicht gemessen — das Protokoll
auf der Worker-Testseite zeigt Modell und Zeiten.

## Wofür die Menge steht (08.11.2026, App Fassung g, Worker Fassung i — **Worker neu einfügen nötig**)

Befund vom Nutzer: Croustillants „für 24 bis 28 Kräcker“ kamen als „26 Personen“ an. Jetzt hat jedes Rezept
`portion_einheit` (Standard „Personen“; sonst „Kräcker“, „Stück“, „Kuchen“ …): Auftrag und Schema fragen danach
(„nie Personen erfinden, wo das Rezept Stück nennt“; Spanne → Mitte), `saeubern` behält es, `portionen` bis 500.
App: `portionWort(r)` statt fest „Personen“ über den −/+-Knöpfen, in der Liste („für 26 Kräcker“), im Editor
„Rezept ergibt [Zahl] [Einheit]“ mit Vorschlägen als Knöpfen darunter (`#eChips`, Fassung h — die erste Fassung hatte eine `datalist`, die Safari nur versteckt über der Tastatur zeigt; vom Nutzer: „alleine hätte ich das nie gefunden“). Alte Rezepte ohne Feld zeigen „Personen“ — beim Bearbeiten
nachtragen. Kleinkram dabei: kein „·“ mehr hinter der Zeit, wenn es keinen Original-Link gibt.

## Originale zum Rezept (08.11.2026, App Fassung i, Worker Fassung j — **Worker neu einfügen nötig**)

Vom Nutzer: „schade, dass er bei JPEG oder PDF kein Original dazu speichert“. Jetzt: Fotos und PDFs aus einem KI-Import
(höchstens 5, die App verkleinert Fotos vorher, `NEU_ORIG`) werden **beim ersten Speichern** nachgeschickt
(`PUT /api/original/<rezept>?typ=&name=`, Körper = Datei). Der Worker legt sie in D1 ab (Tabelle `originale`, BLOB in
Stücken zu 400 KB wegen der 2-MB-Grenze je Zeile; je Datei höchstens 2 MB, sonst 413 und Hinweis in der App; nur
JPEG/PNG/WebP/HEIC/PDF, **Videos nie** — dort bleibt der Reel-Link das Original) und hängt `{id, typ, name, groesse}` an
`rezept.originale` (`saeubern` lässt nur 24-stellige ids und diese Typen durch, Bearbeiten behält sie). Abruf
`GET /bild/<id>` **ohne Code** (damit `<img>` und Links gehen; id zufällig, 24 Zeichen aus a–z0–9). Rezept löschen löscht
die Originale. App: „📄 Original ansehen“ (bei mehreren nummeriert) neben „▶ Original ansehen“, erstes Foto als
Vorschaubild in der Liste. R2 bewusst nicht: bräuchte eine Kreditkarte bei Cloudflare. Ob D1 BLOBs als ArrayBuffer oder
Zahlenliste zurückgibt, fängt `alsBytes` ab — am echten D1 noch nicht gesehen. Alte Rezepte haben kein Original
(nachträglich hinzufügen gibt es noch nicht).

## Standbild aus dem Video (08.11.2026, App Fassung j, Worker Fassung k — **Worker neu einfügen nötig**)

Vom Nutzer: bei Videos ein Standbild als Vorschaubild, Gemini soll aussuchen. Auftrag/Schema fragen `bild_sekunde`
(Sekunde mit dem fertigen Gericht, möglichst ohne eingeblendeten Text; sonst null), `saeubern` behält sie. Die App
(`standbild`) nimmt die noch geladene Videodatei, springt mit einem unsichtbaren `<video>` (stumm, `playsinline`, kurz
angespielt — iOS liefert sonst schwarze Bilder) an diese Sekunde, sonst 80 % bzw. 50 % der Länge, verwirft schwarze Bilder
(`istSchwarz`), macht ein JPEG (höchstens 1280 px) namens `standbild.jpg` und legt es vorne in `NEU_ORIG` — es wird wie
ein Foto-Original gespeichert. Rezept-Ansicht: „🖼️ Bild aus dem Video“, Liste: Vorschaubild. Grenzen: bei
Bildschirmaufnahmen ist die Oberfläche von Instagram/Facebook mit drauf; ob iOS das Standbild ohne Abspielen herausgibt,
ist **am iPhone noch nicht geprüft** (Chromium: geprüft mit selbst aufgenommenem Testvideo, schwarz → orange, Gegenprobe
ohne Schwarz-Erkennung schlägt an). Klappt es nicht, gibt es eben kein Bild.
**Nachtrag Fassung k (App):** Am iPhone kam mit Fassung j **kein** Standbild (vom Nutzer gemeldet, Grund unbekannt). Vermutung:
Safari lädt/spielt das Video nicht, weil es erst 20–40 s nach dem Tippen angelegt wurde. Jetzt `videoVorbereiten()` sofort im
Klick auf „Rezept machen“ (vor dem ersten `await`): `<video>` stumm, `playsinline`, unsichtbar in der Seite, `load()` +
`play()`; `standbild(vor, sekunde)` springt später nur hin und räumt das Element weg. Die Vorschau sagt jetzt, ob das Bild
mitgespeichert wird oder **warum nicht** („Video lädt nicht“, „Springen klappt nicht“, „nur schwarze Bilder, Anspielen
gesperrt“ …) — beim nächsten Fehlschlag am iPhone diesen Text erfragen.

## Link, Kategorien, Vorschaubild, Küchenmodus (09.11.2026, App Fassung „09.11.2026 a“, Worker „09.11.2026 a“ — **Worker neu einfügen nötig**)

Vom Nutzer: „mach einfach alles zusammen jetzt“ (Memo-Punkte 1, 4, 5, 6). Suche (2) und „von Hand eingeben“ (3) bewusst
nicht angefasst — erst fragen, was fehlt.

**Rezept aus einem Link** (Befund yummix: Gemini baute das Rezept aus dem Namen nach, ohne Mengen). Der Worker holt die
Seite jetzt selbst (`seiteLesen`, iPhone-User-Agent, 15 s): zuerst schema.org/Recipe aus JSON-LD (`rezeptAusLd`, auch in
`@graph`/`mainEntity`; `ldAlsText` mit Zutaten, HowToSection, Ergibt, Zeit; HTML-Entities aufgelöst), sonst Seitentext ohne
Skripte/Menüs (`seitenText`, 40 000 Zeichen). Das geht als Zusatz an den Auftrag; der Auftrag verbietet ausdrücklich, ein
Rezept aus einem bloßen Link/Namen nachzubauen. **Nur ein Link und die Seite ist nicht lesbar** (403, keine Webseite, fast
leer) → 422 mit „Screenshot oder Rezepttext einfügen“, kein KI-Aufruf, kein Import gezählt. **Nur ein Instagram/Facebook/
TikTok/Threads-Link** (`SOZIAL`) → 422 „Bildschirmaufnahme“. „Nur Link“ = keine Datei, kein YouTube, weniger als 40 Zeichen
Text neben den Links. Das Bild der Seite (`image` aus JSON-LD, sonst `og:image`) kommt als `rezept.bild_url` mit; die App
bietet es als Vorschaubild an und lässt es nach dem Speichern vom Worker holen (`PUT /api/original-url/<rezept>?url=&vorschau=1`,
nur JPEG/PNG/WebP, 2 MB). **Am echten yummix-Link noch nicht geprüft** — die Seite ist in der Claude-Umgebung gesperrt
(403 am Proxy); erster Test beim Nutzer. Protokoll zeigt „Seite gelesen (Rezeptdaten|Seitentext)“ bzw. „✗ Seite nicht lesbar“.

**Kategorien:** gemeinsame Liste auf dem Server (Tabelle `einstellungen`, Schlüssel `kategorien`; ohne Eintrag
`STANDARD_KATEGORIEN`: Vorspeise, Hauptgericht, Beilage, Dessert, Backen, Snack, Getränk, Frühstück). Eintrag
`{id, name, emoji, bild?}`, neue bekommen `k-<zufall>`. `GET/PUT /api/kategorien`; PUT mit `umziehen: {alteId: neueId}`.
**Löschen einer Kategorie löscht nie Rezepte**: sie verlieren nur die Kategorie oder ziehen in die gewählte um (die App
fragt in der Zeile, wohin). Kachelbilder über `PUT /api/kategorie-bild` (in `originale` mit `rezept = 'kategorie'`, werden
beim Entfernen gelöscht). Rezept trägt `kategorien` (ids, bis 5); die KI schlägt beim Import 1–2 aus der Liste vor
(unbekannte verworfen). App: **Startseite = Kacheln** („Alle Rezepte“, je Kategorie mit Anzahl, „Ohne Kategorie“ nur wenn
nötig), Bild = eigenes Kachelbild, sonst Vorschaubild des zuletzt geänderten Rezepts, sonst Emoji. Tippen → Liste der
Kategorie mit „‹ Kategorien“; Suche oben sucht immer über alle. „Recipes“ oben tippen = zurück zu den Kacheln.
Kachel „Alle Rezepte“ seit App-Fassung „12.11.2026 a“: **Collage** der Vorschaubilder der vier zuletzt angelegten Rezepte
(`collageBilder`, nach `erstellt`; ohne Bild übersprungen), leere Felder mit 🍝🥘🥗🥐 auf Farbe (vom Nutzer aus vier Entwürfen
gewählt; vorher 📚). „⚙️ Kategorien bearbeiten“ unter den Kacheln (Emoji, Name, 🖼️ Kachelbild, ↑ sortieren, ✕). Im Editor Kategorie-Knöpfe
(mehrere möglich), im Rezept als Schildchen. `[hidden]{display:none!important}` steht global, weil `display:flex` sonst das
`hidden` einer Zeile überstimmte.

**Vorschaubild:** `rezept.vorschau` = id eines Fotos oder „-“ (kein Bild); ohne Angabe das erste Foto. Im Editor Abschnitt
„Vorschaubild“ mit allen Fotos des Rezepts (✕ löscht eins sofort auf dem Server, `DELETE /api/original/<rezept>/<id>`),
den Bildern aus dem gerade gemachten Import, dem Bild der Webseite, „Kein Bild“ und „📷 Aus Fotos“ (Mediathek, verkleinert,
`PUT /api/original/…&vorschau=1`). Geht auch für alte Rezepte. **Originale verwaltet nur der Worker**: beim Speichern eines
Rezepts behält er seine eigene Liste, was das Handy schickt, wird ignoriert (konnte veraltet sein); eine Vorschau auf ein
fremdes Bild wird verworfen.

**Küchenmodus** („👩‍🍳 Kochen“ im Rezept): Vollbild, ein Schritt groß, Wischen oder Zurück/Weiter, „🥕 Zutaten“ zum Abhaken
(Mengen für die eingestellte Personenzahl). Zeiten im Schritt werden gelb markiert und als Timer-Knopf angeboten
(`timerAus`: Minuten/Min./Stunden/Std./h/Sekunden, Spanne → kürzere Zeit). Timer laufen weiter beim Blättern und Schließen
(Restzeit aus der Endzeit, stimmt auch nach iOS-Hintergrund), am Ende Piepton (WebAudio, nicht bei Stummschalter),
Vibration, blinkende Zeile; außerhalb des Küchenmodus ein Hinweis. Zeilen werden je Sekunde nur nachgeführt, nicht neu
gebaut (sonst ginge „Stopp“ verloren). Wake Lock, beim Zurückkommen neu angefordert. **Am iPhone noch nicht ausprobiert**
(Wake Lock in Home-Bildschirm-Apps erst seit iOS 18.4 zuverlässig).

**Tests** um alles das erweitert (Worker: Link mit Rezeptdaten/Seitentext/gesperrt/sozial/PDF, Kategorien samt Umzug und
Kachelbild, Vorschau, Original löschen, Bild von Adresse; Logik: `timerAus`, `rezepteInKat`; Browser: Kacheln, Kategorie
zuweisen, Bild aus Fotos, „Kein Bild“, ✕, Küchenmodus mit Timer, Kategorien bearbeiten mit Fokus-Prüfung und Umzug).
Gegenproben: Seite nicht lesen, Umzug ignorieren, gewählte Vorschau ignorieren — schlagen jeweils an.

## Sterne, gekocht, Kochliste (09.11.2026, App und Worker Fassung „09.11.2026 b“ — **Worker neu einfügen nötig**)

Vom Nutzer: Sterne, wenn gekocht; Knopf „möchte ich kochen“; eigene Kachel für „demnächst kochen“. **Eine Bewertung für
die ganze Familie** (nicht je Person) und eine gemeinsame Kochliste — Claudes Festlegung, dem Nutzer so gesagt.
Rezeptfelder `sterne` (1–5), `gekocht` (Zeitpunkte, höchstens 100), `merken` (Zeitpunkt). Geändert nur über
`POST /api/bewerten/<id>` (`{sterne: 0–5, 0 = weg}`, `{gekocht: true}` = heute dazu und von der Kochliste,
`{gekocht: false}` = letzten Eintrag zurück, `{merken: true|false}`); ändert `geaendert` nicht (sonst spränge das Rezept in
der Liste nach oben und tauschte das Kachelbild). Beim Speichern des Rezepts (PUT) bleiben die Server-Werte stehen.
App: im Rezept fünf Sterne (gleicher Stern nochmal = weg), „3× gekocht, zuletzt 03.10.“ (`gekochtText`), „🔖 Möchte ich
kochen“ (pink = auf der Liste), „✓ Heute gekocht“ (nochmal = Eintrag von heute zurücknehmen, mit Nachfrage). Küchenmodus:
nach dem letzten Schritt „Wie war's?“ — Stern antippen = gekocht eintragen + bewerten, oder „Nur als gekocht eintragen“.
Kachel „🔖 Möchte ich kochen“ direkt nach „Alle Rezepte“, älteste Idee zuerst; Liste zeigt ★ und 🔖.

## Überschriften in der Zubereitung (09.11.2026, App Fassung „09.11.2026 c“, nur App)

Vom Nutzer gefragt: Überschrift im Rezept ohne Zahl davor. Gleiche Regel wie bei den Zutaten: **kurze Zeile (bis 60
Zeichen) mit Doppelpunkt am Ende** = Überschrift (`istUeberschrift`, `schrittListe`), pink wie Zutatengruppen, ohne
Nummer; Schritte werden **durchgehend** nummeriert (je Schritt ein `<ol start>`), damit „Schritt 4 von 7“ im
Küchenmodus stimmt. Küchenmodus überspringt Überschriften und zeigt sie als Beschriftung („Sauce · Schritt 2“). Lange
Sätze mit Doppelpunkt am Ende bleiben Schritte. Seit Fassung d (vom Nutzer: „bei den Zutaten gibt es ja + Überschrift“) auch hier ein Knopf **„+ Überschrift“** unter dem Schritte-Feld: fügt „Überschrift:“ als eigene Zeile an der Schreibmarke ein (gemerkt beim Verlassen des Felds, sonst am Ende) und markiert das Wort zum Überschreiben. Gespeichert wird
unverändert als Zeile in `schritte` — kein Worker-Umbau. **Worker Fassung „09.11.2026 c“ (vom Nutzer: „bring es der KI bei“):** `AUFTRAG` verlangt bei Abschnitten eine eigene
Zeile „Name:“ vor deren Schritten, keine erfundenen Abschnitte; `ldAlsText` gibt HowToSection als „Abschnitt Name:“ ohne
Nummer weiter (vorher „1. [Name]“). **Worker neu einfügen nötig.**

## Sicherung: Rezeptbuch, Wiederherstellen, Rezept teilen (09.11.2026, App „09.11.2026 e“, Worker „09.11.2026 d“ — **Worker neu einfügen nötig**)

Vom Nutzer: Angst, dass die Rezepte weg sind; Export nach Apple Notizen? Und: „was, wenn die App weg ist?“ — darum keine
reine Daten-Datei. **Notizen abgeraten** (Webseite darf nicht hineinschreiben, nur Rezept für Rezept, nicht wieder
einlesbar). Gebaut, vom Nutzer bestätigt: **„Rezeptbuch.html“** (seit Fassung h ohne Datum im Namen, vom Nutzer: eine Datei, beim
Sichern „Ersetzen“ statt jedes Mal neuer Speicherplatz; Rat an ihn: alle paar Monate „Beide behalten“ als ältere Kopie — wer
nach einem versehentlichen Löschen sichert, überschreibt sonst den letzten Stand mit dem Rezept) (`rezeptbuchHtml`, Logik) — lesbar ohne App in
jedem Browser/der Dateien-App (Inhalt nach Kategorien, je Rezept Bilder als data:-Adressen, Zutaten, Überschriften,
Schritte, Notiz, Sterne, Link; druckbar), und unsichtbar dieselbe Sammlung als JSON (`#recipes-sicherung`, `</script>`
im JSON als `\u003c` maskiert). **Jedes Bild steht nur einmal in der Datei** (`img[data-id]`, beim Wiedereinlesen
herausgelesen), PDFs im JSON (`pdf`, Öffnen per kleinem Skript über Blob). **Achtung:** im App-Quelltext muss jedes
`</script>` in diesem Text als `<\/script>` stehen, sonst beendet es das Skript der App (passiert, Seite war leer).
App: Kasten „💾 Sicherung“ unter den Kacheln (bei leerer Sammlung immer). **Zwei Schritte**: „Rezeptbuch erstellen“
(holt Stand und Bilder — dafür hat `/bild/<id>` jetzt `access-control-allow-origin: *`), dann „📤 Rezeptbuch sichern“ —
iOS öffnet die Teilen-Leiste nur direkt nach einem Tippen, nicht nach langem Warten. Ohne Teilen-Leiste Download.
**Wiederherstellen** (Datei wählen): nur fehlende Rezepte (nach id) und fehlende Kategorien (samt Kachelbild); Vorhandenes
bleibt unangetastet, zweimal einlesen schadet nicht. Worker `POST /api/wiederherstellen` (409, wenn es die id gibt;
übernimmt Sterne, gekocht, Kochliste, erstellt/geaendert; alte Bild-ids weg), danach Bilder einzeln
`PUT /api/original/…&wieder=1` (lässt `geaendert` stehen) und `&vorschau=1` für das gewählte Vorschaubild.
**Erinnerung** oben auf der Startseite (`sicherungFaellig`): seit der letzten Sicherung (`recipes_gesichert`, je Handy)
etwas geändert und die Sicherung bzw. das älteste Rezept älter als 14 Tage; „Später“ = 3 Tage (`recipes_sicher_spaeter`).
**„📤 Teilen“** im Rezept: `rezeptText` (umgerechnet auf die eingestellte Menge) über `navigator.share({text})` — nur Text,
kein `url` (iMessage ließ sonst den Text weg); sonst Zwischenablage. Am iPhone noch nicht ausprobiert (Teilen der großen
Datei, Öffnen in der Dateien-App).
**Befund vom Nutzer (09.11., Fassung e):** „4 Rezepte, 0.1 MB — 3 Bilder fehlten“. Vermutete Ursache: Safari hatte die Bilder
fürs Anzeigen schon zwischengespeichert (`max-age=86400`, damals ohne CORS-Kopf) und nahm diese Kopie auch für `fetch` —
gesperrt. Seit Fassung f holt `buchBauen` jedes Bild frisch (`?frisch=<Zeit>`, `cache: "no-store"`) und nennt den Grund,
wenn eins fehlt. Ob der Worker zu dem Zeitpunkt schon auf „d“ war, war von hier nicht prüfbar (Proxy sperrt den Worker).

## Papierkorb statt Sicherungs-Erinnerung (27.12.2026, App „27.12.2026 a“, Worker „27.12.2026 a“ — **Worker neu einfügen nötig**)

Vom Nutzer: „Wenn ich den Code eingebe, sind alle Rezepte wieder da — wieso dann noch mal speichern?“ Stimmt für ein verlorenes
Handy; offen war nur versehentliches Löschen. Darum: **14-Tage-Erinnerung ist raus** (`sicherungFaellig` und die zwei Merker
gibt es nicht mehr, was oben dazu steht, ist überholt), das Rezeptbuch bleibt freiwillig. Löschen legt das Rezept 90 Tage in
die Tabelle `papierkorb` (`GET /api/papierkorb`, `POST|DELETE /api/papierkorb/<id>`), Fotos bleiben solange in `originale`.
Aufgeräumt wird beim Ansehen und Löschen, kein Zeitplan; gelöscht werden nur die Fotos, die im Eintrag stehen. Speichert ein
anderes Handy ein gelöschtes Rezept, kommt es samt Fotos zurück. App: Knopf „🗑️ Papierkorb (n)“ neben „Kategorien
bearbeiten“, nur wenn etwas drin ist. Kennt der Worker ihn noch nicht (`KORB === null`), verspricht die App nichts.
Frühere Fassungen eines Rezepts: vorgeschlagen, dann bewusst weggelassen (einfach halten). Umzug in den gemeinsamen Speicher
von Backen/Turnier: geprüft und abgeraten, die Rezepte liegen schon in D1 und brauchen den eigenen Worker (KI, Bring!, Fotos).

## Still selbst aktualisieren (09.11.2026, App Fassung „09.11.2026 g“, nur App)

Vom Nutzer: man wischt die App nicht immer weg, sondern wechselt nur zurück — dann bliebe die alte Fassung (Home-Bildschirm-
Apps laden beim Zurückwechseln nicht neu). Einen Knopf „Neue Fassung laden“ wollte er nicht. Jetzt: war die App **über
30 min im Hintergrund**, holt `neueFassung()` die Seite frisch (`?pruefen=<Zeit>`, `no-store`) und vergleicht `FASSUNG`;
ist sie neuer, `location.replace(…?v=<Fassung>)` (neue Adresse = am Zwischenspeicher vorbei). **Nicht**, solange etwas in
Arbeit ist (`IN_ARBEIT`: Bearbeiten, Neu/Import, Kategorien, Küchenmodus, Rezeptbuch gebaut, fokussiertes Feld). Vorher
merkt sie Ansicht, offenes Rezept, Kategorie und Personenzahl in `sessionStorage` (`recipes_weiter`) und macht nach dem
Laden dort weiter. Test: gleiche Fassung → nichts, Bearbeiten → nichts, neue Fassung → neu geladen, Rezept samt
Personenzahl wieder offen. **Folge für Claude:** `FASSUNG` muss bei jeder Änderung hochgezählt werden — sonst lädt die App
nie neu.

## Zutaten umsortieren (10.11.2026, App Fassung „10.11.2026 a“, nur App)

Vom Nutzer: eine vergessene Überschrift bei den Zutaten konnte nur ganz unten angehängt werden. Knopf **„↕ Reihenfolge
ändern“** im Zutaten-Editor (`sortModus`): Menge, Einheit und ✕ verschwinden, Namen werden schreibgeschützt, jede Zeile
(auch Überschriften) bekommt ↑ ↓ (`PFEILE`, `pfeileAn`, verschiebt im DOM, kein Neuaufbau); „✓ Fertig“ schaltet zurück.
Eigener Modus, weil am iPhone neben Menge/Einheit/Name/✕ kein Platz für zwei Knöpfe ist; Ziehen mit dem Finger verworfen
(kollidiert mit Scrollen). Die Gruppe ergibt sich beim Speichern aus der letzten Überschrift darüber (`editorLesen`).
**Zubereitung bewusst nicht** (vom Nutzer: „brauchen wir nicht“) — dort setzt „+ Überschrift“ an die Schreibmarke.

## Immer auf Deutsch (12.11.2026, Worker Fassung „12.11.2026 a“ — **Worker neu einfügen nötig**)

Befund vom Nutzer: ein englisches Rezept (Osso Buco) kam nicht auf Deutsch an. Wahrscheinliche Ursache: über den
Rezeptdaten einer Webseite stand „(genau übernehmen)“, und „auf Deutsch“ stand nur einmal am Anfang vor viel fremdsprachigem
Material. Jetzt: eigene Regel „SPRACHE: Alles auf Deutsch … Übersetzen, nicht übernehmen“ als erste Regel, Rezeptdaten
„Mengen und Schritte genau übernehmen, aber auf Deutsch übersetzen“, Erinnerung als letzter Satz des Auftrags, Schema
`titel` mit description „auf Deutsch“. Ob es Link, Text oder Bild war, ist offen; am echten Gemini nicht geprüft.
**Danach (12.11., Worker „12.11.2026 b“):** auf Deutsch kam es, aber Osso Buco (Link, Jamie-Oliver-Nachkochseite) mit
**gekürzten Schritten** (Würzen, Bratzeit, Fett abgießen, Einkochen fehlten), **ohne Gruppe „Gremolata“** (Nutzer musste sie
selbst einfügen), „1 Handvoll Zitronen zest“ und doppelte Angaben wie „(ca. 3.3 lbs / 1.5 kg)“. Ursachen: Auftrag sagte
„Schritte kurz und klar“ → zusammengefasst; bei Links bekam Gemini nur die Rezeptdaten (JSON-LD), die oft eine Kurzfassung
ohne Zutatengruppen sind. Jetzt: bei JSON-LD geht zusätzlich der sichtbare Seitentext mit (`seite.seitentext`, 30 000
Zeichen; Mengen aus den Daten, Gruppen und vollständige Schritte aus dem Text); Auftrag: Schritte VOLLSTÄNDIG übersetzen,
nichts weglassen; jede Zutat eines Abschnitts bekommt die gruppe (auch die erste); metrische Angabe vorhanden → kein
hinweis; Stück + Gewicht → Gewicht, Stück in den hinweis; Schale/Saft → Frucht als Zutat. **Fassung c:** die drei Gremolata-Zutaten fehlten ganz (Nutzer trug sie selbst ein) →
Regel „ALLE Zutaten aus ALLEN Abschnitten … fehlt in den Rezeptdaten etwas, gilt der Seitentext“. **Mit c am echten Gemini:**
Schritte jetzt vollständig (21 statt 8), aber Abschnitts-Überschriften blieben englisch und die Anrede wechselte
(„Heizen Sie …“ / „Hacke …“). **Fassung d:** Überschriften ausdrücklich übersetzen (mit Beispiel), Schritte im Infinitiv
ohne Anrede wie im Kochbuch („Den Backofen auf 180 °C vorheizen.“) — Claudes Wahl, dem Nutzer gesagt.

## Memo vom Nutzer, für später (08.11.2026) — 1, 4, 5, 6 am 09.11. gebaut (siehe oben); 2 und 3 vom Nutzer erledigt („wenn es sie gibt, ist so ok“, 09.11.) — nur bauen, wenn er etwas vermisst

1. **Rezeptkategorien** (z. B. Vorspeise, Hauptgericht, Dessert, Backen; Filter in der Liste). Die KI könnte beim Import
   eine vorschlagen. **Vom Nutzer (09.11.): die Kategorien selbst sollen editierbar sein** (eigene anlegen, umbenennen,
   löschen) — also eine gemeinsame Kategorienliste auf dem Server, nicht fest im Code; beim Löschen einer Kategorie
   fragen, was mit ihren Rezepten passiert.
   **Gestaltung (vom Nutzer, 09.11.):** Startseite = **Kacheln je Kategorie** (Name + kleines Bild), Tippen öffnet die
   Rezeptliste dieser Kategorie. Vorschlag dazu (dem Nutzer so gesagt): Bild der Kachel automatisch = Vorschaubild des
   neuesten Rezepts der Kategorie, beim Bearbeiten der Kategorie durch ein eigenes Bild aus der Mediathek ersetzbar
   (gleicher Weg wie Punkt 6); ohne Bild ein Pop-Art-Symbol/Emoji. Dazu eine Kachel „Alle Rezepte“ und die Suche oben
   über allen Kacheln.
2. **Suche** — gibt es schon (Titel und Zutaten, Wörter mit Leerzeichen = alle müssen passen); was dem Nutzer fehlt,
   vor dem Bauen erfragen (Kategorien? Filter wie „schnell“, „vegetarisch“? Suche in Schritten/Notiz?).
3. **Rezept von Hand eingeben** — „+ Rezept → Von Hand eintippen“ gibt es schon (gleicher Editor wie die KI-Vorschau);
   vor dem Bauen erfragen, was fehlt oder unklar ist (vielleicht: Knopf ist zu versteckt).
4. **Rezept-/Küchenmodus** — großes Schritt-für-Schritt-Bild beim Kochen, Bildschirm bleibt an (Wake Lock), Timer aus
   dem Text („10 Minuten“), Zutaten zum Abhaken; Vorbild: Küchenmodus der Pizza- und Brot-App.
5. **Nur einen Link einsetzen, Gemini macht das Rezept daraus.** Stand und Einschätzung (dem Nutzer so gesagt):
   **YouTube-Links gehen schon** (der Worker gibt sie Gemini als Video, `YOUTUBE`). **Rezept-Webseiten** (Chefkoch,
   ZDF, Blogs) sind gut machbar: der Worker holt die Seite und liest zuerst das eingebettete schema.org/Recipe-JSON
   (fast alle Rezeptseiten haben es, genau, ohne KI-Raterei), sonst gibt er den Seitentext an Gemini; das Original wäre
   dann der Link. **Instagram/Facebook/TikTok-Links gehen nicht** — die Plattformen sperren Server ohne Anmeldung
   (am 08.11. geprüft: Facebook 403), dort bleiben Bildschirmaufnahme oder Beschreibungstext.
   **Befund vom Nutzer (08.11., spät):** Link https://yummix.fr/gateau-royal-thermomix/ ins Textfeld → „Rezept“ kam,
   aber **ohne Mengen, obwohl sie auf der Seite stehen**. Erklärung: Der Worker ruft Webseiten **gar nicht ab**, Gemini
   bekommt nur den Link als Text und hat das Rezept aus dem Namen/eigenem Wissen nachgebaut; die Mengen ließ es weg, weil
   der Auftrag Erfinden verbietet. Gefährlich, weil es wie gelesen aussieht. Beim Bauen von Punkt 5: Seite im Worker holen
   (schema.org/Recipe zuerst, sonst Seitentext an Gemini) oder Geminis `url_context`-Werkzeug; bis dahin sollte ein
   reiner Webseiten-Link ohne Inhalt in der Vorschau einen Warnhinweis bekommen. Mit diesem Link testen.
6. **Vorschaubild ändern** (vom Nutzer, 09.11.): beim Bearbeiten das Vorschaubild austauschen oder entfernen und ein Bild
   aus der Mediathek wählen (`<input type="file" accept="image/*">`, App verkleinert, als Original mit Merkmal „Vorschau“
   speichern). Dafür braucht der Worker: Original löschen (`DELETE /api/original/<rezept>/<id>`) und festlegen, welches
   Bild die Vorschau ist (z. B. `rezept.vorschau = <id>`; ohne Angabe wie heute das erste Foto). Geht damit auch für
   alte Rezepte ohne Original und als Ersatz, falls das Standbild aus dem Video am iPhone nicht klappt.

## Familien-Code zeigen (vom Nutzer, 27.12.2026, App „27.12.2026 b“, Worker unverändert)

Der Nutzer hatte den Code vergessen. Knopf „🔑 Familien-Code zeigen“ unten auf jeder Seite (`codeAuf`, `codeZ`), nur wenn das Handy
angemeldet ist; zeigt den in `recipes_code` gespeicherten Code, erst auf Tippen, mit Kopieren. Kennt kein Handy ihn mehr: neues Secret
`FAMILIEN_CODE` bei Cloudflare setzen, danach jedes Handy neu anmelden; die Rezepte bleiben.
