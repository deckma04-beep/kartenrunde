# Kartenrunde

Bayerische Karten- und Würfelspiele im Browser: **Schnauz** (2 bis 9 Spieler), **Grasobern** (4 Spieler), **Schafkopf** (4 Spieler), die Würfelspiele **Chic** und **Luing** (je 2 bis 9 Spieler) und das Trinkspiel **Busfahrer** (2 bis 9 Spieler).
Man spielt allein gegen Computer-Gegner oder online mit Freunden.

## Online spielen

1. Seite öffnen, Namen eingeben und „Schnauz-Tisch eröffnen“ oder „Grasobern-Tisch eröffnen“ tippen.
2. Den angezeigten Link an die Freunde schicken. Sie brauchen keine Anmeldung.
   Oder ihnen den Tisch-Code sagen (6 Zeichen). Wer die App schon offen hat, tippt ihn unter „Online mit Freunden“ bei „Einem Tisch beitreten“ ein.
3. Wenn alle sitzen, „Spiel starten“ tippen. Freie Plätze übernimmt der Computer.

Das Gerät des Gastgebers ist der Tisch: Es mischt, teilt aus und prüft die Regeln. Jeder Mitspieler
bekommt nur seine eigenen Karten zu sehen. Die Nachrichten laufen über öffentliche MQTT-Server
(HiveMQ, EMQX, Eclipse) per WebSocket. Das klappt auch im Mobilfunk und in fremden WLANs.
Klappt das nicht, verbinden sich die Geräte direkt (WebRTC über [PeerJS](https://peerjs.com/)).
Der Gastgeber muss die Seite geöffnet lassen, solange gespielt wird.
Verliert ein Mitspieler die Verbindung, spielt der Computer für ihn weiter. Öffnet er den Link erneut
und gibt denselben Namen ein, sitzt er wieder auf seinem Platz.

## Hausregeln Schnauz

- Jeder startet mit drei Bierdeckeln. Wer die wenigsten Punkte hat, gibt einen ab.
- Drei Gleiche zählen immer 30½, auch drei Asse. Schnauz (31) beendet die Runde sofort.
- Nur der Erste, der seinen letzten Bierdeckel verliert, darf schwimmen, und nur einmal pro Spiel.
  Wer danach seinen letzten Deckel verliert, ist sofort raus. Verlieren zwei gleichzeitig ihren letzten Deckel, schwimmt keiner.
- Jeder darf pro Runde nur einmal schieben. Danach muss er tauschen oder klopfen. Hat schon jemand geklopft, darf jeder nachklopfen und seine Karten behalten, auch wenn er schon geschoben hat. Schieben alle hintereinander, kommen drei neue Karten vom Stapel in die Mitte.
- Spielmodus (auf der Schnauz-Kachel, online wählt ihn der Gastgeber):
  - **Bis zum Sieger**: Gespielt wird, bis nur noch einer übrig ist. Der gewinnt.
  - **Bis zum ersten Verlierer**: Das Spiel endet, sobald der Erste ganz raus ist. Der hat verloren, alle anderen gewinnen.

## Schafkopf

Einstellungen (auf der Schafkopf-Kachel, online wählt sie der Gastgeber):

- Lange Karte (32 Karten, je 8) oder kurze Karte (24 Karten, je 6).
- Ansagen „Mit Steigern“ oder „1. ist 1.“ (jeder sagt einmal an, kein Erhöhen, wer zuerst ein Solo ansagt, spielt).
- Immer dabei: Sauspiel, Solo, Wenz. Zuschaltbar: Geier, Farbwenz, Hochzeit, unbekanntes Sauspiel.
- Wenn keiner spielt: Ramsch, neu mischen (der Nächste gibt) oder Kreuzspiel (diagonal gegenüber zusammen, zählt wie ein Sauspiel).
- Turniermodus nach den Regeln vom Schafkopfrennen: 32 Spiele oder 2 × 32, Rufspiel – Farbwenz – Geier – Wenz – Solo ohne Erhöhen, Kreuzspiel wenn keiner spielt, Plus-Minus-Wertung (Rufspiel ±1/2/3, Solo +6/−2, Schneider 9/3, Schwarz 12/4). Farbwenz und Geier zuschaltbar. Die Liste wird automatisch geführt.

Rangfolge: Sauspiel < Hochzeit < Solo (alle Soli gleich). Kontra bis zur ersten Karte, Re auf die erste oder zweite Karte danach.

Sauspiel: Wird die gerufene Farbe angespielt, muss der Partner die Sau zugeben. Davonlaufen (die Farbe ohne die Sau anspielen) darf er nur,
wenn er beim allerersten Stich rauskommt und mindestens drei Karten der Farbe hat (die Sau mitgezählt).
Beim Ansagen sieht man nur, wer spielen will, nicht welches Spiel. Angezeigt wird nur das Spiel, das am Ende gespielt wird (Hochzeit wird offen angeboten).

Tarif: Sauspiel 5, Solo 10, Hochzeit 20, Schneider +5, Schwarz +10, jeder Laufende +5. Tout, Kontra und Re je ×2.
Nach jedem Spiel zeigt ein Fenster die Abrechnung.

## Schafkopf lernen
Auf der Schafkopf-Kachel startet „Schafkopf lernen“, ein geführter Kurs in vier Stufen. Jedes Kapitel bringt einen kurzen Input und danach einfache Spielsituationen („Welche Karte spielst du?“). Man kann bei jedem Kapitel einsteigen; „Weitermachen“ springt zum ersten offenen Kapitel.

**Stufe 1: Anfänger.** Grundlagen in Kürze, Karten und Augen, Trümpfe im Sauspiel, Bedienen und Stechen, Sauspiel: Ansagen und Partner, Erste Spielzüge, Gute Gewohnheiten und typische Fehler.

**Stufe 2: Amateur.** Zählen und Abrechnen, Solo/Wenz und Co., Hochzeit/Ramsch/Kontra, Das Sauspiel ganz genau (Rufen, gesperrt, Davonlaufen, lange und kurze Karte), Hochzeit und unbekanntes Sauspiel, Schafkopf-Sprache, Wann spielst du ein Sauspiel?, Richtig ausspielen, Als Partner mitspielen, Als Gegner im Sauspiel.

**Stufe 3: Fortgeschrittene.** Das Farbsolo, Der Wenz, Farbwenz und Geier (jeweils für lange und kurze Karte), Welches Spiel sagst du an?, Klug ansagen und rufen, Zusammenspiel und Zeichen, Feinheiten in der Abwehr, Solo/Wenz/Geier spielen, Mitzählen und Ruhe bewahren.

**Stufe 4: Profis.** Alleinspiel für Profis, Gegen das Solo, Kniffe im Sauspiel, Rechnen/lesen/Schneider steuern, Kopf/Tisch/Nerven.

Die Tipps sind sinngemäß und in eigenen Worten nach den Strategie-Seiten von sauspiel.de und den Grundsätzen aus „Schafkopf – Mit Taktik zum Erfolg“ (Stefan Dillig) und einem Schafkopf-Kompendium (Schafkopfregeln der Schafkopfschule, pagat.com, Wikipedia) zusammengefasst. Wo das offizielle Regelwerk von der App abweicht (z. B. beim Davonlaufen), erklärt der Kurs die App-Regel und nennt die Abweichung; die Spielsituationen sind selbst ausgedacht.

Geschaffte Kapitel bekommen einen Haken, der im Browser gespeichert bleibt. Danach kommt das **Übungsspiel** mit langer oder kurzer Karte gegen drei Computer mit Hilfen: Trümpfe in der Hand sind gold umrandet, ein Hinweiskasten erklärt, was gerade passiert, beim Ansagen gibt es eine Empfehlung, „Tipp zeigen“ schlägt eine Karte mit Begründung vor, und nach jedem Stich steht da, wer ihn warum gewinnt. Weiter geht es erst, wenn man „Weiter“ drückt.

**Mitzählen:** In jedem Schafkopf-Spiel auf diesem Gerät gibt es neben „Liste“ den Knopf „Mitzählen“. Er zeigt, wie viele Trümpfe schon gefallen sind und welche die anderen noch haben, die Augen jedes Spielers und wie viel der eigenen Partei noch zu 61 (oder 60) fehlt. Im Online-Spiel gibt es ihn nicht, weil die Mitspieler-Geräte die alten Stiche nicht bekommen.

**Training (nur auf diesem Gerät):**
- **Ansage-Trainer** (lange oder kurze Karte): Ein zufälliges Blatt und eine Sitzposition; du wählst Sauspiel, Hochzeit, Solo, Wenz, Farbwenz, Geier oder Weiter. Die App bewertet jede Möglichkeit nach den Faustregeln des Kurses (gut, spielbar, riskant, zu schwach) mit Begründung und schätzt, wie viele Stiche du abgibst.
- **Fehlerkiste:** Aufgaben aus dem Kurs, die nicht auf Anhieb klappen, landen in der Kiste und kommen wieder, bis sie sitzen.
- **Abschlusstest je Stufe:** 10 gemischte Aufgaben aus der Stufe; ab 8 auf Anhieb richtig gibt es das Abzeichen 🏅.
- **Zählfragen:** Alle zwei Stiche fragt die App, wie viele Trümpfe die anderen noch haben oder wie viele Augen deine Partei hat, und löst dann auf. Im Übungsspiel an, sonst über den Knopf „Zählfragen“.
- **Rückblick:** Nach jedem Spiel zeigt die Abrechnung bis zu drei Stellen, an denen du anders als der Tipp gespielt oder angesagt hast, mit Begründung, und nach einem verlorenen Spiel fünf Fragen zur Fehlersuche.
- **Spiel nachspielen:** Ein fertiges Spiel Stich für Stich durchgehen, mit den Karten aller Spieler und den Augen.
- **Spielstärke der Computer:** Locker, Normal oder Stark (auf der Schafkopf-Kachel). Locker spielt öfter mal eine beliebige Karte, reizt vorsichtiger und gibt kein Kontra; Stark spielt als Gegner gezielter aus (kurzer Weg, langer Weg, Rufarbe frei).

## Chic (Würfelspiel)

Nach Chicago, mit drei Würfeln und Bierfilzen.

- Einser zählt 100, Sechser 60, 2 bis 5 ihren Wert (z. B. 1-1-4 = 204). Ohne 1 und 6 ist es ein Fisch, das Niedrigste.
- Chic auf 1 (drei Einser auf den ersten Wurf): sofort raus, die eigenen Bierfilze kommen aus dem Spiel.
  Chic auf 2 oder 3 zählt 300 und muss das Rundenende abwarten.
- Zwei Sechser: zu einer 1 umdrehen (der andere Würfel kommt in den Becher) oder als 120 liegen lassen. Geht auch mit einem Sechser, der schon vom Wurf davor liegt, solange noch ein Wurf übrig ist. Drei Sechser auf einen Wurf werden zu zwei Einsern.
- Einser und Sechser darf man nach jedem Wurf selbst auswählen und stehen lassen (auch einen einzelnen Sechser). Angezeigt werden alle Würfe des Zugs und bei jedem Spieler sein Ergebnis.
- Der Vorleger würfelt bis zu dreimal, die anderen höchstens so oft wie er und dürfen vorher aufhören. „Mit is schid“: Bei Gleichstand gewinnt, wer zuerst dran war (mit Pop-up).
- Verteilen: Wer tief ist, nimmt einen Bierfilz aus dem Topf (Spieler + 1) und legt vor. Runterspielen: Wer hoch ist, legt einen ab. Wer zuletzt Filze hat, zahlt die Runde.
- Würfeln: Eine Hand hält Lederbecher und Bierfilzl zusammen, schüttelt, dreht um und hebt den Becher ab. Die Würfel liegen dann auf dem Bierfilzl (`bilder/bierfilzl.webp`), liegen gelassene Würfel daneben.
- Eigene Kurzrufe nur am Chic-Tisch: „Chic ihr fotzen!“, „Wer hat denn dir as würfln glernt!“, „Lo steh!“, „Fischyyyy!“, „Des is zweng!“.
- Einblendungen: „107 is gspiem!“, „108 die lacht!“, „Mit is schid!“, Chic und Fisch. Bei jedem Fisch (auf 1, 2 oder 3) kommt zufällig eine von drei Animationen: Ein Angler zieht die Fische an Land, der Becher geht auf und darunter liegen 1 bis 3 Fische, oder einer schaut einer Frau im Dirndl unter den Rock und findet einen Fisch („Fisch! Hier riecht's nach Fisch!“). Legt der Vorleger den Fisch vor, heißt es „Fischerrunde!“ (vorgelesen nur bei Fisch auf 1), sonst „Fisch! Sepp würfelt einen Fisch.“

## Auf einem Gerät

Chic, Luing und Busfahrer gehen auch mit mehreren Leuten an einem Handy. Die Spieler legt man im Menü an
(„Spieler auf diesem Gerät“). Die Liste bleibt gespeichert und gilt für alle drei Spiele.
- **Chic:** Spielart „Auf einem Gerät“ wählen, dazu 0 bis 8 Computer. Wer dran ist, steht unten und würfelt.
- **Luing:** Wie bei Chic, Computer wahlweise dazu. Vor jedem Zug eines Menschen kommt „Gib das Handy an …“, damit keiner die Würfel des Vorgängers sieht.
- **Busfahrer:** Beim Raten und Busfahren sind die Karten sowieso offen. In der Pyramide kommt vor jeder
  Entscheidung „Gib das Handy an …“. Erst dann sieht nur dieser Spieler seine Karten.

## Luing (Lügen-Moia mit Bierdeckeln)

Online, gegen Computer oder auf einem Gerät, ab 2 Spielern.
- Werte von unten: 31, 32, 41 … 65, dann die Pasche 1-1 bis 6-6, ganz oben der Moia (2-1).
- Wer dran ist, würfelt, schaut heimlich unter den Becher und sagt mehr an als der Vorgänger. Lügen ist erlaubt.
- Der Nächste deckt auf, oder er glaubt es und würfelt selbst neu. Dann muss er mehr ansagen. Die Würfel des Vorgängers ungesehen weitergeben geht nicht. Nach dem Moia geht nur noch Moia.
- **Mindestens mit:** Statt mehr anzusagen, darf man nach dem eigenen Wurf und Anschauen „mindestens mit“ sagen, die Würfel so lassen oder blind neu würfeln und weitergeben. „Mit“ darf öfter hintereinander kommen. Wer danach aufdeckt, muss den ursprünglichen Wert nennen, sonst kriegt er den Bierdeckel. Bis dahin sind die Zahlen der Runde in der Anzeige versteckt.
- Beim Aufdecken: Ist der Wurf niedriger als angesagt, kriegt der Ansager einen Bierdeckel, sonst der Aufdecker. Beim Moia sind es zwei. Gleich viel zählt hier als richtig. Der Verlierer fängt die nächste Runde an.
- Bierdeckel werden gesammelt. Mit der Grenze (3, 5 oder 7, vorher einstellbar) schwimmt man, beim nächsten Verlieren ist man tot.
- Spielmodus wie bei Schnauz: bis zum Sieger oder bis zum ersten Verlierer (der zahlt).

## Busfahrer (Trinkspiel)

Ohne Computer-Spieler, online oder auf einem Gerät. Vor dem Start wählt man:
- **Normal** oder **Spritti** (für echte Säufer: alle Schlucke doppelt).

Bayerisches Blatt mit 36 Karten. Bei mehr als 7 Spielern kommt ein zweiter Stapel dazu.

1. **Raten:** Reihum zieht jeder drei Karten. Karte 1: einfarbig (Herz, Gras) oder zweifarbig (Eichel, Schellen)? Karte 2: höher oder tiefer? Karte 3: innerhalb, außerhalb oder gleich? Nach dem Raten liegt die Karte verdeckt da und wird per Tipp umgedreht. Wer falsch rät, trinkt 1, 2 oder 3 Schlucke. Die drei Karten kann man in der Pyramide ablegen.
2. **Pyramide:** 15 verdeckte Karten (5-4-3-2-1). Der Gastgeber deckt sie von unten einzeln auf. Wer den Wert hat, legt ab und verteilt 1 bis 5 Schlucke pro Karte, auch auf mehrere Leute aufgeteilt. Oder er behält die Karte und pokert auf eine höhere Reihe. Wer Schlucke bekommt, sieht ein Pop-up: „Prost!“ oder „Sauf!“ im Wechsel, darunter „(Name) verteilt (Anzahl) Schlucke an dich.“
3. **Busfahren:** Wer die meisten Karten übrig hat, fährt Bus (Lenkrad). Der Zweite ist Beifahrer (Sitz) und trinkt mit. Bei Gleichstand um Platz 2 sucht der Busfahrer aus. Bei Gleichstand um Platz 1 fahren beide, ohne Beifahrer. Vier Karten liegen verdeckt. Bei jeder sagt der Fahrer höher, tiefer oder gleich, dann wird eine neue Karte gezogen, die verdeckte umgedreht (auch bei falsch) und die neue daraufgelegt. Falsch heißt 1, 2, 3 oder 4 Schlucke, je nach Karte, und zurück zu Karte 1. Die Karten bleiben liegen, verglichen wird dann mit der obersten Karte auf dem Platz. Fertig ist er, wenn er alle vier hintereinander richtig hat.

Verliert jemand die Verbindung, spielt der Computer für ihn weiter, bis er wieder da ist.

## Tisch und Regeln
- Bei Schnauz, Chic, Luing und Busfahrer sitzen alle rund um einen Tisch, du unten. Gespielt wird im Uhrzeigersinn: Wer links neben dir sitzt, kommt nach dir dran. Die kleinen Nummern zeigen die Reihenfolge ab dir, in der Tischmitte steht, wer gerade dran ist.
- Wer die alte Ansicht lieber mag: Im Zahnrad (Einstellungen) unter „Ansicht der Mitspieler“ zwischen **Tischansicht** und **Klassisch** wählen. Die Wahl bleibt auf dem Gerät gespeichert.
- Das „?“ oben im Spiel öffnet die Spielregeln, ohne das Spiel zu verlassen.

## Online: Chat, Kurzrufe und Ton

- „Chat“ öffnet das Chatfenster. Getippte Nachrichten werden nicht vorgelesen.
- „Rufen“ öffnet die Kurzrufe (Schneller!, A geh weida!, Gruzefix!, Danksche!, I hab ned bastard gsagt du bastard!, Hosn obi!, Papi Pap Cruised!, Gabelstapler Wwwwww!, Bist du hässlich!, Lääämmiii!, Deckeeeeeeeer!, Das war weniger wie nix!). Sie werden bei allen am Tisch laut abgespielt.
- Unter Einstellungen → „Deine Kurzrufe“ nimmt jeder seine Rufe mit der eigenen Stimme auf. Am Tisch kommt immer die Stimme des Gastgebers, egal wer den Ruf drückt. Hat der Gastgeber einen Ruf nicht eingesprochen, kommt die Aufnahme des Rufers (oder eines anderen am Tisch). Gibt es gar keine Aufnahme, liest die Computerstimme vor.
- Die Aufnahmen liegen nur im Browser, in dem sie eingesprochen wurden. Mit „Aufnahmen sichern“ speichert man sie als Datei, mit „Aufnahmen laden“ holt man sie in einem anderen Browser oder auf einem neuen Handy zurück.
- Über das Zahnrad (Einstellungen) stellt jeder auf seinem Gerät drei Bereiche getrennt ein, jeweils mit Schalter und Lautstärkeregler: **Zwischenrufe** (Kurzrufe und Ansagen), **Spielsounds** (Karten, Mischen, Klopfen, Würfeln) und **Musik**.
- Alle Kurzrufe haben eine feste Aufnahme in `sounds/rufe/`. Sie läuft, solange der Gastgeber den Ruf nicht selbst eingesprochen hat.
- Bei Chic und Luing gibt es zusätzlich den Ruf „… an Deckel greing!“. Er nennt automatisch den aktuellen Wert: bei Chic den schlechtesten Wurf der Runde (z. B. „162 an Deckel greing!“), bei Luing den zuletzt aufgedeckten Wurf. Die Computerstimme liest ihn vor, aufnehmen lässt er sich nicht.
- Auch einige Pop-ups werden vorgelesen: bei Chic „107 is gspiem!“, „108 die lacht!“, „Mit is schid!“ und „Fischerrunde!“, bei Luing „Moia!“ und „Gelogen!“, beim Busfahrer „Prost!“ und „Sauf!“. Sie hängen an Schalter und Lautstärke der Zwischenrufe.

## Geräusche

`sounds/karte.mp3` (Karte legen), `sounds/mischen.mp3` (Karten mischen) und `sounds/wuerfel1.mp3`/`wuerfel2.mp3` (Würfeln, abwechselnd) sind eigene Aufnahmen.
Fehlen sie oder laden sie nicht, erzeugt die App die Geräusche wie bisher selbst.

## Musik

In `sounds/musik/` liegen sechs Blasmusik-Stücke, eigens für das Spiel mit KI erstellt. Sie laufen nach dem ersten Antippen leise im Hintergrund, gemischt nacheinander. In den Einstellungen gibt es Schalter, einen fein einstellbaren Lautstärkeregler (im leisen Bereich besonders fein, Standard sehr leise) und „Nächstes Stück“. Ist das Handy gesperrt oder die Seite im Hintergrund, pausiert die Musik.

## Dateien

- `index.html` – die ganze App (Spiellogik, Darstellung, Online-Teil)
- `karten/` – die 36 Kartenbilder (`c<Farbe*9+Wert>.webp`; Farbe 0 Eichel, 1 Gras, 2 Herz, 3 Schellen; Wert 0 = 6er bis 8 = Ass)
- `vendor/peerjs.min.js` – PeerJS 1.5.5 (MIT-Lizenz, siehe `vendor/PEERJS-LICENSE`)

## Lokal testen

```bash
python3 -m http.server 8080
```

Dann `http://localhost:8080` öffnen.
