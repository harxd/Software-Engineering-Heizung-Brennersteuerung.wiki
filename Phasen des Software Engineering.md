## Requirement Engineering

### Funktionale Anforderungen

| Anforderung   | Titel                        | Beschreibung                                                                 |
|---------------|-----------------------------|------------------------------------------------------------------------------|
| **REQ-F01**   | Umgebungstemperatursimulation| Das System simuliert die Umgebungstemperatur im Sekundentakt                 |
| **REQ-F02**   | Sollwerteingabe             | Der Benutzer kann einen Sollwert eingeben                                     |
| **REQ-F03**   | Automatisierte Brennerschaltung | Die Steuerlogik schaltet den Brenner bei Bedarf ein/aus                     |
| **REQ-F04**   | Sicherheitsmodul            | Ein Sicherheitsmodul erkennt Grenzüberschreitungen                            |
| **REQ-F05**   | UI                          | Das UI zeigt Ist-, Soll- und Brennerstatus an                                 |

### Nicht-funktionale Anforderungen

| Anforderung    | Titel                    | Beschreibung                                                                |
|----------------|-------------------------|-----------------------------------------------------------------------------|
| **REQ-NF01**   | Universelle Lauffähigkeit| Die Software ist auf Windows und Linux lauffähig                             |
| **REQ-NF02**   | Reaktionszeit           | Die Reaktionszeit auf Temperaturveränderung beträgt max. 2 s                 |
| **REQ-NF03**   | Testbarkeit             | Die Software ist testbar mit Unit-Tests                                      |
| **REQ-NF04**   | Sauberer Code           | Lesbarer Code mit PEP8-Konformität                                          |

## Architektur

Schichtenarchitektur:
- Präsentation: Ausgabe der Simulation
- Logik: Regelung/Steuerung
- Daten: Sensor-Simulation

![Klassendiagramm.png](./media/Klassendiagramm.png)  
![Sequenzdiagramm.png](./media/Sequenzdiagramm.png)

## Design

Jede Hauptfunktionalität wird als Modul entworfen und getestet.  
Module: `sensor`, `control`, `safety`, `burner`, `ui`

![Moduldiagramm.png](./media/Moduldiagramm.png)

## Implementierung

- Programmiersprache: Python
- Git für Versionskontrolle (öffentlich auf GitHub)
- Branches für Iterationen
- pytest für Unit-Tests (leichter als unittest)
- draw.io für Architektur/Diagramme

## Software Test

- Unit-Tests: Automatisiertes Testen einzelner Komponenten
- Integrationstests: Überprüfung des Zusammenspiels der Komponenten
- Systemtests: Gesamtsystemprüfung unter realistischen Bedingungen