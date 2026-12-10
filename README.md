# F1 Coach – Overlay-Coach für F1 25

Ein Overlay für **F1 25** auf dem PC: zeigt dir während der Fahrt, wo du Zeit verlierst, und gibt dir nach der Session konkrete Tipps.

- **Kurven-Coaching:** Bremspunkte, Scheitel-Tempo und Gaspunkt im Vergleich zu deiner eigenen schnellsten Runde
- **Renningenieur mit Stimme:** Abstände, Sprit, Batterie, Reifen, Schäden, Wetter
- **Strategie:** Reifen-Prognose, Undercut, Safety-Car-Stopp, Regen
- **Tipps nach der Session** – passt sich an deinen Fahrstil an und merkt sich deinen Fortschritt pro Strecke

## Installieren

1. Unter **[Releases](../../releases/latest)** die Datei **`F1-Coach.exe`** herunterladen.
2. In einen eigenen Ordner legen (z. B. `C:\F1 Coach`) und starten. Die App speichert ihre Daten in diesem Ordner.
3. Zeigt Windows *„Der Computer wurde durch Windows geschützt“*: **Weitere Informationen → Trotzdem ausführen**.
   (Die App ist nicht kostenpflichtig signiert, deshalb kennt Windows sie noch nicht.)

Python oder sonst etwas muss **nicht** installiert werden.

## In F1 25 einstellen

| Einstellung | Wert |
|---|---|
| Grafik → Anzeigemodus | **Randloses Fenster** (im Vollbild ist das Overlay unsichtbar) |
| Telemetrie → UDP-Telemetrie | **An** |
| UDP-Broadcast | **Aus** |
| UDP-IP-Adresse | **127.0.0.1** |
| UDP-Port | **20777** |
| UDP-Sendefrequenz | **60 Hz** |
| UDP-Format | **2026** (2025 geht auch, dann ohne S-Modus-Zonen) |

Tipp: Cockpit-Anzeige und Rangliste des Spiel-HUDs ausblenden, sonst ist alles doppelt.

## Moza-Lenkrad (Pit House) gleichzeitig nutzen

F1 25 kann die Telemetrie nur an **ein** Programm schicken. Deshalb empfängt der Coach die Daten
und reicht sie an Moza Pit House weiter:

1. Im Spiel bleibt alles wie oben (**Port 20777**). In Pit House **nicht** die Ein-Klick-Einrichtung
   für F1 25 benutzen – die stellt das Spiel auf einen anderen Port um.
2. Im Coach **F6** › Reiter **DATEN** › **Weiterleiten an Port** auf **22025** stellen.
3. Pit House öffnen, F1 25 starten – das Lenkrad-Display bekommt jetzt die Daten.

Klappt es nicht, in Pit House nachsehen, welchen Port es für F1 25 erwartet, und diesen Port
im Coach einstellen. Für SimHub: dort den UDP-Port z. B. auf 20778 setzen und im Coach 20778 wählen.

## Tasten

| Taste | Funktion |
|---|---|
| **F6** | Einstellungen (Widgets, Größe, Farbe, Stimme, Meldungen) |
| **F7** | Stimme an/aus |
| **F8** | Widgets mit der Maus verschieben |
| **F9** | Auswertung in die Zwischenablage kopieren |
| **F10** | Overlay ein/aus · schließt das Tipp-Fenster |
| **Strg+F10** | Beenden |

## Probleme?

Liegt neben der EXE eine Datei `f1coach_fehler.txt`, schick sie zusammen mit `f1coach_diagnose.txt` an Julian.
