# Software Architektur und Design

## Architektur

Schichtenarchitektur:
- Präsentation: Ausgabe der Simulation
- Logik: Regelung/Steuerung
- Daten: Sensor-Simulation

![Klassendiagramm.png](../documentation/Klassendiagramm.png)  
![Sequenzdiagramm.png](../documentation/Sequenzdiagramm.png)

## Design

Jede Hauptfunktionalität wird als Modul entworfen und getestet.  
Module: `sensor`, `control`, `safety`, `burner`, `ui`

![Moduldiagramm.png](../documentation/Moduldiagramm.png)