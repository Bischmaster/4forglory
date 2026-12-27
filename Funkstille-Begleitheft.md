# Funkstille: Begleitheft (Fassung 1.8)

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
| Pause | Esc | Esc | Start |

Alle Tasten lassen sich unter Einstellungen → Tasten ändern. Die Zifferntasten wählen Waffen direkt. Zwei Wespen führst du beidhändig, dann ohne Zielmodus.

### Golden Gun

- **Ein- und ausschalten:** Aufstellung → „Weiter zur Runde“ → Häkchen „Golden Gun“ unter dem Waffenset. Zu Beginn ist es gesetzt, deine Wahl wird gespeichert. Online entscheidet der Gastgeber.
- **Erscheinen:** einmal pro Runde, 10 bis 30 Sekunden nach dem Start, an einem zufälligen erreichbaren Ort. Alle bekommen eine Meldung. Sie leuchtet golden, den Ort musst du suchen.
- **Wirkung:** Ein Treffer genügt, auch ins Bein und durch die Weste. Nur der kurze Schutz nach dem Wiedereinstieg hält ihn ab.
- **Munition:** 6 Schuss, nach jedem wird nachgeladen. Munitionskisten füllen sie nicht auf. Ist sie leer, ist sie für diese Runde weg.
- **Träger fällt:** Sie bleibt mit den restlichen Schüssen liegen, und jeder kann sie nehmen.
- **Modus Volltreffer:** Dort erscheint sie nicht, weil ohnehin jeder Treffer genügt.

Werte zum Ändern stehen oben in der Datei unter `WAFFEN.gold` und `GOLD`.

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
- Selbst geladene Figuren sehen die anderen als Mr. M. Die vier eingebauten sehen alle richtig.
- Der kostenlose Dienst PeerJS vermittelt nur den Kontakt. Danach sind eure Rechner in der Regel direkt verbunden und kennen gegenseitig ihre Internetadresse. Spielt also nur mit Leuten, die ihr kennt.
- Kommt keine Verbindung zustande, blockiert meist ein Netz (Firma, Schule, manche Mobilfunknetze). Probiert ein anderes Netz oder tauscht den Gastgeber.
- Eigener Vermittlungsserver: in der HTML-Datei nach `const NETZ` suchen und `server` ausfüllen, zum Beispiel `{ host: 'mein.server', port: 443, path: '/', secure: true }`.

## 3. Figuren

| Figur | Aussehen |
|---|---|
| Mr. MB | Kopf, Kappe, triTeam-Trikot und Hose aus deinem ersten 3D-Modell, Beine ab dem Knie und Schuhe aus `Körper_MB` |
| Mr. M | aus deinem Modell `Körper_Mr._M`: Stirnband, Headset, Tanktop, Jeans. Das Modell hatte keine Farben, sie sind von Hand aufgemalt. Anhänger und Zierschnalle sind entfernt |
| Mr. J | kleiner als die anderen, gelbe Radmütze, kurzer dunkler Vollbart, blaues Radtrikot |
| Mr. Kiff | rundes, glatt rasiertes Gesicht, graublaue Augen, bunte Weste, Strickmütze, Sonnenbrille auf der Stirn, Jeans |

Mr. J und Mr. Kiff sind nach den Fotos von Hand geformt. Die Fotos selbst stecken nicht im Spiel. Die Armbinde zeigt die Spielerfarbe. Die Trefferfläche ist bei allen gleich, auch bei Mr. J.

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
- Die Armbinde in Spielerfarbe tragen nur die vier eingebauten Figuren.

## 4. Testergebnisse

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

**Zeichenaufwand je Ansicht**, 42 Blickpunkte je Karte (Mittelwert der Reihe / 95 % darunter):

| Karte | Aufrufe | Dreiecke |
|---|---|---|
| Gezeitenwerk | 63 / 101 | 120.000 / 173.000 |
| Gewächshaus 9 | 70 / 121 | 116.000 / 171.000 |
| Archivschacht | 52 / 74 | 91.000 / 118.000 |

## 5. Prüfliste für dich

1. Einstellungen → Grafik → Anzeige für FPS einschalten.
2. Je Karte eine Minute mit 1, 2 und 4 Ansichten spielen. Bleibt die Bildzeit bei 16,7 ms? Welche Stufe zeigt „Automatisch“?
3. Denselben Test mit fester Stufe „Hoch“.
4. Echtes Gamepad: Belegung, Vibration bei Treffern, Zielhilfe, Abziehen und Wiederverbinden.
5. Zu zweit an einer Tastatur: Manche Tastaturen melden viele gleichzeitige Tasten nicht. Notfalls Tasten umlegen.
6. Mausgefühl, Rückstoß und Botstärke. Die Werte stehen oben in der Datei in `WAFFEN` und `BOTSTUFEN`.
7. Ton anhören: Lautstärken, Richtung im Einzelspiel, Musik je Karte. Sind die Treffertöne kräftig genug, stört der Herzschlag?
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
- **Mr. MB und Mr. M:** Aus nächster Nähe sieht man Übergänge an Handgelenken und Achseln.
- **Mr. J und Mr. Kiff** sind einfacher geformt als die beiden anderen, weil es für sie nur Fotos gibt.
- **Gesichter:** Aus der Nähe stilisiert, Mimik gibt es nicht.
- **Letzte Reserve** ist mit 6 Leben oft nach 1,5 bis 3 Minuten vorbei. Mehr Leben stellst du in der Runde ein.
- **Bots** wissen, wo Fundstücke liegen. Gegner bemerken sie nur durch Sehen, Hören oder Treffer.
- **Taschenlampen** werfen keine Schatten, ihre Reichweite endet aber an Wänden.
- **Schwer** schießt noch oft mit der Startpistole (36 % der Abschüsse).
- **Nachbearbeitung:** Aus `examples/jsm` stammt das Grundgerüst (`Pass.js`). Leuchten, Umgebungsschatten und Kantenglättung sind eigene Shader, weil die fertigen über die Bildteilung hinweglaufen.
