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
```

### Grundsätze

1. **Sicherheit im Code, nicht im Prompt.** Höchstgeschwindigkeit, Mindestabstand, Greifkraft und Not-Stopp sind feste Grenzen in `safety/`. Keine höhere Schicht (eigener Code, Modell, LLM) kann sie umgehen.
2. **Reflexe lokal, Planung darf langsam sein.** Anhalten und Ausweichen laufen auf dem Pi. Alles über das Netzwerk ist Planung.
3. **Jede Schicht testbar.** Hardware hinter einer Schnittstelle, damit Skills und Logik auch mit einem Mock getestet werden können.
4. **Erst fest programmiert, dann gelernt.** Jede gelernte Fähigkeit wird gegen eine programmierte Basislinie verglichen.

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
- [ ] M3: `skills/` (fahren, Arm-Posen, greifen) und `api/` für Fernsteuerung vom Laptop
- [ ] M4: YOLOE-Hausschuh-Erkennung auf dem Pi (ohne eigenes Training)
- [ ] M5: Datenkreislauf und erstes eigenes Modell (YOLO26n)
- [ ] M6: Abschlussmission „Hausschuh bringen“ mit programmiertem Greifen
- [ ] M7: MCP-Demonstration mit Claude
- [ ] M8: Teleoperation, Datensatz, ACT-Training, Vergleich mit Basislinie

---

## Offene Punkte

- Hiwonder-SDK: Schnittstellen für Mecanum und Arm im Detail prüfen
- Not-Stopp: Hardware-Taster zusätzlich zur Software-Grenze?
- MasterPi wird von LeRobot nicht unterstützt: eigene Roboterklasse nötig
- ACT-Inferenz auf dem OMEN mit Streaming oder reduziert auf dem Pi?

## Lizenz

Noch offen.
