# VERMONT – Analyse & Designkonzept

Stand: 17. Dezember 2026 · Grundlage: Live-Theme „VERMONT – Überarbeitung (Entwurf)“, 44 Produkte, 10 Kollektionen, Menüs und Seiten (per Shopify-Admin und Vorschau-Screenshots geprüft).

---

## Phase 1 – Bestandsaufnahme

### Was bereits gut funktioniert (bleibt erhalten)
- **Farbwelt:** warmes Kalkweiß (#F7F5F0), Erdbraun (#39332C), Sand. Ruhig und hochwertig. Hier braucht es keinen Neustart.
- **Typografie:** Cormorant (Serif) für Überschriften und Inter für Text. Das Paar passt zur Marke.
- **Texte:** Die Produkttexte sind ehrlich, ruhig und auf Deutsch („Streichholz an, Licht aus, durchatmen“). Das ist die stärkste Markenressource.
- **Rechtliches & Vertrauen:** MwSt.-Hinweis, Widerruf, GPSR-Angaben, ehrlicher Weihnachts-Lieferhinweis. Keine Fake-Bewertungen, keine Countdown-Tricks.
- **Struktur:** klare Kategorien (Abendritual, Duft & Aroma, Massage, Gesicht & Schlaf, Geschenkideen) plus Geschenk-Kollektionen nach Budget.
- **Produktdaten:** Metafelder für Material & Maße, Lieferumfang und Anwendung sind schon angelegt. Darauf baut das neue Produktseiten-System auf.

### Schwachstellen

**Startseite**
1. Der Hero wiederholt das Logo („VERMONT“ steht schon im Header) und zeigt kein Produkt. Der Button sitzt *unter* dem Bild in einem leeren Streifen.
2. 16 Sektionen sind angelegt, 11 davon aktiv. Die Seite ist zu lang und wiederholt sich: „Unsere Auswahl“ und „Geschenkideen“ zeigen dieselben vier Produkte (Travertin-Tablett, Diffuser, Kerzenhalter, Geschenkset).
3. Die Kategorie-Kacheln sind zu klein (5 nebeneinander, etwa 200 px). Sie wirken wie Thumbnails, nicht wie Einstiege in Welten.
4. Im Highlight-Block steht das 16:9-Bild des Lotus-Räucherbrunnens als kleines Querformat in einer weißen Karte. Das wirkt unfertig.
5. Zu viele Gestaltungsmuster, die nach Vorlage oder KI aussehen: Eyebrows über jeder Sektion (KURATIERT, UNSER HIGHLIGHT, UNSERE PHILOSOPHIE …), nummerierte 4-Schritte-Anleitung, ständiger Wechsel von Creme und Beige.
6. In der Ankündigungsleiste kommt „Geschenkideen für mehr Ruhe“ doppelt vor.

**Produktkarten & Kollektionen**
7. **Uneinheitliche Bildsprache (größtes optisches Problem):** helle Studiobilder neben dunklen und knallbunten Lieferantenfotos (Räucherkegel, Aromaöl auf Gelb, Mandala-Dosen der Duftkerze). Beim Flammen-Diffuser ist sogar der Text „Black“ ins Bild eingebrannt.
8. Ein Herz-Icon auf jeder Karte und ein großer Abstand zwischen Titel und Preis machen das Raster unruhig.

**Produktseite (vor der Überarbeitung)**
9. Der Kaufbereich war überladen: runder Button, Herz, lila Shop-Pay-Button, „Weitere Zahlungsmöglichkeiten“, Liefer-Box mit Weihnachtshinweis, drei Trust-Icons. Alles war gleich laut.
10. Über dem Titel stand die falsche Kategorie (der Diffuser lief unter „Abendritual“).
11. Die Vorschaubilder waren klein und vertikal. Unter der Galerie blieb auf dem Desktop viel leere Fläche.
12. Der „Im Detail“-Bereich bleibt bei Produkten ohne Detailbild als leere Fläche stehen (z. B. Pilzlampe).
13. „Das könnte dir auch gefallen“ lädt verzögert, deshalb sieht man graue Platzhalter.

**Mobil**
14. Die untere App-Leiste (Start, Suche, Kategorien, Warenkorb) ist gut für den Daumen. Sie liegt aber an derselben Stelle wie die Sticky-Kaufleiste der Produktseite. Das prüfe ich auf einem echten iPhone, bevor ich weiterbaue.

**Technik & Daten**
15. Für die Animationen werden GSAP und ScrollTrigger geladen (etwa 118 KB). Das meiste davon geht mit CSS und IntersectionObserver deutlich leichter.
16. Im Shop liegen bereits **20 Themes**, das Maximum. Shopify lässt deshalb keine weitere Kopie zu.
17. Kleinigkeiten in den Daten: In der Beschreibung von „Geschenkideen“ fehlt ein Leerzeichen („…wichtig sind.Nach Budget“). Die Kollektion „Startseite“ enthält nur 1 Produkt.

---

## Phase 2 – Designkonzept „Stille als Luxus“

**Idee:** VERMONT verkauft keine Gegenstände, sondern Minuten der Ruhe. Die Gestaltung macht genau das sichtbar: viel Luft, ein Gedanke pro Bildschirm, das Produkt im Mittelpunkt, nichts drängelt.

### Designsystem
| Element | Festlegung |
|---|---|
| Hintergrund | Kalkweiß #F7F5F0 |
| Produkt-Bühne | Stein #EEECE7 (einheitliche Fläche hinter jedem Produktbild) |
| Text | Tinte #29251F, Abstufungen über Deckkraft statt neuer Farben |
| Akzent | Erde #39332C, nur für Kauf-Buttons und aktive Zustände |
| Überschriften | Cormorant, Gewicht 500, enge Laufweite, nie fett |
| Fließtext/UI | Inter 400/500, 14–16 px |
| Buttons | eckig (2 px Radius), dunkel, volle Breite auf Produktseiten; sekundär als unterstrichener Textlink |
| Bildsprache | warmes, seitliches Licht, Naturmaterialien, ein Objekt pro Bild, ruhige Flächen |
| Bewegung | langsames Einblenden (0,8 s), Bilder setzen sich von 1,04 auf 1, Hover-Zoom höchstens 1,03, eine einzige „Signatur-Animation“ im Hero |
| Verboten | Herz auf jeder Karte, Eyebrows über jeder Sektion, nummerierte Abschnitte, Schatten, mehr als zwei Schriften |

### Startseite – schlank, 6 Bereiche
1. **Hero „Atemfenster“ (MotionSites):** Der Schriftzug V E R M O N T steht ruhig auf Kalkweiß. Zwischen zwei Buchstaben öffnet sich eine feine Linie langsam zu einem Bogenfenster (das Bogen-Motiv kennt man schon aus euren Bildern) und gibt eine Kerzenlicht-Szene frei. Dazu eine Zeile: „Atme aus. Spür die Ruhe.“ und ein Button „Rituale entdecken“. Die Animation entspricht einem Atemzug (etwa 2 s). Auf dem Handy öffnet sich das Fenster vertikal. Wer „weniger Bewegung“ eingestellt hat, sieht sofort das fertige Bild.
   Vorlage: MotionSites-Design „Wild Pil“ (https://motionsites.ai/?prompt=wild-pill-hero), adaptiert auf VERMONT.
2. **Vier Rituale:** große Kacheln für Abend, Duft, Massage und Schlaf, 2×2 auf dem Handy, über die ganze Breite auf dem Desktop.
3. **Lieblingsstücke:** eine Reihe mit 4 Produkten, ohne Doppelung.
4. **Editorial-Block „Kleine Rituale, große Wirkung“:** ein großes Bild, drei Sätze, ein Link.
5. **Schenken nach Budget:** drei ruhige Kacheln auf die bestehenden Kollektionen unter 20 €, 20–40 € und ab 40 €.
6. **Über VERMONT:** kurz und persönlich, danach der Footer.
Entfallen sollen der Highlight-Kasten, das doppelte Produktraster, die 4-Schritte-Anleitung und die deaktivierten Altsektionen.

### Kollektionen
Raster mit 2 Spalten (Handy), 3 (Tablet) und 4 (Desktop). Bildfläche in Stein #EEECE7, Titel und Preis direkt darunter, Herz nur beim Hover. Ein Filter-Button und die Sortierung in einer Zeile.

### Produktseiten – **umgesetzt als Entwurf** (siehe unten)

### Bildsprache – wichtigster Hebel
Die Bilder werden nicht künstlich verändert, damit das Produkt nicht verfälscht wird. Empfehlung: Bei 8 bis 10 Produkten das **erste** Bild durch ein eigenes, ruhiges Foto auf hellem Stein oder Leinen ersetzen. Kandidaten sind Räucherkegel, Aromaöl, Duftkerze, Flammen-Diffuser, Räucherbrunnen „Wasserfall“ und Räucherstäbchen-Set. Die Lieferantenbilder bleiben weiter hinten in der Galerie.

---

## Phase 3/4 – Was bereits gebaut ist: Produktseite im HALDEN-Prinzip

Nach deiner Referenz („The Verdant“, HALDEN), für **alle Produkte** gleichzeitig:
- **Großes Produktbild** auf ruhiger Stein-Fläche, auf dem Handy randlos über die volle Breite, wischbar.
- **Schmale Linien-Indikatoren** statt Punkten und Mini-Vorschaubildern.
- **Serif-Titel und Preis** klar untereinander, darunter klein und rechtlich korrekt „inkl. MwSt., zzgl. Versand“.
- **„Farbe: Schwarz“** mit **runden Farbfeldern**. Die Farbnamen bleiben für Screenreader lesbar. Dafür habe ich Farbfelder für Holz, Salbeigrün, Messing-Gold, Kupfer, Nachtblau, Aubergine und Sand ergänzt.
- **Andere Optionen** (Duft, Größe, Menge …) als **eckige Buttons**. Die gewählte Option wird dunkel.
- **„Maße ansehen“** rechts neben der letzten Option (wie „Case Guide“). Der Link erscheint nur, wenn das Produkt echte Maß-Angaben hat, und öffnet direkt den Bereich „Material & Maße“.
- **Ein breiter dunkler Button „In den Warenkorb“**, ohne Icon und ohne Herz daneben.
- **Darunter eine ruhige Zeile:** „Lieferzeit: 7–14 Werktage. Kostenloser Versand ab €80.“ plus „Fragen zum Produkt? Schreib uns“. Die Werte kommen automatisch aus den Theme-Einstellungen, Text und Link sind im Editor änderbar.
- Danach die kurze Einführung und die aufklappbaren Bereiche (Beschreibung, Material & Maße, Lieferumfang, Anwendung, Versand & Rückgabe, FAQ, Produktsicherheit).
- **Ausgeblendet** (im Editor jederzeit wieder einschaltbar): Kategorie über dem Titel, „Auf Lager“, Liefer-Box, Trust-Icons und der Express-Checkout-Button. Shop Pay, Apple Pay und PayPal stehen an der Kasse weiter zur Verfügung.
- Alles hängt an einem Schalter: **Produktinformationen → „Editorial-Layout“**.

**Status:** Gespeichert im neuen, **unveröffentlichten** Theme „VERMONT – Redesign (Entwicklung)“. Der Live-Shop ist unverändert, und nichts ist veröffentlicht.

---

## Nächste Schritte (deine Entscheidung nötig)
1. ~~Sichere Entwicklungskopie~~ – erledigt: „VERMONT – Redesign (Entwicklung)“. Alle weiteren Arbeiten passieren nur dort.
2. **Hero „Atemfenster“** als MotionSites-Prototyp bauen, danach die schlanke Startseite.
3. **Kollektionsseiten** auf das neue Kartensystem umstellen.
4. **Bilder:** Liste der 8 bis 10 Produkte, deren erstes Bild ausgetauscht werden sollte.

---

## Stand 17. Dezember 2026 (abends)

- **Live:** „VERMONT – Redesign (Entwicklung)“ mit der neuen Produktseite.
- **Veröffentlicht (live):** die neue Startseite.
  - **Hero „Atemfenster“:** Zwischen VER und MONT öffnet sich eine Linie zu einem Bogenfenster mit der Kerzennische. Danach blenden die Zeile „Atme aus. Spür die Ruhe.“ und der Button ein. Die Animation läuft nur mit CSS, ohne JavaScript, und berücksichtigt „weniger Bewegung“.
  - **„Finde dein Ritual“:** 4 Kacheln im Hochformat (Abendritual, Duft & Aroma, Massage, Gesicht & Schlaf).
  - **„Lieblingsstücke“:** 4 Produkte. Das doppelte Raster „Geschenkideen“ ist entfernt.
  - **„Kleine Rituale, große Wirkung“:** jetzt mit dem Diffuser-Bild.
  - **„Schenken nach Budget“:** neue Typo-Liste auf die drei Budget-Kollektionen, mit echter Produktanzahl.
  - **„Ruhe beginnt im Kleinen“** (Über VERMONT).
  - **Ausgeblendet (nicht gelöscht):** alter Hero, Highlight-Kasten, Weihnachts-Block, 4-Schritte-Anleitung, FAQ.
  - **Produktkarten:** Steinfläche hinter den Bildern. Das Herz erscheint auf dem Desktop erst beim Hover.
- **Kollektionsseiten (live):** Bildband oben, Titel und Beschreibung ruhig darunter auf Creme statt weißer Schrift auf abgedunkeltem Bild. Mehr Luft im Produktraster.
- **Produktseite (live):** Bei Produkten ohne Story-Überschrift bleibt keine leere Fläche mehr.
- **Mobil:** Die Sticky-Kaufleiste sitzt laut Code automatisch über der App-Leiste. Auf einem echten iPhone ist das noch nicht geprüft.
- **Buttons (live):** überall eckig (2 px), passend zur Produktseite.
- **Produktseite mobil (live, 20:41):** Optionen wie Duft oder Größe stehen in zwei gleich breiten Spalten. Farben bleiben runde Farbfelder.
- **Produktbilder (live):** Bei 5 Produkten steht ein vorhandenes, ruhigeres Bild jetzt an erster Stelle: Duftkerze, Lotus-Räucherbrunnen, 3D-Schlafmaske, Flammen-Diffuser, Zen-Räucherstäbchenhalter. Nur die Reihenfolge wurde geändert, nichts wurde gelöscht.
- **Empfehlungen geprüft (live):** Alle 36 Produkte liefern 4 Empfehlungen.
- **Offen:**
  - Eigene Fotos für Mund-Pflaster, Augenmassage-Stift und Akupressur-Set.
  - Sticky-Kaufleiste und App-Leiste auf einem echten iPhone prüfen.
  - „Das könnte dir auch gefallen“ zeigt im Screenshot nur Platzhalter. Live prüfen, ob die Produkte nachladen.
- **Rückweg:** Das alte Theme „VERMONT – Überarbeitung (Entwurf)“ liegt unveröffentlicht im Shop und lässt sich jederzeit wieder veröffentlichen.

---

## Startseite – Premium-Überarbeitung (18. Dezember 2026)

Gespeichert im Live-Theme, wartet auf Veröffentlichung. Der Grundeffekt (Hero „Atemfenster“) bleibt unverändert.

- **Hero:** „Atme aus. Komm bei dir an.“, neuer Text, Button „Die Welt von VERMONT entdecken“. Größere, klarere Überschrift. Auf dem Handy ist der Hero kompakter, sodass der Button ohne Scrollen sichtbar ist.
- **Kategorien:** wieder 5 (Abendritual, Geschenkideen, Massage, Duft & Aroma, Gesicht & Schlaf). Desktop 5 Hochformate, Handy 1 große und 4 kleine Kacheln.
- **Unsere Favoriten:** ruhigere Karten, Preis in der Grundschrift.
- **Lotus-Räucherbrunnen:** neue Section „Produkt-Kampagne“ mit großem Bild, kurzem Text, echtem Preis und einem Button. Die alte Highlight-Section ist ausgeblendet, nicht gelöscht.
- **Philosophie:** „Ruhe beginnt mit kleinen Momenten.“ mit den drei Werten.
- **Inspiration:** „Dein Zuhause. Dein Rückzugsort.“ als ganzjähriges Bildband. Es ist die frühere Weihnachts-Section, weiterhin austauschbar.
- **Geschenke:** „Schenken nach Budget“ dient der Orientierung. „Kleine Aufmerksamkeiten“ zeigt 4 konkrete Geschenke, ohne die Produkte aus „Unsere Favoriten“ zu wiederholen (neue Einstellung „Doppelte Produkte vermeiden“).
- **Abendritual:** kompakt in vier Schritten, mit Sicherheitshinweis.
- **Über VERMONT:** „Eine Marke. Eine Idee. Mehr Ruhe im Alltag.“
- **Vertrauen:** sachliche Leiste mit Versand, Widerruf, Zahlung und Kontakt. Keine Bewertungen, da keine echten vorliegen. Die alte Bewertungs-Section mit Beispielnamen bleibt ausgeblendet.

## Mobile Startseite (18. Dezember 2026, live)

- **Hero:** Das Bogen-Interieur liegt als Hintergrundbild hinter dem Hero, mit heller Schicht für die Lesbarkeit. Am Handy steht der Schriftzug VER + Bogenfenster + MONT in einer Zeile. Die Überschrift bricht nach „Atme aus.“ um, der Button ist kompakt. Im Theme-Editor sind Hintergrundbild, Ausschnitt und Helligkeit einstellbar.
- **Ankündigungsleiste am Handy:** eine wechselnde Nachricht statt eines Laufbands. Am Desktop bleibt das Laufband.
- **Untere Navigation:** Die Felder füllen die volle Breite.
- **Fehler behoben:** Die Vertrauensleiste machte die Seite am Handy breiter als den Bildschirm. Das Bild der Lotus-Kampagne füllt jetzt seinen Rahmen.
- **Übrige Sections am Handy:** niedrigere Bilder, ruhigere Produktkarten ohne Schnellansicht-Icon, vollständige Produktnamen, Abendritual linksbündig, Vertrauensleiste 2×2, Footer-Links zweispaltig.
- **Getestet:** 320, 375, 390 und 430 px im Live-Shop.

## Premium Brand Experience – Feinschliff Shop-Seiten (18.12.2026)

Prüfung: Kategorieseite, Produktseite, Warenkorb-Drawer, Warenkorbseite, Menü und Suche auf 320/390/820/1440 px. Keine Seite ist breiter als der Bildschirm.

Gespeichert im Theme (wartet auf Veröffentlichung):
- Filter und Sortierung auf dem Handy in einer Zeile (große Tippflächen, Beschriftung „Sortieren“ bleibt für Screenreader erhalten).
- Upsell-Button im Warenkorb läuft nicht mehr aus seinem Rahmen; ruhigere Abstände.
- Konfetti beim Hinzufügen zum Warenkorb abgeschaltet (Theme-Einstellung, jederzeit wieder einschaltbar).
- Fehlendes Leerzeichen „Inkl. MwSt. Versand wird an der Kasse berechnet.“ ergänzt.
- Suchergebnisse für Seiten: Absätze laufen nicht mehr zusammen („Kleinen Hallo“).
- Buttons: dezenter Schatten beim Darüberfahren, kurzes Eindrücken beim Klick; aus bei „Bewegung reduzieren“.

Geprüft und unverändert gelassen:
- Mengenrabatt-Hinweis auf der Produktseite stimmt (aktive automatische Rabatte 15 % ab 2, 20 % ab 3 Stück).
- Galerie auf dem Desktop ist bereits mitlaufend (sticky), Produktkarten zeigen beim Darüberfahren schon ein zweites Bild.

## Hero-Schriftzug „Licht im Bogen“ (18.12.2026)

Auf Wunsch entfernt: das Bild im Schriftzug VERMONT (kein Ersatzbild, keine Bildmaske). Die Einstellungen „Fensterbild“ und „Fokus“ sind aus dem Hero-Abschnitt entfernt; die Bilddatei selbst bleibt in den Shop-Dateien.

Neuer Effekt (nur CSS, kein JavaScript):
- Schriftzug als geschlossenes Wort in Cormorant, Verlauf Anthrazit → warmes Umbra wie vertiefter Stein, feine helle Unterkante, weicher Schatten.
- Erscheinen: Laufweite zieht sich von weit auf normal zusammen, Unschärfe löst sich; danach ein einzelner warmer Lichtreflex durch die Buchstaben.
- Haarfeiner Rundbogen in Sand (#B8A58A) steigt hinter dem Wort auf und läuft über den Buchstaben aus (inspiriert von beleuchteten Travertin-Bögen).
- Warmer, sehr leiser Lichthof hinter dem Wort.
- „Bewegung reduzieren“: sofort Endzustand.
- Hintergrundbild lädt jetzt mit hoher Priorität (vorher das Bild im Schriftzug).

Getestet mit Playwright: 375, 390, 430, 820, 1440 px – kein horizontales Scrollen, Schriftzug vollständig sichtbar.

## Referenzbilder umgesetzt (18.12.2026)

Referenzen des Kunden: Travertin-Spa mit beleuchteten Bögen, Interior-Hero mit Bogenfenster („Scroll to Discover“), Mobile-Shop mit kursiven Serifen-Akzenten. Daraus abgeleitet, nicht kopiert:
- Rundbogen als durchgehende Bildsprache: Kategorien (Desktop) als Bogenreihe, „Ruhe beginnt mit kleinen Momenten“ und „Eine Marke. Eine Idee.“ mit Bogenabschluss; am Handy flacherer Bogen.
- Hero: zweiter Satz kursiv („Atme aus. *Komm bei dir an.*“, echte Cormorant-Kursive wird jetzt geladen); dezenter Scroll-Hinweis „Entdecken“ nur auf großen Bildschirmen (im Editor änderbar oder leer = aus).
- Produktseiten: Akkordeon-Titel in Cormorant statt grauer Systemschrift; Farbfelder heben sich beim Darüberfahren minimal.
- Bildprüfung: Diffuser-Foto stand zweimal auf der Startseite (Kategorie + Markenabschnitt) → Markenabschnitt zeigt jetzt das vorhandene Bild mit Kerzen, Steinen und Duftstäbchen.
- Neues Bild vom Kunden (Travertin-Spa mit beleuchteten Bögen) als „vermont-travertin-boegen.jpg“ hochgeladen und im Abschnitt „Dein Zuhause. Dein Rückzugsort.“ eingesetzt (vorher Wohnzimmerbild 7A4CB3CA, bleibt in den Dateien). Auflösung nur 800 px – größere Version wäre besser.

## Finaler Qualitätsdurchgang (18.12.2026)

Automatisierter Test (Playwright, live): 64 Seiten (36 Produkte, 10 Kollektionen, 8 Seiten, Rechtstexte, Warenkorb, Suche) auf 390 px und 1440 px.
- Alle Seiten Status 200, keine JavaScript-Fehler, kein horizontales Scrollen, keine fehlenden Bilder, je genau eine H1, Meta-Beschreibung überall vorhanden.
- 362 interne Links geprüft: keiner defekt.
- Kaufweg: Variante wählen → Warenkorb (richtige Variante, richtiger Preis) → „Zur Kasse“ leitet korrekt an den Shopify-Checkout weiter (Checkout-Seite selbst aus der Testumgebung nicht erreichbar).
- Behoben: 5 Stimmungsbilder ohne Alt-Text (Startseite, Über Vermont) → Bildbeschreibungen ergänzt.

Braucht Eingabe des Shopbetreibers (nicht selbst geändert, da Rechtstexte bzw. Zusagen):
- Widerrufsbelehrung bricht mitten im Satz ab („…spätestens binnen vierzehn“). Es fehlen Rücksendepflicht, Rücksendekosten, Wertersatz und Muster-Widerrufsformular.
- AGB nennen die Domain „vermont-rituale.com“, verbunden ist nur vermont-8872.myshopify.com.
- Antwortzeit uneinheitlich: Kontaktseite „innerhalb von 24 Stunden“, Kontakt-Richtlinie und Vertrauensleiste „1–2 Werktage“.
- Impressum: ggf. UID-Nummer / GISA-Zahl / Gewerbebehörde ergänzen, falls zutreffend.

## Motion-Pass (Premium Visual Experience)
- Hero: Hintergrund in eigener Ebene mit sehr leichtem Parallax (GSAP, bestehendes motion.js, Faktor 0.14) plus langsamem Zoom 1 → 1.045 über 38 s.
- Hero-Texte gestaffelt: Überschrift 1.25 s, kursiver Akzent „Komm bei dir an.“ 1.55 s, Untertitel 1.85 s, Button 2.05 s (fade + 16 px + leichter Blur).
- Bild-Hover (nur Geräte mit Maus): Zoom 1.035, 1.4 s, gleiche Kurve auf Kategorien, Story-, Über-uns- und Saisonbildern. Pfeil in Textlinks rückt 4 px.
- Akkordeons (Produktseite, FAQ): Inhalt blendet weich ein.
- Warenkorb-Zähler pulsiert kurz nach „In den Warenkorb“ (ein Listener auf cart:added).
- prefers-reduced-motion: alle neuen Animationen aus.

## Klares Kachel-Design (27.12.2026, live)
- Neue Datei `assets/design.css`, geladen nach app.css. Zum Abschalten die eine Zeile in `layout/theme.liquid` entfernen.
- Überschriften in Inter 600; VERMONT-Schriftzug, Logo und Unterschrift bleiben Cormorant (`--font-serif`).
- Abschnitte und Bilder als runde Kacheln, Pillen-Knöpfe, Header/Filterleiste/Kaufleiste im Milchglas-Look. Die Rundbögen an Bildern sind damit ersetzt.
- Hintergrund: zwei weiche Sand-Lichtflächen, 24 s und 30 s, nur transform; aus bei prefers-reduced-motion.
- Produktkarten: warmer Studioton hinter Freistellern (mix-blend-mode: multiply).
- Footer-Schriftzug mittig (Scroll-Drift entfernt), Cursor-Effekt aus.
- Sicherung: Theme 212048249172 „VERMONT – Sicherung vor Premium-Pass (20.12.2026)“.

## Sortierung „Alle Produkte“ (27.12.2026, live)
- Automatische Kollektion „Alle Produkte“ (742583042388, Adresse `/collections/all`, Regel Preis > 0, manuelle Reihenfolge) ersetzt die eingebaute Shopify-Seite.
- Reihenfolge: Travertin und Keramik, dann Textilien, Holz und Deko, Duft, zuletzt Massage und Gesicht. Neue Produkte kommen automatisch dazu und lassen sich im Admin verschieben.
- Rückgängig: Kollektion löschen, dann gilt wieder die alphabetische Standardseite.

## Ruhigere Hauptbilder (27.12.2026, live)
- Seifenspender aus Travertin und Schlanke Vase aus matter Keramik: neues erstes Bild ohne Maßlinien. Entfernt wurden nur Linien und Zahlen im Hintergrund, das Produkt ist unverändert. Das Original mit den Maßen bleibt als zweites Bild. Auch das Variantenbild (Warenkorb) zeigt das ruhige Bild.
- Offen: Im Foto des Seifenspenders ist oben links schwach ein fremdes Logo zu sehen; Nutzungsrecht mit dem Lieferanten klären oder eigenes Foto machen.
