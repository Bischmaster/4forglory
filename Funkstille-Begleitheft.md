# Funkstille: Begleitheft (Fassung 3.6)

`Funkstille.html` herunterladen und in einem aktuellen Desktop-Browser öffnen (Doppelklick genügt). Beim Start wird Three.js 0.160.0 aus dem Netz geladen, für Online-Runden zusätzlich PeerJS 1.5.5.

## 1. Steuerung

| Aktion | Tastatur und Maus | Tastatur rechts | Gamepad |
|---|---|---|---|
| Bewegen | W A S D | ↑ ↓, seitlich K L | linker Stick |
| Umsehen | Maus | ← →, hoch Ü, runter Ä | rechter Stick |
| Schießen | Linksklick | Eingabe | rechter Abzug |
| Zielen / Minenart | Rechtsklick | # | linker Abzug |
| Springen | Leertaste | - | A / Kreuz |
| Laden / Kern ablegen | R | . | X / Quadrat |
| Waffe vor, zurück; im Zielfernrohr Zoom | Mausrad | + und Ö | Schultertasten |
| Fernzünder | F | P | B / Kreis |
| Taschenlampe | T | O | Steuerkreuz hoch |
| Leise gehen | Umschalt links | , | linken Stick drücken |
| Ducken | C halten | Umschalt rechts halten | rechten Stick drücken (an und aus) |
| Waffe wegwerfen | Q | ß | Steuerkreuz runter |
| Pause | Esc | Esc | Start |

Alle Tasten lassen sich unter Einstellungen → Tasten ändern. Die Zifferntasten wählen Waffen direkt. Zwei Uzis führst du beidhändig, dann ohne Zielmodus.

### Echte Waffennamen und neue Kartenwahl (Fassung 3.6)

Die Waffen heißen jetzt nach echten Vorbildern. An Schaden, Feuerrate und Aussehen hat sich nichts geändert.

| Bisher | Jetzt | Art |
|---|---|---|
| Lerche 9 | Glock 17 | Pistole |
| Falter 7 | Walther PPK | Schallgedämpfte Pistole |
| Wespe | Uzi | Maschinenpistole |
| Kormoran | M4A1 | Sturmgewehr |
| Dachs 12 | Remington 870 | Schrotflinte |
| Reiher | AWM | Scharfschützengewehr |
| Kröte | M79 | Granatwerfer |
| Dorn, Igel, Narwal, Milan | Wurfmesser, Mine, Harpune, Dolch | |

AK-47, Kar98 und Golden Gun hießen schon so. Wenn dir ein anderer Name lieber ist: Er steht oben in der Datei in der Tabelle `WAFFEN` bei `name` und `art`.

**Kartenwahl:** Statt der gezeichneten Grundrisse zeigt jede Karte jetzt eine Aufnahme aus dem Spiel. Die sechs Karten stehen als große Bildkacheln in zwei Spalten, der Name liegt auf dem Bild, die gewählte Karte ist orange umrandet und hell, die anderen sind leicht abgedunkelt. Die Beschreibung der gewählten Karte steht unter den Kacheln. Die Bilder stecken in der Spieldatei, es wird nichts nachgeladen.

### Sechste Karte: Flughafen Windrose (Fassung 3.5)

Ein verlassener Flughafen: links und hinten das Terminal mit zwei Etagen, davor das Vorfeld mit einem begehbaren Flugzeug. Die Karte ist 76 × 50 Meter groß wie der Tukanhafen, aber viel enger gebaut: viele kleine Räume, Türen, Ecken und Treppen statt weiter Blicke. Der Grundriss ist eigens für Funkstille entworfen und keiner fertigen Karte nachgebaut.

- **Terminal unten:** Abflughalle mit Schaltern und Abflugtafel, Café, Passage, Kiosk, Dienstgang, Waschräume, Depot, Gepäckhalle, Kontrolle, Warteraum, Büro und Umkleide.
- **Terminal oben:** Galerie über der Halle, Lounge, Technikraum, Verwaltung mit Stellwänden und Vorführraum, Abflugbereich und Leitstand. Drei Treppen führen hinauf.
- **Vorfeld:** Das Flugzeug erreichst du über die Fluggastbrücke aus dem Obergeschoss oder über die Fluggasttreppe. Daneben der Frachtschuppen mit Galerie und ein Irrgarten aus Containern.
- **Ausstattung:** 22 Waffenplätze, 16 Munitionskisten, 6 Westen, 22 Startplätze. Die Harpune liegt hinten in der Flugzeugkabine.

**Die Verstecke.** In acht Verstecken liegt immer dasselbe und kommt nach einer Weile wieder. Bots kennen diese Orte nicht und kommen dort nicht hin, weil sie sich weder ducken noch springen. Im Gun Game bleiben die Verstecke leer.

| Versteck | Was dort liegt | So kommst du hin |
|---|---|---|
| Tresorraum (Terminal unten, Westseite) | Kar98 und Weste | Geduckt (C) durch die niedrige Luke im Dienstgang. Oder oben in der Lounge über den gelben Rand der Bodenluke springen und dich fallen lassen. |
| Frachtraum im Bauch des Flugzeugs | AK-47 und Weste | Auf den gelben Förderwagen springen (auf der Seite, die vom Terminal wegzeigt), die Stufen hoch, dann geduckt hinein. Aufstehen kannst du dort nicht. |
| Beide Tragflächen | Scharfschützengewehr (hinten) und Munition (vorn) | In der Kabine geduckt durch die Notausstiege in der Mitte. Auf die hintere kommst du auch mit einem Sprung von der Fluggasttreppe. |
| Vordach über der Terminalfront | Granatwerfer | Am Westende des Vorfelds von Kiste zu Kiste auf den blauen Container springen, von dort aufs Vordach. |
| Containerstapel im Irrgarten | Munition | Über die Holzkisten neben den Containern nach oben springen. |

Dazu gibt es einen Schleichweg: Über das Gepäckband kriechst du geduckt aus der Halle direkt in die Gepäckhalle.

### Rückstoß verdoppelt (Fassung 3.4)

Bei jedem Schuss zieht der Blick nach oben und zuckt leicht zur Seite. Beides ist jetzt doppelt so stark wie bis Fassung 3.3. Beim Zielen ist es weiterhin rund ein Drittel weniger. Die Streuung bei Dauerfeuer ist unverändert, Bots haben keinen Rückstoß.

| Waffe | Zug nach oben je Schuss | bei Dauerfeuer je Sekunde |
|---|---|---|
| Wespe | 0,37° | etwa 4,8° |
| Kormoran | 0,51° | etwa 4,8° |
| AK-47 | 0,75° | etwa 7,5° |
| Falter 7 | 0,72° | Einzelschuss |
| Lerche 9 | 0,90° | Einzelschuss |
| Golden Gun | 2,0° | Einzelschuss |
| Kar98 | 2,6° | Einzelschuss |
| Dachs 12 | 2,8° | Einzelschuss |
| Reiher | 3,1° | Einzelschuss |

Der Faktor steht oben in der Datei in `REGELN` unter `rueckstoss` (2 = jetzt, 1 = wie früher).

### Neue Waffen und stärkere Kopftreffer (Fassung 3.3)

| Waffe | Art | Schaden Körper / Kopf | Besonderheit |
|---|---|---|---|
| AK-47 | Sturmgewehr | 21 / 59 | Dauerfeuer mit 10 Schuss je Sekunde, 30 im Magazin. Stärker als das M4A1, streut und schlägt aber mehr |
| Kar98 | Karabiner | 68 / tödlich | Repetiergewehr ohne Zielfernrohr, 5 Schuss, ein Schuss alle 1,15 Sekunden. Zwei Körpertreffer oder ein Kopftreffer genügen |

- **Wo:** im Waffenset „Gemischt“ auf jeder Karte, die AK-47 auch in „Automatik“, das Kar98 in „Distanz“. Beide stehen in „Eigene Auswahl“ und im Gun Game, das jetzt 14 Stufen hat.
- **Wählen:** mit dem Mausrad oder den Schultertasten. Die Zifferntasten 1 bis 0 bleiben bei den bisherigen zehn Waffen.
- **Kopftreffer** zählen bei allen Waffen 2,8-fach statt 2,0-fach, also 1,4-mal so viel wie bisher. Die Pistole macht am Kopf jetzt 50 statt 36 Schaden, das Kormoran 45 statt 32.
- Auf den drei kleinen Karten liegt im Set „Gemischt“ dafür keine schallgedämpfte Pistole mehr, sie haben nur neun Waffenplätze.
- Die Formen beider Waffen sind selbst gebaut, die Namen sind die echten Bezeichnungen, wie von dir gewünscht.

### Fünfte Karte: Tukanhafen

Ein verlassenes Fischerdorf in den Tropen, mit 76 × 50 Metern doppelt so groß wie der Dünenhof. Der Grundriss ist eigens für Funkstille entworfen und keiner fertigen Karte nachgebaut.

- **Unten:** Eine Lehmstraße führt vom Westtor über den Dorfplatz mit Brunnen und Marktständen bis zum Kai. Daran liegen Taverne, Kapelle, Fischhalle, Scheune, Werkstatt, drei Hütten und ein Bananenfeld.
- **Oben:** Balkon, Terrasse und Zimmer der Taverne, die Dächer von Fischhalle und Werkstatt, der Heuboden der Scheune und der Wachturm. Ein Steg verbindet Fischhalle und Heuboden über die Straße hinweg.
- **Hafen:** Zwei Stege und ein Schwimmsteg. Das Wasser ist knietief, du kannst hindurchwaten und kommst über zwei Strandtreppen und die Tritte an den Stegen wieder heraus. Auch Bots finden hinaus.
- **Ausstattung:** 20 Waffenplätze, 14 Munitionskisten, 6 Westen, 20 Startplätze, die Harpune liegt auf dem Schwimmsteg.
- **Neu fürs Auge:** Wellblech mit Rostfahnen und geschichteter Fels als eigene Oberflächen, Satteldächer, Wimpelketten im Wind, Geländewagen, Boote, Pfützen auf dem Lehm, Möwen und Falter.
- **Tempo:** Häuser und Felsen stehen so, dass nie das ganze Dorf im Bild ist. Je Bild fällt etwa so viel Arbeit an wie auf dem Dünenhof (Zahlen unter Testergebnisse).
- **Mit vier Spielern** dauert es länger bis zur nächsten Begegnung: Bots kamen auf 8 Abschüsse je Minute, auf dem Dünenhof auf 10.

### Countdown vor jeder Runde

Vor jeder Runde und jeder Revanche läuft ein Countdown von 5 Sekunden, darüber stehen groß der Spielmodus und das Ziel. Solange kannst du dich umsehen, aber niemand kann laufen oder schießen, auch die Bots nicht. Rundenzeit, Startschutz und Fundstücke warten ebenfalls. Bei „Los!“ geht es für alle gleichzeitig los. Bei geteiltem Bildschirm erscheint die Anzeige einmal groß in der Mitte. Online zählt der Gastgeber für alle, Pause hält den Countdown nur ohne Online-Runde an. Die Dauer steht oben in der Datei in `REGELN` unter `vorlauf`.

### Grafik seit Fassung 2.3

- **Sonne:** Schatten von Gebäuden, Pflanzen, Geländern und Figuren haben klare Kanten. Lichtbahnen folgen den echten Öffnungen.
- **Oberflächen:** feine Körnung aus der Nähe, Schmutz am Wandfuß, glattere Kanten.
- **Figuren, Hände, Waffen:** dunklere Falten, Haut und Stoff reagieren unterschiedlich auf Licht.
- **Effekte:** Staub beim Laufen auf Sand und beim Landen, mehr Splitter, Hitzeflimmern auf dem Dünenhof.
- **Einstellung:** „Hoch“ zeigt alles und braucht eine kräftige Grafikkarte. „Niedrig“ behält die Sonnenschatten, aber härter und ohne Lichtbahnen.
- **„Automatisch“ seit Fassung 2.9:** startet auf Stufe 3 von 9 statt ganz oben, misst in Chrome und Edge die Rechenzeit der Grafikkarte, springt gezielt auf die passende Stufe und merkt sie sich für das nächste Mal. Andere Browser tasten sich wie bisher heran.

### Vierte Karte: Dünenhof

- **Einschalten:** Auf der Seite „Wo und wie?“ ganz unten **Dünenhof** anklicken. Alle Modi laufen dort.
- **Größe:** 52 × 36 Meter, gut 1,5-mal die Fläche der anderen Karten. Dafür liegen mehr Waffen, Munition und Westen herum, und es gibt 16 statt 10 Startplätze.
- **Unten:** Marktplatz mit Brunnen und Ständen in der Mitte, gepflasterte Straßen nach Westen und Osten, Gassen außen herum, vier begehbare Häuser und im Süden eine Oase mit flachem Wasser.
- **Oben:** Über vier Treppen kommst du auf die Dächer. Stege und der Bogengang verbinden alle vier Häuser. Auf dem Funkhaus steht eine Dachstube mit Weste.
- **Gut zu wissen:** Durch Sonnensegel kann man schießen, aber nicht hindurchsehen. Mauern, Kisten, Fässer, Sandsäcke und Wagen halten Kugeln auf. Bei „Stromausfall“ wird es auch hier schlagartig Nacht.

### Gun Game

- **Einschalten:** Auf der Seite „Wo und wie?“ den Modus **Gun Game** wählen.
- **Ablauf:** Alle beginnen mit der schwächsten Waffe. Nach zwei Abschüssen damit bekommst du sofort die nächste, voll geladen. Wer am Ende zwei Dolch-Abschüsse schafft, gewinnt.
- **Reihenfolge:** Pistole, Schallgedämpfte Pistole, Maschinenpistole, Sturmgewehr, Wurfmesser, Schrotflinte, Scharfschützengewehr, Granatwerfer, Mine, Harpune, Golden Gun, Dolch.
- **Es zählt nur die aktuelle Waffe:** Trifft noch eine alte Granate oder Mine, bringt das keine Stufe.
- **Dolch:** Schießen-Taste sticht zu. Reichweite etwa zwei Meter, ein Stich genügt, auch durch die Weste. Du läufst damit etwas schneller.
- **Munition** geht nie aus, Waffen liegen keine herum, Westen schon. Wirst du ausgeschaltet, behältst du deine Stufe.
- **Einstellbar:** 1 bis 5 Abschüsse je Waffe. Ein Zeitlimit gibt es nicht, oben läuft die gespielte Zeit. Mit zwei Abschüssen je Waffe dauerten Runden mit vier Bots 4 bis 9 Minuten.
- **Teams:** Es zählt der Beste im Team.

Werte zum Ändern stehen oben in der Datei: `LEITER_WAFFEN` (Reihenfolge) und `WAFFEN.dolch`.

### Ducken

- **C halten:** Du kniest, solange du die Taste hältst. Loslassen: Du stehst wieder auf, sobald über dir Platz ist.
- **Vorteile:** kleinere Trefferfläche, leise Schritte und etwa ein Fünftel weniger Streuung. Dafür läufst du langsamer (2,4 statt 6 Meter pro Sekunde).
- **Bots** ducken sich im Gefecht auf Abstand ab und zu, schwere öfter als leichte.
- **Nicht auf STRG legen:** STRG + W schließt im Browser den Tab. Wer es trotzdem tut, wird vom Browser vorher gefragt.
- Selbst geladene Figuren werden beim Ducken nur gestaucht, weil ihnen die Bewegung fehlt.

### Waffe wegwerfen

- **Q** wirft die Waffe in der Hand gut anderthalb Meter nach vorn. Sie liegt dort mit ihrer Munition, jeder kann sie nehmen. Nach 20 Sekunden verschwindet sie, die Golden Gun bleibt liegen.
- **Bleiben bei dir:** die Pistole und die Startwaffe des Sets, im Gun Game jede Waffe. Trägst du zwei Maschinenpistolen, fliegt nur eine.

### Automatische Heilung

- **Einschalten:** Aufstellung → „Weiter zur Runde“ → Häkchen „Automatische Heilung“. Zu Beginn ist es aus, deine Wahl wird gespeichert. Online entscheidet der Gastgeber.
- **Wirkung:** 1 HP pro Sekunde für alle, auch Bots und auch mitten im Gefecht, bis höchstens 100. Lässt sich mit dem Medikit kombinieren. Im Modus Volltreffer gibt es sie nicht.

Werte zum Ändern stehen oben in der Datei: `KOERPER.hocke…` und `KOERPER.hocken` (Ducken), `FUNDSTUECKE.wurfweite` und `FUNDSTUECKE.heilung`.

### Medikit

- **Einschalten:** Aufstellung → „Weiter zur Runde“ → Häkchen „Medikit“. Zu Beginn ist es aus, deine Wahl wird gespeichert. Online entscheidet der Gastgeber.
- **Wirkung:** plus 50 HP, nie über 100. Bei voller Energie bleibt es liegen.
- **Fundorte:** feste Plätze auf jeder Karte, drei Stück, auf dem Dünenhof vier. Zu erkennen am weißen Koffer mit grünem Kreuz und grünem Ring. Nach dem Aufheben liegt es 25 Sekunden später wieder da.
- **Bots** holen sich Medikits, wenn sie angeschlagen sind.
- **Modus Volltreffer:** Dort gibt es keine, weil ohnehin jeder Treffer genügt. Im Gun Game gibt es sie.

Werte zum Ändern stehen oben in der Datei: `FUNDSTUECKE.medikit` (Sekunden), `FUNDSTUECKE.medikitWert` (Heilung) und `MEDIKIT` (Anzahl, Abstände).

### Golden Gun

- **Ein- und ausschalten:** Aufstellung → „Weiter zur Runde“ → Häkchen „Golden Gun“ unter dem Waffenset. Zu Beginn ist es gesetzt, deine Wahl wird gespeichert. Online entscheidet der Gastgeber.
- **Erscheinen:** einmal pro Runde, 10 bis 30 Sekunden nach dem Start, an einem zufälligen erreichbaren Ort. Alle bekommen eine Meldung. Sie leuchtet golden, den Ort musst du suchen.
- **Wirkung:** Ein Treffer genügt, auch ins Bein und durch die Weste. Nur der kurze Schutz nach dem Wiedereinstieg hält ihn ab.
- **Munition:** 6 Schuss, nach jedem wird nachgeladen. Munitionskisten füllen sie nicht auf. Ist sie leer, ist sie für diese Runde weg.
- **Träger fällt:** Sie bleibt mit den restlichen Schüssen liegen, und jeder kann sie nehmen.
- **Modus Volltreffer:** Dort erscheint sie nicht, weil ohnehin jeder Treffer genügt.

Werte zum Ändern stehen oben in der Datei unter `WAFFEN.gold` und `GOLD`.

### Statistik

- **Öffnen:** Hauptmenü → „Statistik“, oder nach einer Runde auf der Ergebnisseite. Ein Klick auf einen Namen zeigt mehr.
- **Übersicht:** Runden, Siege, Kills, Tode, K/D (Kills geteilt durch Tode), Trefferquote.
- **Je Spieler zusätzlich:** Spielzeit, Kills an Menschen, Kopftreffer-Kills, beste Serie, Kills je Waffe, Siege je Modus, wen du am häufigsten erwischt hast und wer dich.
- **Wer gezählt wird:** alle Menschen, keine Bots. Online zählt der eingetragene Name. Der erste Spieler am Gerät bekommt diesen Namen auch bei Runden ohne Internet. Weitere Spieler am selben Gerät laufen unter dem Namen ihrer Figur.
- **Was zählt:** nur Runden, die bis zum Ergebnis laufen. Kills an Bots zählen mit.
- **Wo die Zahlen liegen:** nur im Browser auf diesem Gerät. Online führt jedes Gerät die Runden, an denen es beteiligt war. Browserdaten löschen, ein anderer Browser oder eine andere Webadresse bedeuten eine leere Statistik.
- **Löschen:** einzeln oder ganz, jeweils mit Nachfrage.

### Punkteleiste

Oben stehen die Köpfe der Spieler mit ihren Punkten, der Führende zuerst. Der Strich darunter hat die Spielerfarbe, dein eigenes Kästchen ist umrahmt. In Teamrunden stehen beide Köpfe eines Teams zusammen. Die Köpfe werden aus den 3D-Figuren gerechnet, auch bei selbst geladenen Figuren. Mit der Einstellung für Farbschwäche kommen die Symbole zusätzlich dazu.

### Schießen durch Glas

Kugeln, Harpune und Wurfmesser gehen durch Scheiben und treffen dahinter mit vollem Schaden. Granaten prallen an Glas ab, Minen kleben daran. Explosionen wirken hindurch. Pfosten, Mauern und Beete halten weiterhin auf. Die Bots schießen jetzt ebenfalls durch Scheiben.

### Was dir ein Treffer zeigt

| Ereignis | Bild | Ton |
|---|---|---|
| Du triffst den Körper | weißes Kreuz, Schadenszahl, Gegner zuckt und leuchtet kurz auf | satter Schlag |
| Du triffst die Weste | blaues Kreuz | metallisch |
| Du triffst den Kopf | großes gelbes Kreuz mit Ring | heller Klang |
| Du schaltest jemanden aus | großes rotes Kreuz mit Ring, Funken in seiner Spielerfarbe | drei aufsteigende Töne |
| Gegner ist noch geschützt | kleines graues Kreuz | heller Schildton |
| Du wirst getroffen | Rand leuchtet auf der Seite des Schützen, ein Bogen zeigt zu ihm, Bild und Waffe rucken | dumpfer Schlag, dazu ein Zischen aus der Schussrichtung |
| Deine Weste fängt etwas ab | dasselbe in Blau | metallisch |
| Weniger als 30 Energie | Rand pulst rot | Herzschlag, schneller bei weniger Energie |

Unter Einstellungen → Spiel lassen sich „Schaden als Zahl zeigen“, „Gamepad vibriert“ und „Kamerawackeln“ ändern.

## 2. Online spielen

Alle brauchen **dieselbe Datei** `Funkstille.html`. Schick sie deinen Mitspielern vorher.

**Du lädst ein:**
1. „Online spielen“ wählen, Namen eintragen, „Runde eröffnen“.
2. Den sechsstelligen Code weitergeben.
3. Warten, bis die Namen erscheinen. Freie Plätze füllst du mit Bots.
4. „Weiter zur Runde“, Karte und Modus wählen, „Runde starten“.

**Du machst mit:** „Online spielen“, Namen und Code eintragen, „Beitreten“. Figur und Steuerung wählst du im Warteraum.

**Gut zu wissen:**
- Der Rechner des Gastgebers führt das Spiel. Nehmt den mit der besten Leitung. Schließt der Gastgeber das Fenster, ist die Runde für alle vorbei.
- Höchstens vier Teilnehmer. Beim Gastgeber dürfen mehrere am selben Gerät spielen (geteilter Bildschirm), je Gastgerät einer.
- Esc öffnet online nur das Menü. Das Spiel läuft weiter.
- Geht ein Gast, übernimmt ein Bot. Wer später kommt, ist ab der nächsten Runde dabei.
- Selbst geladene Figuren sehen die anderen als Mr. M. Die fünf eingebauten sehen alle richtig.
- Der kostenlose Dienst PeerJS vermittelt nur den Kontakt. Danach sind eure Rechner in der Regel direkt verbunden und kennen gegenseitig ihre Internetadresse. Spielt also nur mit Leuten, die ihr kennt.
- Kommt keine Verbindung zustande, blockiert meist ein Netz (Firma, Schule, manche Mobilfunknetze). Probiert ein anderes Netz oder tauscht den Gastgeber.
- Eigener Vermittlungsserver: in der HTML-Datei nach `const NETZ` suchen und `server` ausfüllen, zum Beispiel `{ host: 'mein.server', port: 443, path: '/', secure: true }`.

## 3. Figuren

| Figur | Aussehen |
|---|---|
| Mr. MB | Kopf, Kappe, triTeam-Trikot und Hose aus deinem ersten 3D-Modell, Beine ab dem Knie und Schuhe aus `Körper_MB` |
| Mr. M | aus deinem Modell `Körper_Mr._M_new`: Unterhemd, helle Hose mit Gürtel, Uhr, Halbschuhe. Farben und feine Struktur stammen aus der Datei |
| Mr. J | kleiner als die anderen, gelbe Radmütze, kurzer dunkler Vollbart, blaues Radtrikot |
| Mr. Kiff | rundes, glatt rasiertes Gesicht, graublaue Augen, bunte Weste, Strickmütze, Sonnenbrille auf der Stirn, Jeans |
| Mattner | aus deinem Modell `Mattner.glb`: Brille, kurzer Bart, weißes Hemd, blaue Hose mit Gürtel, helle Turnschuhe. Im Spiel 1,74 m groß, genau zwischen Mr. J (1,62 m) und Mr. M (1,86 m) |

Es spielen weiterhin höchstens vier gleichzeitig, wähle also unter „Runde aufbauen“ oder im Online-Warteraum aus fünf. „Schnelles Gefecht“ lost deine drei Gegner jedes Mal neu aus den übrigen Figuren aus.

Mr. J und Mr. Kiff sind nach den Fotos von Hand geformt. Die Fotos selbst stecken nicht im Spiel. Die Armbinde zeigt die Spielerfarbe. Die Trefferfläche ist bei allen gleich, auch bei Mr. J und Mattner.

**In `Funkstille.html` stecken 3D-Modelle echter Personen.** Gib die Datei nur an Leute weiter, bei denen das in Ordnung ist.

### Figuren tauschen

**Im Menü:** „Figur laden“, GLB-Datei wählen. Sie steht danach auf Platz 1 und ist in der Aufstellung wählbar. Nach dem Neuladen der Seite musst du sie erneut laden.

**Fest eingebaut:** In der HTML-Datei nach `const FIGUREN` suchen und die Zeile ändern:

```js
{ id: 'm', name: 'Mr. M', beruf: 'Kraftpaket',
  quelle: 'data:model/gltf-binary;base64,…',   // oder eine Webadresse, statt 'code:m'
  groesse: 1.82,        // Zielhöhe in Metern
  drehung: 0,           // Grad; 0 = Modell blickt nach +Z
  teamfarbe: true, animationen: ANIM_NAMEN }
```

`ANIM_NAMEN` ordnet Bewegungen den Clipnamen zu, zum Beispiel `gehen: ['walk', 'gehen']`. Teile des Namens genügen.

- **Nötig:** Skelett, dazu Clips für Stehen und für Gehen oder Rennen.
- **Fehlt etwas anderes**, nennt das Spiel die Bewegung und nimmt Ersatz.
- **Ohne Animationen oder defekt:** Meldung und Standardfigur.
- **Nicht unterstützt:** Draco, KTX2, Meshopt. Höchstens 120.000 Dreiecke, empfohlen unter 20.000.
- Die Waffe hängt an einem Knochen mit „RightHand“ oder „Hand_R“ im Namen, sonst vor dem Körper.
- Die Armbinde in Spielerfarbe tragen nur die fünf eingebauten Figuren.

## 4. Testergebnisse

**Mit Fassung 3.6 (Waffennamen, Kartenwahl) gelaufen:** 19 neue Prüfungen im Browser: sechs Kacheln mit geladenem Spielbild, kein Grundriss mehr, Kacheln im Bildformat ohne Überlappung in fünf Fenstergrößen (von 900 × 600 bis 2560 × 1306), Wahl und Beschreibung, Tastatur, echte Namen in der eigenen Waffenauswahl und in der Anzeige im Spiel. Dazu die ganze übrige Reihe: Regeln auf sechs Karten (245), Rückstoß (13), Waffen im Browser (7), Tukanhafen (12) und Flughafen (16) im Browser, Countdown (21), online (Countdown 10, Tukanhafen 10, Flughafen 10, Mattner 4, Ablauf 23), Mattner (6), Bedienung (38), Trefferrückmeldung (17), Statistik (19), Punkteleiste (8), Medikit (11), Ducken (19), Start per Doppelklick, je eine ganze Runde auf allen sechs Karten, 8 Revanchen, Kartenwechsel. Konsole leer.

Nicht alles lief beim ersten Mal durch: Die Online-Prüfung auf dem Flughafen brach im großen Lauf einmal ab, weil die Runde in zwei Fenstern nicht binnen 150 Sekunden geladen war. Drei Wiederholungen danach liefen durch (je 10 von 10). Ich halte das für die Rechenlast hier (zwei Fenster, zwei Kerne, keine Grafikkarte), belegt ist das nicht. Zwei ältere Prüfungen der Kartenwahl meldeten bei 900 × 600 einen Fehler, weil die Kachel nach dem Rollen 0,4 Bildpunkte über dem Rand lag; die Prüfungen lassen jetzt einen Bildpunkt zu und liefen danach durch.

**Mit Fassung 3.5 (Flughafen Windrose) gelaufen:** 14 neue Regelprüfungen zur Karte: Größe, 22 freie Startplätze, zusammenhängendes Wegenetz mit rund 3.800 Punkten auf beiden Etagen und in der Kabine, 36 Bot-Runden in allen Modi (alle beendet, niemand außerhalb der Karte, 7,4 Abschüsse je Minute, 18 % der Zeit im Obergeschoss, alle 40 Felder der Karte besucht). Zu den Verstecken: Keines liegt am Wegenetz der Bots, in den 36 Runden nahm kein Bot etwas daraus. Eine Suche mit der echten Körperbewegung (ducken, springen) fand zu allen acht einen Weg; Tresorraum und beide Tragflächen gehen allein mit Ducken, Frachtraum, Vordach und Containerstapel nur mit Sprung. Dazu ein Kollisionslauf (36 Minuten zufälliges Laufen und Springen bei 60, 20 und 10 Schritten je Sekunde: nie außerhalb, nie in einer Wand, nie fest). 16 Prüfungen im Browser: Kartenwahl mit sechs Karten in drei Fenstergrößen, Laden (17 s hier), Countdown, Musik, Frachtraum (von unten kein Zugriff, drinnen kein Aufstehen, Waffe wird genommen), ganze Runde, Konsole leer. 10 online mit zwei Fenstern auf dieser Karte.

Die ganze übrige Reihe lief mit: Regeln, Kollision, Glas, Medikit, Ducken, Golden Gun, Gun Game, Countdown, Waffen und Tukanhafen auf jetzt sechs Karten (231), Rückstoß (13), neue Waffen im Browser (7), Tukanhafen im Browser (12) und online (10), Countdown (21) und online (10), Mattner (6 und 4), Bedienung (38), Trefferrückmeldung (17), Statistik (19), Punkteleiste (8), Medikit (11), Ducken (19), Online-Ablauf (23), Start per Doppelklick, je eine ganze Runde mit Bild auf allen sechs Karten, 8 Revanchen ohne wachsenden Speicher, Kartenwechsel. Alles bestanden, Konsole leer.

**Danach noch geändert** (Trefferflächen des Flugzeugs genauer an die sichtbare Form gelegt, Randmauern werden immer gezeichnet): Dafür habe ich nur die Prüfungen wiederholt, die das betrifft: die 14 Regelprüfungen der Karte, den Kollisionslauf, die Grundregeln auf allen Karten (56), die 16 im Browser, die 10 online, eine ganze Runde mit Kartenwechsel und den Start per Doppelklick. Alles bestanden. Die übrige Reihe lief mit dem Stand davor.

Beim Bauen gefunden und behoben: Bots blieben neben offenen Treppen hängen (163-mal in 36 Runden, eine Gun-Game-Runde wurde nicht fertig); die Treppen haben jetzt geschlossene Seiten, danach 17-mal. Fundstücke ließen sich durch eine Decke hindurch von unten aufheben (bis 2,3 m über den Füßen); die Grenze liegt jetzt bei 1,75 m, das gilt für alle Karten. Auf weißem Lack sahen die Rostflecken wie rote Spritzer aus; diese Flächen sind jetzt sauber.

Aufwand Flughafen gegen Tukanhafen, je 90 Blickpunkte auf „Hoch“ (Mitte / 95 % darunter / höchster Wert): Dreiecke 158.000 / 260.000 / 286.000 gegen 295.000 / 496.000 / 635.000, Zeichenaufrufe 100 / 184 / 225 gegen 116 / 213 / 272. Bildzeit hier ohne Grafikkarte bei 960 × 540, je 24 Blickpunkte, Mittel und längstes Bild: volle Stufe 491 und 634 ms gegen 574 und 919 ms, Stufe 3 200 und 289 gegen 220 und 306 ms, niedrigste Stufe 107 und 139 gegen 125 und 208 ms. Die Zahlen des Tukanhafens stammen aus Fassung 3.2. Der Flughafen ist damit die leichtere der beiden großen Karten; über FPS auf deinem Rechner sagt das nichts.

Ausblenden verdeckter Teile: an 60 zufälligen Standorten kein Bild mit sichtbarem Unterschied. Von 1.500 zufälligen Schusslinien endeten 32 vor der sichtbaren Fläche und 38 gingen durch Sichtbares. Unter den 38 sind viele Glasscheiben (Kugeln gehen mit Absicht hindurch); die übrigen Stellen, die ich nachgesehen habe, liegen an den Rundungen des Flugzeugs und an Kanten von Kisten und Fahrzeugen.

**Mit Fassung 3.4 (Rückstoß) gelaufen:** 13 neue Prüfungen im Browser: Bei allen neun Schusswaffen zieht der Blick je Schuss genau doppelt so weit hoch wie vorher, beim Zielen 35 % weniger, die AK-47 kam in einer Sekunde Dauerfeuer auf 6,5°. Wiederholt: Trefferrückmeldung (17), neue Waffen im Browser (7), Countdown online (10), Bedienung (38), Start per Doppelklick. Alles bestanden, Konsole leer. Eine Prüfung der neuen Waffen schlug zuerst fehl: Sie zielte mit der AK-47 auf Kopfhöhe, und mit dem stärkeren Rückstoß stieg die Salve über den Kopf hinweg. Sie zielt jetzt auf die Brust. Nicht wiederholt, weil sich an Regeln, Karten und Bots nichts geändert hat: die Regelprüfungen, ganze Runden, Revanchen und die übrigen Online-Prüfungen aus Fassung 3.3. Ob sich der stärkere Rückstoß mit Maus und Gamepad gut anfühlt, kann nur ein Mensch beurteilen.

**Mit Fassung 3.3 (AK-47, Kar98, Kopftreffer) gelaufen:** 20 neue Regelprüfungen (Schaden an Körper und Kopf, Feuerrate, Nachladen, Wegwerfen, Waffensets, alle fünf Karten, 45 Bot-Runden, drei Gun-Game-Runden über 14 Stufen bis zum Dolch); 7 im Browser (Anzeige, Schuss aus der Ich-Sicht, Klänge, Eigene Auswahl). Dazu Regeln, Kollision, Glas, Medikit, Ducken, Golden Gun, Gun Game, Countdown und Tukanhafen (198), Bedienung (38), Trefferrückmeldung (17), Statistik (19), Punkteleiste (8), Medikit und Ducken im Browser (11 und 19), Countdown (21 und 10), Mattner (6 und 4), Tukanhafen im Browser und online (12 und 10), Online-Ablauf (23), Start per Doppelklick, je eine ganze Runde mit Bild auf allen fünf Karten, 8 Revanchen und Kartenwechsel ohne wachsenden Speicher. Alles bestanden, Konsole leer. Zwei Prüfungen zum Gun Game rechneten noch mit 12 Stufen und schlugen deshalb zuerst fehl; ich habe die Prüfungen angepasst, am Spiel war nichts falsch. Nicht eigens geprüft: beide Waffen in einer Online-Runde und in der Hand jeder einzelnen Figur. Nicht prüfbar waren weiterhin eine echte Grafikkarte, Klang, echtes Gamepad, Safari und der echte Online-Dienst zwischen zwei Haushalten.

In den 45 Bot-Runden fielen 19 % der Abschüsse durch Kopftreffer. Anteile der Waffen: Pistole 19 %, AK-47 19 %, Uzi 16 %, AWM 11 %, M4A1 8 %, Kar98 8 %, M79 8 %, Remington 870 6 %, Rest darunter. Die AK-47 ist damit die stärkste Fundwaffe; wenn sie dir zu stark ist, senke `schaden` in `WAFFEN` von 21 auf 19.


**Mit Fassung 3.2 (Tukanhafen) gelaufen:** 10 neue Regelprüfungen zur Karte (Größe, freie Startplätze, zusammenhängendes Wegenetz mit 3.401 Punkten, 36 Bot-Runden in allen Modi, alle beendet, niemand außerhalb, Bots finden aus dem Wasser); 12 im Browser (Kartenwahl mit fünf Karten, Laden, Countdown, Waten, ganze Runde); 10 online mit zwei Fenstern auf dieser Karte. Dazu Regeln, Kollision, Glas, Medikit, Ducken, Golden Gun, Gun Game und Countdown auf jetzt fünf Karten (186), Bedienung (38), Trefferrückmeldung (17), Statistik (19), Punkteleiste (8), Medikit und Ducken im Browser (11 und 19), Countdown (21 und 10), Mattner (6 und 4), Online-Ablauf (23), Start per Doppelklick, je eine ganze Runde mit Bild auf allen fünf Karten, 8 Revanchen und Kartenwechsel ohne wachsenden Speicher. Alles bestanden, Konsole leer. Beim Testen gefunden und behoben: eine Lücke im Südrand am Wasser, durch die man die Karte verlassen konnte, und ein blockierter Zugang zum Steg. Nicht prüfbar waren weiterhin eine echte Grafikkarte, Klang, echtes Gamepad, Safari und der echte Online-Dienst zwischen zwei Haushalten.

Aufwand Tukanhafen gegen Dünenhof, je 90 Blickpunkte auf „Hoch“ (Mitte / 95 % darunter / höchster Wert): Dreiecke 295.000 / 496.000 / 635.000 gegen 308.000 / 456.000 / 502.000, Zeichenaufrufe 116 / 213 / 272 gegen 89 / 158 / 174. Bildzeit hier ohne Grafikkarte bei 960 × 540, je 24 Blickpunkte, Mittel und längstes Bild: volle Stufe 574 und 919 ms gegen 546 und 778 ms, Stufe 3 (Start von „Automatisch“) 220 und 306 gegen 242 und 331 ms, niedrigste Stufe 125 und 208 gegen 118 und 166 ms. Im Mittel liegt die neue Karte also gleichauf, an den weitesten Ausblicken (Wachturm, Dächer) bis zu einem Viertel darüber. Diese Werte sagen nichts über FPS auf einer echten Grafikkarte. Die Karte lädt hier in 14 Sekunden, rechne mit etwa der doppelten Ladezeit des Dünenhofs. Zwei neue Oberflächen brauchen rund 20 MB mehr Grafikspeicher.

Von 1.500 zufälligen Schusslinien endeten 66 vor der sichtbaren Fläche (Dünenhof 11), fast alle an Wasseroberfläche, Palmenstämmen, Felsbrocken und Holzstapeln; die Brocken und Stapel habe ich danach enger gefasst, die Messung aber nicht wiederholt.


**Mit Fassung 3.1 (Countdown, Größe von Mattner) gelaufen:** 9 neue Regelprüfungen zum Countdown samt 48 Bot-Runden auf allen Karten und in allen Modi; 21 im Browser (Dauer, Stillstand, Pause, Revanche, alle sechs Modi, geteilter Bildschirm, vier Fenstergrößen); 10 online mit zwei Fenstern auf einem Rechner, beide zählten auf höchstens 0,04 Sekunden gleich. Dazu Regeln, Kollision, Glas, Medikit, Ducken, Golden Gun und Gun Game (165), Bedienung (38), Trefferrückmeldung (17), Statistik (19), Punkteleiste (8), Medikit und Ducken im Browser (11 und 19), Mattner (6 und 4), Online-Ablauf (23), Start per Doppelklick, je eine ganze Runde mit Bild auf allen vier Karten, 8 Revanchen und Kartenwechsel ohne wachsenden Speicher. Alles bestanden, Konsole leer. Die älteren Prüfungen laufen ohne Countdown, die ganzen Runden und die neuen Prüfungen mit. Beim Testen gefunden und behoben: Der erste Schuss direkt bei „Los!“ ging verloren. Nicht prüfbar waren weiterhin eine echte Grafikkarte, Klang (auch die neuen Zähltöne), echtes Gamepad, Safari und der echte Online-Dienst zwischen zwei Haushalten.

**Mit Fassung 3.0 (Mattner) gelaufen:** 6 neue Prüfungen zu Auswahl, Schnellem Gefecht und einer Runde mit Mattner; 4 neue zur Wahl im Online-Warteraum mit zwei Fenstern; Regeln, Kollision, Glas, Medikit, Ducken, Golden Gun und Gun Game (165), Bedienung (38), Trefferrückmeldung (17), Statistik (19), Punkteleiste (8), Online-Ablauf (23), Start per Doppelklick, je eine ganze Runde mit Bild auf allen vier Karten mit zweimal Mattner. Alles bestanden. Dabei gefunden und behoben: Im Online-Warteraum standen zuerst nur vier Figuren zur Wahl. Die Bedienung lief vor dieser letzten Korrektur. Nicht fertig geworden (Zeitlimit): mehrere Revanchen hintereinander mit Speicherkontrolle und die Auswertung der Konsole nach den vier ganzen Runden. In den kürzeren Läufen mit Mattner war die Konsole leer. Nicht wiederholt: Bildzeit und die Browserprüfungen zu Medikit und Ducken. Nicht prüfbar waren weiterhin eine echte Grafikkarte, Klang, echtes Gamepad, Safari und der echte Online-Dienst zwischen zwei Haushalten.

Mattner im Einzelnen: aus 1.006.606 Dreiecken wurden 30.324 (weit entfernt 3.762), aus 34,7 MB wurden 3,8 MB. Die Spieldatei wächst dadurch auf 13,9 MB. Geändert gegenüber der Datei: Haltung und Kopf nach vorn gedreht, Hände aus dem Spiel, helle Stoffe etwas abgedunkelt.

**Mit Fassung 2.9 (Tempo) gelaufen:** 24 Bot-Runden ohne Bild auf allen Karten und in allen Modi mit genau denselben Ergebnissen wie in 2.8, je eine ganze Runde mit Bild auf allen vier Karten, 6 Revanchen ohne wachsenden Speicher, Kartenwechsel, geteilter Bildschirm zu viert, Menü, die Stufen Niedrig, Mittel und Hoch, 16 Bildvergleiche mit 2.8 und die Automatik mit vorgegebenen und mit gemessenen Zeiten. Alles bestanden, Konsole ohne Fehler. **Nicht wiederholt:** Online-Ablauf (dort ist nur die Fassungsnummer neu), Bedienung, Trefferrückmeldung, Statistik, Start per Doppelklick.

**Was schneller wurde:** Die feste Anlage wird erst nur als Tiefe gezeichnet, verdeckte Flächen kosten danach fast nichts mehr. Sonnenschatten rechnen nur am Schattenrand voll, Spiegelungen nur dort, wo man sie sieht. „Hoch“ glättet Kanten mit 2 statt 4 Proben. Waffen und Fundstücke werden vor der Runde geladen statt beim ersten Auftauchen.

Bildzeit ohne Grafikkarte, 960 × 540, volle Grafik ohne Mehrfachproben, Mittel aus vier Blickpunkten, 2.8 gegen 2.9: Gezeitenwerk 819 gegen 508 ms, Gewächshaus 938 gegen 661, Archiv 649 gegen 414, Dünenhof 711 gegen 452. Auf „Hoch“ mit Kantenproben, Mittel aus drei Blickpunkten: 1382 gegen 1075, 1837 gegen 1526, 1114 gegen 967 und 1106 gegen 988 ms. Diese Werte sagen nichts über FPS auf einer echten Grafikkarte.

**Mit Fassung 2.8 (Ducken, Wegwerfen, Heilung) gelaufen:** 31 neue Regelprüfungen, darunter 96 Bot-Runden auf allen Karten und in allen Modi und 600 Würfe an zufälligen Stellen; 19 Prüfungen zu Tasten, Menü, Kamera und Online-Runde; dazu Regeln, Kollision, Glas, Golden Gun und Gun Game (112), Medikit (22 und 11), Bedienung (38), Trefferrückmeldung (17), Statistik (19), Punkteleiste (8), Start per Doppelklick, Online-Ablauf (23), je eine ganze Runde mit Bild auf allen vier Karten und 8 Revanchen ohne wachsenden Speicher. Alles bestanden, Konsole leer. Nicht geprüft: Ducken und Wegwerfen mit echtem Gamepad.

**Mit Fassung 2.7 (Grafik) gelaufen:** Bedienung (38), Trefferrückmeldung (17), Statistik (19), Punkteleiste (8), Medikit (22 Regelprüfungen und 11 im Browser), Regeln, Kollision, Glas, Golden Gun und Gun Game (112), Start per Doppelklick, Online-Ablauf (23), je 40 Blickpunkte pro Karte ohne fehlende Bauteile, je eine ganze Runde mit Bild auf allen vier Karten, 8 Revanchen und Kartenwechsel ohne wachsenden Speicher. Alles bestanden, Konsole leer. Splitscreen zu viert wurde als Bild geprüft, nicht als ganze Runde.

**Was sich geändert hat:**

- **Hände und Waffen:** Fingernägel, Knöchel und Hautstruktur; Kratzer, Fingerabdrücke und abgewetzte Kanten am Metall.
- **Oberflächen:** Bilder mit 1024 statt 512 Punkten Kantenlänge, Fugen und Risse mit sichtbarer Tiefe, abgestoßene Kanten, Schmutzfahnen an Wänden.
- **Spiegelungen:** nasser Boden, Pfützen, Fenster, Wasser und glattes Metall spiegeln, was gerade im Bild ist. Was außerhalb des Bildes liegt, kommt aus einem festen Umgebungsbild ohne Figuren.
- **Leben:** Wäsche, Markisen, Fahne und Banner bewegen sich im Wind, dazu Vögel, Falter, fallende Blätter, Papier, Steine und Grasbüschel. Alles ohne Einfluss auf Laufen, Schießen und Bots.

Bildzeit hier ohne Grafikkarte, 1280 × 720, alt gegen neu: volle Stufe Gezeitenwerk 760 gegen 1131 ms, Dünenhof 845 gegen 985, Gewächshaus 1152 gegen 1704, Archiv 818 gegen 1181. Auf „Niedrig“ 177 gegen 174, 194 gegen 210, 218 gegen 232 und 199 gegen 210 ms. Danach wurden nur noch die Spiegelungen geglättet, die Zeiten sind nicht neu gemessen. Diese Werte sagen nichts über FPS auf einer echten Grafikkarte. Spiegelungen und Tiefe schaltet die Automatik seit 2.9 ab der fünften Stufe ab.

**Mit Fassung 2.6 (Medikit, Köpfe in der Ergebnistabelle) gelaufen:** 22 neue Regelprüfungen zum Medikit, darunter 96 Bot-Runden auf allen Karten und in allen Modi, 11 Prüfungen zu Menüschalter, Aufheben, Ergebnistabelle und Online-Runde, dazu Regeln, Kollision, Glas, Golden Gun und Gun Game (112), Bedienung (38), Trefferrückmeldung (17), Statistik (19), Punkteleiste (8), Start per Doppelklick, Online-Ablauf (23) und je eine ganze Runde mit Bild und Medikits auf allen vier Karten, 8 Revanchen und Kartenwechsel ohne wachsenden Speicher. Alles bestanden, Konsole leer. Nicht wiederholt: Bildzeit.

**Mit Fassung 2.5 (Mr. M aus der neuen Datei) gelaufen:** Bedienung (38), Trefferrückmeldung (17), Statistik (19), Punkteleiste (8), Start per Doppelklick, Online-Ablauf (23) und vier ganze Runden mit Bild (Gezeitenwerk und Dünenhof). Alles bestanden, Konsole leer. Nicht wiederholt: Regeln, Gewächshaus 9, Archivschacht, Revanchen, Bildzeit.

Mr. M ist neu und nur aus „Körper_Mr._M_new.glb“ gebaut. Aus 670.140 Dreiecken wurden 30.324 (weit entfernt 4.092), aus 30 MB wurden 4,1 MB. Geändert gegenüber der Datei: Hände aus dem Spiel, Beine und Schultern gerade gestellt, helle Stoffe und Haut am Körper etwas abgedunkelt, damit sie in der Wüstensonne nicht überstrahlen.

**Mit Fassung 2.4 (voriger Mr. M) gelaufen:** Bedienung (38), Trefferrückmeldung (17), Statistik (19), Punkteleiste (8), Start per Doppelklick, Online-Ablauf (23) und fünf ganze Runden mit Bild auf dem Dünenhof. Alles bestanden, Konsole leer. Regeln, Karten und die übrigen Runden wurden nicht wiederholt, weil daran nichts geändert wurde.

Der Mr. M aus Fassung 2.4 kam aus „Körper_Mr._M.glb“: 30.324 statt 16.544 Dreiecke, dazu ein Bild mit der feinen Struktur der Vorlage (950.864 Dreiecke). Farben sind aufgemalt, die Vorlage enthält keine. Die Hände gehören zum Spiel, damit sie Waffen halten können.

**Mit Fassung 2.3 (Grafik) gelaufen:** Regeln, Kollision, Glas, Golden Gun und Gun Game (112), 20 ganze Runden mit Bild auf allen vier Karten, 8 Revanchen und Kartenwechsel ohne wachsenden Speicher, Statistik (19), Bedienung (38), Trefferrückmeldung (17), Punkteleiste (8), Golden Gun und Gun Game mit Bild (17), Figur laden (7 Fälle), Start per Doppelklick, Online-Ablauf (23), je 40 Blickpunkte pro Karte ohne fehlende Bauteile. Konsole leer, bis auf die bekannte strenge Speicherprüfung (Erklärung bei 1.6). Nach diesen Prüfungen wurden noch Helligkeit, Bogensteine und die Berechnung der Falten geändert. Danach liefen Bedienung, Punkteleiste, Trefferrückmeldung, Doppelklick und Online-Ablauf erneut, die 20 Runden, Statistik und Regeln nicht.

Bildzeit hier ohne Grafikkarte, eine Ansicht (vor den letzten Helligkeitsänderungen): volle Stufe Gezeitenwerk 817 ms statt 255, Dünenhof 993 ms statt 334, also rund das Dreifache. Bei den alten Werten hatte die Automatik die Bildschärfe schon gesenkt, der Vergleich ist deshalb nur grob. Auf „Niedrig“: 171 und 244 ms. Diese Werte sagen nichts über FPS auf einer echten Grafikkarte.

**Mit Fassung 2.2 (Dünenhof) gelaufen:** Regeln und Kollision auf allen vier Karten, Glas, Golden Gun und Gun Game (112 Prüfungen), 240 Bot-Runden ohne Bild (10 je Karte und Modus, alle beendet, niemand außerhalb), 20 ganze Runden mit Bild (vier Karten, fünf Modi ohne Gun Game), 8 Revanchen und Kartenwechsel ohne wachsenden Speicher, Bedienung (38), Trefferrückmeldung (17), Statistik (19), Punkteleiste (8), Start per Doppelklick, Online-Ablauf (23) und zwei Online-Runden mit vier Fenstern auf dem Dünenhof bei 60 und 120 ms je Weg. Alles bestanden, Konsole leer, bis auf die bekannte strenge Prüfung „10 Revanchen: Speicher bleibt gleich“ (Erklärung bei 1.6). Eine alte Online-Prüfung erwartete nach dem Figurenwechsel noch die falsche Figur; berichtigt und bestanden.

Dünenhof im Einzelnen: 1.708 Wegpunkte, alle verbunden, alle Startplätze frei. Bots halten sich zu 92 % unten und zu 8 % oben auf. Eine Runde dauert etwas länger als auf den anderen Karten (rund 10 statt 11 bis 14 Abschüsse je Minute bei „Jeder gegen jeden“ mit vier Bots). Von 2.500 zufälligen Schusslinien endeten 24 vor der sichtbaren Fläche, meist im Streifschuss an Palmen und Wagen (Gezeitenwerk: 23).

Nebenbei behoben: Beim Ausblenden verdeckter Bauteile konnten einzelne große Wände kurz fehlen. Auf dem Dünenhof zeigten 100 zufällige Blickpunkte danach keine sichtbare Lücke, auf den drei anderen Karten je 60 ebenfalls nicht.

**Mit Fassung 2.1 (Statistik) gelaufen:** 19 neue Prüfungen zur Statistik (Zählung gegen eigene Mitschrift, Neuladen, Löschen, beschädigter und gesperrter Speicher, Online mit gleichen Zahlen auf beiden Geräten), Regeln (45), Gun Game (15 und 7), Bedienung (38), Trefferrückmeldung (17), Punkteleiste (8), Startprüfungen, Start per Doppelklick und Online-Ablauf (23). Alles bestanden, Konsole leer, bis auf die bekannte strenge Prüfung „10 Revanchen: Speicher bleibt gleich“ (Erklärung bei 1.6). Die 15 ganzen Runden mit Bild wurden nicht wiederholt.

**Mit Fassung 2.0 (Gun Game) gelaufen:** 15 neue Regelprüfungen zum Gun Game samt 60 Bot-Runden bis zum Dolch, eine ganze Gun-Game-Runde mit Bild, eine Online-Runde, in der ein Gast durch alle zwölf Stufen steigt und gewinnt, 15 ganze Runden der fünf anderen Modi mit Bild, Regeln (45), Glas (11), Golden Gun (24), Bedienung (38), Trefferrückmeldung (17), Punkteleiste (8), Startprüfungen, Start per Doppelklick und Online-Ablauf (23). Alles bestanden, Konsole leer, bis auf die bekannte strenge Prüfung „10 Revanchen: Speicher bleibt gleich“ (Erklärung bei 1.6).

**Mit Fassung 1.9 (Köpfe in der Punkteleiste) gelaufen:** 8 neue Prüfungen zur Leiste, Regeln (42), Bedienung (38), Trefferrückmeldung (17), Figuren laden, Startprüfungen, Start per Doppelklick und Online-Ablauf (23). Die richtigen Köpfe erscheinen auch beim Online-Gast. Das Bild der drei Karten ist in der ersten Runde und bei der Revanche unverändert gegenüber 1.8. Alles bestanden, Konsole leer, bis auf die bekannte strenge Prüfung „10 Revanchen: Speicher bleibt gleich“ (Erklärung bei 1.6). Die 15 ganzen Runden mit Darstellung wurden nicht wiederholt.

**Mit Fassung 1.8 (Schüsse durch Glas) gelaufen:** Regeln (42), 11 neue Prüfungen zum Glas mit 8 Waffen an je 60 Schusslinien (59 bis 60 Treffer), Golden Gun samt 90 Bot-Runden, Bedienung (38), Trefferrückmeldung (17), Startprüfungen, Start per Doppelklick, Online-Ablauf (23) und Online-Treffer mit bis zu 150 ms je Weg. Alles bestanden, Konsole leer, bis auf die bekannte strenge Prüfung „10 Revanchen: Speicher bleibt gleich“ (Erklärung bei 1.6).

Gemessen wurde auch, wo ein Schuss trotz freier Sicht hängen bleibt. Gewächshaus: vorher 42,6 % der freien Sichtlinien, davon 39 Prozentpunkte durch Scheiben, jetzt nur noch an sichtbaren Pfosten. Gezeitenwerk: Turbinen, Tische, Pumpen und Fässer hielten auch neben ihrer sichtbaren Form auf (196 von 9.000 Schusslinien), jetzt bleiben 47 Streifschüsse an abgerundeten Kanten. Von der sichtbaren Figur zählen 95 bis 100 % als Treffer. **Nicht wiederholt:** die 15 ganzen Runden mit Darstellung, die 60 Revanchen und die Balance-Messung.

**Mit Fassung 1.7 (Golden Gun) gelaufen:** Regeln (42), 14 neue Regelprüfungen zur Golden Gun, 10 Prüfungen zu Menüschalter und Online-Runde mit ihr, Bedienung (38), Trefferrückmeldung (17), Startprüfungen, Start per Doppelklick, Online-Ablauf (23) und 15 ganze Runden mit Darstellung. In 90 Bot-Runden erschien sie nie doppelt und wurde in allen 72 möglichen Runden aufgehoben. Auf sie entfielen 2,8 % der Abschüsse, höchstens 4 in einer Runde. Bedienung und ganze Runden liefen, bevor nur noch der Name und der Goldton des Modells geändert wurden. Alles bestanden, Konsole leer, bis auf die bekannte strenge Prüfung „10 Revanchen: Speicher bleibt gleich“ (Erklärung bei 1.6). **Nicht wiederholt:** die 60 Revanchen und die Online-Messungen mit Verzögerung.

**Mit Fassung 1.6 (Trefferrückmeldung und Grafik) gelaufen:** Regeln (41), Bedienung (38), 17 neue Prüfungen zur Trefferrückmeldung, 3 zur Rückmeldung beim Online-Gast, 15 ganze Runden mit Darstellung, Startprüfungen, Start per Doppelklick und der Online-Ablauf. Alles bestanden, Konsole leer, mit einer Ausnahme: Die strenge Prüfung „10 Revanchen: Speicher bleibt gleich“ schlug in einem von zwei Läufen an, wie schon früher, weil Waffenmodelle erst beim ersten Auftauchen entstehen. Die Prüfung über 60 Revanchen wurde mit 1.6 **nicht** wiederholt. Nach den ganzen Runden und dem Online-Ablauf wurde nur noch die Lautstärke des Harpunenklangs leicht gesenkt.

**Kosten der neuen Grafik:** Im Software-Renderer dauert ein Bild gleich lang wie in 1.5 (Abweichung −2 bis +4 %), die Zahl der Zeichenaufrufe ist gleich. Über die Bildrate auf deiner Grafikkarte sagt das nichts aus.

**Mit Fassung 1.5 wiederholt:** Bedienung, Startprüfungen, Start per Doppelklick und der Online-Ablauf.

**Mit Fassung 1.4 wiederholt:** Regeln, Bedienung, GLB-Fälle, 15 ganze Runden mit Darstellung, 60 Revanchen, Start per Doppelklick und der Online-Ablauf. **Nicht wiederholt**, weil sich an der Spiellogik nichts geändert hat: die 150 Runden ohne Darstellung samt Balance und die Online-Messungen mit Verzögerung.

**Umgebung:** Chromium 159 unter Linux, 2 Prozessorkerne, **keine Grafikkarte**. Gezeichnet hat der Software-Renderer llvmpipe. Logik, Bedienung und Bilder sind damit geprüft, die Bildrate auf echter Hardware nicht.

| Prüfung | Ergebnis |
|---|---|
| Bot-Runden ohne Darstellung, 10 je Karte und Modus (150) | alle beendet, 0 Fehler, 0 NaN, niemand außerhalb |
| Karten × Modi mit Darstellung im Browser bis zum Ergebnis (15) | alle beendet, keine Konsolenfehler |
| Kollision: 108 Läufe von je 60 s mit 60, 20 und 10 Schritten/s | nie durchgefallen, nie festgesteckt |
| Jede Waffe trifft, lädt, wechselt; drei Minenarten; Messer aufsammeln | bestanden |
| Gleichstand in allen 5 Modi, einzeln und im Team | nächster Punkt entscheidet |
| Wegpunkte | je Karte alles verbunden, Startplätze frei |
| Menüs, Tasten, Maus, Gamepad, Eingaben getrennt | bestanden; Gamepads waren simuliert |
| Fenstergröße, Tabwechsel, Gamepad abziehen, Esc, verweigerter Mausfang | bestanden |
| GLB: gültig, ohne Animation, nur Tanzclip, abgeschnitten, defekt, falsches Format, eingebettet | gültige geladen, sonst Meldung und Standardfigur |
| 60 Revanchen | Speicher 9,3 → 10,0 MB, flacht ab. Waffenmodelle entstehen erst beim ersten Auftauchen, deshalb steigt er in den ersten 20 Runden leicht |
| Start per Doppelklick; Start ohne Netz | läuft; verständliche Meldung |

**Online**, 2 bis 5 Browserfenster auf demselben Rechner, lokaler Vermittlungsserver, Verzögerung und Verlust künstlich erzeugt:

| Prüfung | Ergebnis |
|---|---|
| Ganze Runde in jedem der 5 Modi, 3 oder 4 Fenster, von einer Automatik gespielt; teils mit bis zu 150 ms je Weg und 8 % Verlust | alle Fenster zeigen dasselbe Ergebnis, keine Konsolenfehler, kein Sprung der eigenen Figur gemessen |
| Gast schießt auf quer laufendes Ziel, vier Stufen bis etwa 250 ms Laufzeit | 164 von 164 Schüssen zählen so, wie der Gast sie sieht |
| 24 Beitritte nacheinander | alle geklappt |
| Falscher Code, volle Runde, verschiedene Fassungen, Dienst nicht erreichbar | verständliche Meldung, Spiel bleibt bedienbar |
| Gast geht, Gast kommt später, Gastgeber beendet, Gastgeber verstummt | Bot übernimmt; nächste Runde; Meldung; nach 13 s frei |
| Teams mit zwei Spielern am Gastgebergerät und zwei Gästen | bestanden |
| Fenster des Gastgebers verdeckt | Spiel läuft weiter |
| Datenmenge je Gast | etwa 14 kB/s herunter, 13 kB/s hinauf (Paketköpfe geschätzt) |

**Nicht geprüft:** der echte PeerJS-Dienst (hier gesperrt) und eine Verbindung zwischen zwei Haushalten.

**Balance im Set „Gemischt“**, 60 Runden je Botstufe, größter Anteil an den Abschüssen: Leicht Maschinenpistole 23 %, Mittel Pistole 25 %, Schwer Pistole 36 %.

**Bildzeit, 60 Sekunden Gefecht, Fenster 1280×720, Stufe Automatisch, Software-Renderer.** Am Ende lag die Auflösung bei 922×518. Diese Werte sagen nichts über eine Grafikkarte aus. Gemessen mit Fassung 1.0 und seitdem nicht wiederholt, ebenso der Zeichenaufwand unten.

| Karte | 1 Ansicht (Mittel / langsamste 1 %) | 2 Ansichten | 4 Ansichten |
|---|---|---|---|
| Gezeitenwerk | 242 / 406 ms | 316 / 469 ms | 382 / 489 ms |
| Gewächshaus 9 | 281 / 431 ms | 342 / 522 ms | 406 / 545 ms |
| Archivschacht | 264 / 438 ms | 292 / 488 ms | 312 / 427 ms |

Die Spiellogik samt Bots braucht im Mittel unter 0,2 ms je Takt.

Mit Fassung 2.2 kurz nachgemessen (je 30 Sekunden, gleiche Umgebung): Gezeitenwerk 255 ms mit einer Ansicht und 394 ms mit vier, Dünenhof 334 ms und 465 ms. Die neue Karte kostet also etwa ein Fünftel bis ein Drittel mehr Bildzeit.

**Zeichenaufwand je Ansicht**, 42 Blickpunkte je Karte (Mittelwert der Reihe / 95 % darunter):

| Karte | Aufrufe | Dreiecke |
|---|---|---|
| Gezeitenwerk | 63 / 101 | 120.000 / 173.000 |
| Gewächshaus 9 | 70 / 121 | 116.000 / 171.000 |
| Archivschacht | 52 / 74 | 91.000 / 118.000 |
| Dünenhof (Fassung 2.2) | 57 / 95 | 125.000 / 229.000 |

## 5. Prüfliste für dich

1. Einstellungen → Grafik → Anzeige für FPS einschalten.
2. Je Karte (vor allem Tukanhafen, Flughafen und Dünenhof, die aufwendigsten) eine Minute mit 1, 2 und 4 Ansichten spielen. Bleibt die Bildzeit bei 16,7 ms? Welche Stufe zeigt „Automatisch“?
3. Denselben Test mit fester Stufe „Hoch“.
4. Echtes Gamepad: Belegung, Vibration bei Treffern, Zielhilfe, Abziehen und Wiederverbinden.
5. Zu zweit an einer Tastatur: Manche Tastaturen melden viele gleichzeitige Tasten nicht. Notfalls Tasten umlegen.
6. Mausgefühl, Rückstoß und Botstärke. Die Werte stehen oben in der Datei in `WAFFEN` und `BOTSTUFEN`.
7. Ton anhören: Lautstärken, Richtung im Einzelspiel, Musik je Karte. Sind die Treffertöne kräftig genug, stört der Herzschlag? Passen die Töne im Countdown?
8. Firefox, Safari und Edge.
9. **Online mit jemandem aus einem anderen Haushalt.** Klappt der Beitritt? Einstellungen → Grafik → Anzeige für FPS zeigt auch die Laufzeit. Fühlen sich Treffer richtig an?
10. Ein eigenes GLB mit deinen Clipnamen laden.

## 6. Bekannte Schwächen

- **60 FPS sind nicht nachgewiesen**, siehe oben.
- **Online** ist nur zwischen Fenstern auf einem Rechner geprüft, siehe oben. Der PeerJS-Dienst ist kostenlos und kann ausfallen.
- **Online und Verzögerung:** Bei schlechter Leitung kannst du noch getroffen werden, kurz nachdem du in Deckung bist. Granaten und Messer der Gäste erscheinen um die Laufzeit verspätet.
- **Kein Schutz vor Schummeln:** Der Gastgeber entscheidet alles, die Datei lässt sich ändern.
- **Dreiecke:** Mit Figuren in der Nähe liegen Gezeitenwerk und Gewächshaus zeitweise über dem Richtwert von 150.000.
- **Ton:** Nur technisch geprüft (läuft, übersteuert nicht, Treffertöne heben sich messbar vom Schuss ab), nicht angehört.
- **Vibration** ist nur mit einem nachgebildeten Gamepad geprüft. Manche Browser unterstützen sie nicht, dann passiert nichts.
- **Mr. MB, Mr. M und Mattner:** Aus nächster Nähe sieht man Übergänge an Handgelenken und Achseln.
- **Mattner:** Die waagrechte Naht am Oberschenkel, wie von einer kurzen Hose über einer langen, und der verwaschene Aufdruck am Kragen stammen aus der Modelldatei.
- **Tukanhafen:** Die schrägen Dächer sind Zierrat über einer flachen Decke, Kugeln gehen durch das Blech und bleiben erst in der Decke stecken. Felswände sind glatte Flächen mit Felsmuster. Der Schatten der Sonne ist auf der großen Karte etwas gröber gerastert als auf den kleinen.
- **Flughafen Windrose:** Der runde Rumpf des Flugzeugs ist für Kugeln und Körper aus Kästen zusammengesetzt. An der Rundung können Einschüsse deshalb bis etwa 30 cm vor der sichtbaren Fläche sitzen. Der Frachtraum sitzt in einem eckigen Kasten unter dem Rumpf. Die Innenräume sind bewusst schlicht: Beton, Fliesen, Teppich, wenige Möbel.
- **Mr. J und Mr. Kiff** sind einfacher geformt als die beiden anderen, weil es für sie nur Fotos gibt.
- **Gesichter:** Aus der Nähe stilisiert, Mimik gibt es nicht.
- **Letzte Reserve** ist mit 6 Leben oft nach 1,5 bis 3 Minuten vorbei. Mehr Leben stellst du in der Runde ein.
- **Bots** wissen, wo Fundstücke liegen. Gegner bemerken sie nur durch Sehen, Hören oder Treffer.
- **Taschenlampen** werfen keine Schatten, ihre Reichweite endet aber an Wänden.
- **Schwer** schießt noch oft mit der Startpistole (36 % der Abschüsse).
- **Nachbearbeitung:** Aus `examples/jsm` stammt das Grundgerüst (`Pass.js`). Leuchten, Umgebungsschatten und Kantenglättung sind eigene Shader, weil die fertigen über die Bildteilung hinweglaufen.
