# Robotik

Ein Vater-Sohn-Projekt: Ein Roboter mit Raspberry Pi wird **selbst zusammengebaut, in Python programmiert und mit eigenen Modellen trainiert**. Zielgruppe ist ein mathematisch begabter Siebenjähriger (zweisprachig Deutsch/Russisch), angeleitet von einem Data Scientist.

> Leitidee: Die KI zaubert nicht. Sie ruft dieselben Befehle auf, die wir selbst geschrieben haben, und lernt aus Daten, die wir selbst gesammelt haben.

---

## Ziele

| Stufe | Ziel |
|---|---|
| Minimum | Der Roboter findet einen Hausschuh und bringt ihn (schieben, ziehen oder greifen) |
| Mittel | Objekte erkennen, ansteuern, greifen und an einem Zielort ablegen |
| Maximum | Einfache Aufräumaufgaben (z. B. Bauklötze in eine Kiste sortieren) |
| Lernen | Eigene Modelle trainieren, auf den Roboter bringen, mit neuen Daten verbessern |

Bewusst **kein** Ziel: komplettes Zimmeraufräumen. Das schafft kein Hobby-Roboter.

---

## Hardware

- **Roboter:** Hiwonder MasterPi (Mecanum-Fahrwerk, 5-DOF-Arm mit Greifer, Kamera, Ultraschall)
- **Steuerrechner:** Raspberry Pi 5 (4 GB) + Hiwonder-Erweiterungsplatine
- **Trainingsrechner:** HP OMEN Transcend 14 mit NVIDIA RTX-GPU (CUDA)
- **Verbindung:** ausschließlich WLAN (SSH, Jupyter, eigener Server), kein USB-Stick, kein Dongle
- **Ergänzend:** Holz-Bausatz Spritzenhydraulik (Mechanik ohne Elektronik), Gamepad für Teleoperation

---

## Architektur

```
┌──────────────────────── OMEN (Trainingsrechner) ────────────────────────┐
│  Datensammlung  →  Auto-Labeling (YOLOE)  →  Korrektur  →  Training      │
│  Export (NCNN)  →  Deployment auf Pi        Optional: ACT-Policy-Server  │
└───────────────────────────────▲──────────────────────────┬───────────────┘
                                │ Bilder, Logs     WLAN    │ Modelle, Befehle
┌───────────────────────────────┴──────────────────────────▼───────────────┐
│  Raspberry Pi 5 (Roboter)                                                │
│  robotik/                                                                │
│   ├─ hardware/   dünne Schicht über dem Hiwonder-SDK                     │
│   ├─ safety/     harte Grenzen: Tempo, Not-Stopp, Greifkraft, Watchdog   │
│   ├─ skills/     fahren, drehen, Arm-Posen, greifen, ablegen             │
│   ├─ vision/     Kamera, Detektor (NCNN), Zielverfolgung                 │
│   ├─ api/        Netzwerkschnittstelle für Laptop, Gamepad, Notebooks    │
│   └─ mcp/        optional: MCP-Server für LLM-Demonstration              │
└──────────────────────────────────────────────────────────────────────────┘

Gemeinsam genutzt von Simulation und echtem Roboter:
  config/limits.yaml   Sicherheitsparameter mit Herstellerwert, Toleranz, Quelle
  sim/                 Physikmodell und 3D-Simulation (läuft auf dem OMEN)
```

### Grundsätze

1. **Sicherheit im Code, nicht im Prompt.** Höchstgeschwindigkeit, Mindestabstand, Greifkraft und Not-Stopp sind feste Grenzen in `safety/`. Keine höhere Schicht (eigener Code, Modell, LLM) kann sie umgehen.
2. **Reflexe lokal, Planung darf langsam sein.** Anhalten und Ausweichen laufen auf dem Pi. Alles über das Netzwerk ist Planung.
3. **Jede Schicht testbar.** Hardware hinter einer Schnittstelle, damit Skills und Logik auch mit einem Mock getestet werden können.
4. **Erst fest programmiert, dann gelernt.** Jede gelernte Fähigkeit wird gegen eine programmierte Basislinie verglichen.
5. **Erst simuliert, dann echt.** Jede Aufgabe wird zuerst im 3D-Physikmodell durchgespielt. Der echte Roboter bekommt nur Parameter, die in der Simulation innerhalb aller Sicherheitsgrenzen geblieben sind.

---

## Physikmodell und Simulation

Ein Physikmodell des Roboters in Python bildet Mechanik und Antriebe ab, **ohne die Elektronik**. Es dient dazu, Sicherheitsgrenzen festzulegen und für jede Aufgabe optimale Parameter zu berechnen, bevor der echte Roboter sich bewegt.

### Umfang des Modells

| Teil | Modelliert | Nicht modelliert |
|---|---|---|
| Fahrwerk | Geometrie, Masse, Schwerpunkt, Mecanum-Kinematik, Reibung, Schlupf | Motortreiber, PWM |
| Radantriebe | Getriebemotoren als Aktoren: max. Drehzahl, Beschleunigung, Drehmoment | Strom, Spannung, Wärme |
| Arm | 5 Gelenke + Greifer, Gelenkgrenzen, Servo-Geschwindigkeit, Drehmoment, Totzone | Servo-Elektronik, Busprotokoll |
| Objekte | Hausschuh, Klötze, Kiste: Form, Masse, Reibung | Verformung im Detail (Hausschuh nur grob als weicher Körper) |
| Umgebung | Boden (Teppich/Parkett), Wände, Hindernisse | Licht, Kamerarauschen (später für Vision) |

Hinweis: Die Räder des MasterPi werden laut Hersteller von Getriebemotoren angetrieben, nicht von Servos. Servos sitzen im Arm. Das Modell behandelt beide als Aktoren mit Grenzen.

### Werkzeuge

- **Simulator:** MuJoCo (Python-Bindings) als erste Wahl, PyBullet als Alternative
- **Robotermodell:** MJCF/URDF aus Herstellermaßen und CAD-Dateien, ergänzt durch eigene Messungen (Masse, Schwerpunkt, Armlängen)
- **Optimierung:** Optuna oder einfache Gittersuche über die Aufgabenparameter
- **Rechner:** OMEN (die Simulation läuft nicht auf dem Pi)

### Sicherheitsparameter und Toleranzen

Alle Grenzen stehen an **einer** Stelle (`config/limits.yaml`) und gelten für Simulation und echten Roboter gleichermaßen. Für jeden Parameter wird festgehalten:

- **Herstellerwert** (Datenblatt, Hiwonder-Doku)
- **eigene Messung** am echten Roboter
- **Betriebsgrenze** = der kleinere der beiden Werte × Sicherheitsfaktor
- **Toleranz**: erlaubte Abweichung zwischen Simulation und Messung, bevor die Simulation als unzuverlässig gilt
- **Quelle** und Datum

| Parameter | Herstellerwert | Messung | Sicherheitsfaktor | Betriebsgrenze | Toleranz Sim ↔ Real |
|---|---|---|---|---|---|
| Fahrgeschwindigkeit linear | TBD | TBD | 0,5 | TBD | ±10 % |
| Drehgeschwindigkeit | TBD | TBD | 0,5 | TBD | ±10 % |
| Beschleunigung / Bremsweg | TBD | TBD | 0,5 | TBD | ±2 cm Bremsweg |
| Mindestabstand zu Hindernissen | – | – | – | TBD | – |
| Gelenkwinkel je Armgelenk | TBD | TBD | Rand 5° | TBD | ±2° |
| Gelenkgeschwindigkeit | TBD | TBD | 0,5 | TBD | ±10 % |
| Servo-Drehmoment | TBD | – | 0,6 | TBD | – |
| Greifkraft / Schließwinkel | TBD | TBD | 0,5 | TBD | ±3° |
| Nutzlast des Arms | TBD | TBD | 0,5 | TBD | – |
| Kippsicherheit (Schwerpunkt bei ausgestrecktem Arm mit Last) | – | TBD | Reserve 30 % | TBD | – |
| Akkuspannung minimal | TBD | – | +5 % | TBD | – |
| Dauerbetrieb | ca. 60 min | TBD | 0,8 | TBD | – |
| Watchdog (Verbindungsverlust → Stopp) | – | – | – | TBD ms | – |

`TBD` wird aus den Herstellerangaben und den ersten Messungen gefüllt. Ohne ausgefüllten Wert ist die zugehörige Bewegung gesperrt.

### Ablauf für jede Aufgabe

1. **Aufgabe beschreiben**, z. B. „Hausschuh 1 m vor dem Roboter greifen und zum Startpunkt bringen“.
2. **In 3D modellieren**: Szene mit Roboter, Objekt und Boden aufbauen.
3. **Parameter optimieren**: Fahrweg, Geschwindigkeit, Anfahrwinkel, Armposen, Greifkraft. Ziel ist Erfolgsquote und Zeit, unter der harten Nebenbedingung, dass keine Sicherheitsgrenze verletzt wird.
4. **Robustheit prüfen**: dieselbe Aufgabe mit gestreuten Werten (Reibung, Objektlage, Masse, ±Toleranz) wiederholen. Nur Parameter übernehmen, die auch dort sicher bleiben.
5. **Am echten Roboter ausführen**, zuerst mit reduzierter Geschwindigkeit, dabei messen und protokollieren.
6. **Abgleich**: Abweichung Simulation ↔ Realität gegen die Toleranzen prüfen. Liegt sie außerhalb, wird zuerst das Modell korrigiert, nicht die Grenze aufgeweicht.

Für den Junior: Die Simulation ist der „Probe-Roboter im Computer“. Dort darf alles schiefgehen, der echte Roboter macht nur, was der Probe-Roboter schon geschafft hat.

### Experimentierfeld: verrückte Aufgaben

Die Simulation ist auch ein Spielplatz. Hier probieren wir Dinge aus, die der Hersteller nie vorgesehen hat, und lassen uns von der Physik sagen, ob sie gehen. Ein begründetes „Nein“ ist dabei ein vollwertiges Ergebnis.

| Experiment | Physikalische Frage | Erste Einschätzung |
|---|---|---|
| Springen aus dem Stand | Kann der Arm genug Impuls erzeugen, um das Fahrwerk abheben zu lassen? | Unwahrscheinlich: Arm ist leicht im Vergleich zum Fahrwerk, Servos zu schwach. Gut als Rechenübung (Impuls, Kraft, Masse) |
| Sprung über eine Rampe | Welche Rampe, welches Tempo, welche Flughöhe, wie hart die Landung? | Machbar, aber Landestoß ist das Risiko für Arm und Räder. Nur mit Weichmatte und kleiner Höhe |
| Stütze mit dem Arm | Kann sich der Roboter mit dem Arm am Boden abstützen und die Vorderräder anheben („Wheelie“)? | Grenzfall: Servo-Drehmoment im Schultergelenk entscheidet |
| Drift und Pirouetten | Wie schnell darf er sich drehen, bevor er rutscht oder kippt? | Machbar, Grenze aus Reibung und Schwerpunkt |
| Rampe hochfahren | Maximaler Steigungswinkel ohne Durchrutschen oder Kippen, mit und ohne Last im Greifer | Machbar, gute Übung für Reibung und Schwerpunkt |
| Haus aus Bauklötzen | Wie genau muss der Arm greifen und ablegen, damit ein Turm/eine Wand stehen bleibt? | Einfache Türme und Wände realistisch, Dach schwierig |
| Bauen mit Rampe | Roboter fährt selbst eine Rampe hoch, um höhere Etagen zu erreichen | Kombiniert Rampenlimit, Kippsicherheit mit Last und Ablagegenauigkeit. Das anspruchsvollste Experiment |
| Hindernisparcours | Optimale Bahn durch Engstellen mit Mecanum-Seitwärtsfahrt | Machbar, gut für Optimierung |

#### Schadensmodell

Für Stunts reichen die normalen Betriebsgrenzen nicht. Zusätzlich wird in `config/limits.yaml` festgelegt, was der Roboter **aushält**, nicht nur was er im Alltag darf:

- maximale Stoßbeschleunigung am Chassis (Landung, Aufprall)
- maximale Fallhöhe je Untergrund (Parkett, Teppich, Weichmatte)
- maximales Drehmoment pro Servo über Dauer (Überlast, Blockieren)
- maximale Kontaktkraft am Greifer und an den Armgliedern
- Kipp- und Überschlagsgrenze

Ein Experiment gilt in der Simulation nur dann als „bestanden“, wenn es **mit Reserve** unter allen Schadensgrenzen bleibt, auch bei gestreuten Werten.

#### Regeln für Stunts

1. Jeder Stunt läuft zuerst nur in der Simulation.
2. Stöße und Landungen bildet jeder Simulator nur ungenau ab. Simulationsergebnisse für Stunts sind deshalb Richtwerte, keine Freigabe.
3. Am echten Roboter nur mit deutlich größerer Reserve als in der Simulation, auf Weichmatte, mit kleiner Höhe beginnend und mit Not-Stopp in Reichweite.
4. Was in der Simulation knapp ist, wird am echten Roboter nicht probiert.

#### Ausbau: Lernen in der Simulation

Für Stunts ist bestärkendes Lernen (Reinforcement Learning) in der Simulation der natürliche nächste Schritt: Der Probe-Roboter probiert tausende Varianten, die Belohnung bestraft jede Verletzung der Schadensgrenzen. Training auf dem OMEN (GPU-beschleunigte MuJoCo-Varianten laufen unter Linux bzw. WSL2).

---

## Modelle

| Aufgabe | Startpunkt | Weg |
|---|---|---|
| Hausschuh erkennen | YOLOE-26 (Open Vocabulary, Prompt „slipper“) | Klassen fixieren, nach NCNN exportieren, auf dem Pi testen |
| Eigener Detektor | YOLO26n, Vortraining mit Objects365 (enthält Klasse „Slippers“) | Feintuning auf eigenen Bildern (eigene Hausschuhe, eigener Boden) |
| Greifen | Programmiertes Greifen (Basislinie) | später LeRobot/ACT aus Demonstrationen per Gamepad |
| Sprachsteuerung | Claude über MCP | nur Demonstration, nicht für die eigentliche Steuerung |

Richtwert: YOLO26n läuft als NCNN-Export auf der CPU des Pi 5 mit etwa 15 Bildern pro Sekunde.

### Datenkreislauf

1. Pi fährt und speichert Bilder mit Zeitstempel und Pose.
2. OMEN beschriftet automatisch mit einem großen YOLOE-Modell.
3. Wir korrigieren die Fehler (Aufgabe für den Junior: „Hausschuh: ja/nein?“).
4. Training auf dem OMEN, Auswertung auf einem festen Testsatz.
5. Export und Deployment auf den Pi, dann wieder Schritt 1.

---

## Lernpfad (8 Wochen + Ausbau)

Zwei bis drei Einheiten pro Woche, je 20–30 Minuten. Jede Einheit verändert genau eine Sache.

| Woche | Thema | Ergebnis |
|---|---|---|
| 0 | (Papa allein) Pi einrichten, WLAN, SSH, Hiwonder-Image, erster Fahrtest | Der erste gemeinsame Moment ist ein Erfolg |
| 1 | Zusammenbau: Fahrwerk und Räder (Junior), Arm und Verkabelung (gemeinsam) | Roboter steht, alle Teile benannt (DE/RU) |
| 2 | Erstes Python übers WLAN: vorwärts, rückwärts, drehen, Schleifen | Roboter fährt ein Quadrat |
| 3 | Mecanum: Seitwärtsfahrt, Vektoren mit Pfeilen auf Papier | Roboter fährt ein Dreieck ohne zu drehen |
| 4 | Ultraschall: Abstand messen, „wenn–dann“ | Roboter hält vor der Wand an |
| 5 | Arm: Winkel, Gelenke, Posen | Roboter greift einen Klotz |
| 6 | Kamera: Farben erkennen, Ball verfolgen | Roboter folgt einem roten Ball |
| 7 | „Lernen“: Fotos sammeln, Modell auf dem OMEN trainieren | Roboter erkennt die eigenen Hausschuhe |
| 8 | Abschlussmission | Hausschuh finden, hinfahren, zu Papa bringen |
| 9–10 | Demonstration: Claude steuert über MCP dieselben Funktionen | Verstehen, was ein LLM-Agent wirklich tut |
| danach | Teleoperation per Gamepad, Demonstrationen sammeln, ACT trainieren | Vergleich: gelerntes vs. programmiertes Greifen |

### Zusammenbau: typische Fehler

- Servos **vor** dem Aufstecken des Servohorns in Mittelstellung bringen.
- Kabel auf Reihenfolge und Polung prüfen, so verlegen, dass beim Drehen nichts klemmt.
- Schrauben in eine Magnetschale, jeden Schritt fotografieren.

---

## Meilensteine

- [ ] M0: Hardware geliefert, Pi im WLAN erreichbar, Hiwonder-Demo läuft
- [ ] M1: Roboter gebaut, kalibriert, alle Achsen bewegen sich
- [ ] M2: Paket `robotik` mit `hardware/` und `safety/`, Tests mit Mock
- [ ] M2a: Herstellerangaben gesammelt, Roboter vermessen, `config/limits.yaml` vollständig
- [ ] M2b: Physikmodell (MJCF/URDF) in MuJoCo, Fahrwerk und Arm validiert gegen Messungen
- [ ] M3: `skills/` (fahren, Arm-Posen, greifen) und `api/` für Fernsteuerung vom Laptop, jede Fähigkeit vorher in der Simulation optimiert
- [ ] M4: YOLOE-Hausschuh-Erkennung auf dem Pi (ohne eigenes Training)
- [ ] M5: Datenkreislauf und erstes eigenes Modell (YOLO26n)
- [ ] M6: Abschlussmission „Hausschuh bringen“ mit programmiertem Greifen
- [ ] M7: MCP-Demonstration mit Claude
- [ ] M8: Teleoperation, Datensatz, ACT-Training, Vergleich mit Basislinie
- [ ] M9: Experimentierfeld: Schadensmodell, erste Stunts und Bauklotz-Haus in der Simulation
- [ ] M10: Ausgewählte Experimente mit großer Reserve am echten Roboter

---

## Offene Punkte

- Hiwonder-SDK: Schnittstellen für Mecanum und Arm im Detail prüfen
- Not-Stopp: Hardware-Taster zusätzlich zur Software-Grenze?
- CAD-Dateien (STL/STEP) des MasterPi bei Hiwonder anfragen, sonst Modell aus eigenen Messungen
- Hausschuh in der Simulation: starrer Körper als Näherung oder weicher Körper?
- MasterPi wird von LeRobot nicht unterstützt: eigene Roboterklasse nötig
- ACT-Inferenz auf dem OMEN mit Streaming oder reduziert auf dem Pi?

## Lizenz

Noch offen.
