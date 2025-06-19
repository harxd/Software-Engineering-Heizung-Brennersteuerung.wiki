# Phasen des Software Engineering

## Requirement Engineering

### Funktionale Anforderungen

- **REQ-F01 - Umgebungstemperatursimulation**  
  Das System simuliert die Umgebungstemperatur im Sekundentakt
- **REQ-F02 - Sollwerteingabe**  
  Der Benutzer kann einen Sollwert eingeben
- **REQ-F03 - Automatisierte Brennerschaltung**  
  Die Steuerlogik schaltet den Brenner bei Bedarf ein/aus
- **REQ-F04 - Sicherheitsmodul**  
  Ein Sicherheitsmodul erkennt Grenzüberschreitungen
- **REQ-F05 - UI**  
  Das UI zeigt Ist-, Soll- und Brennerstatus an

### Nicht-funktionale Anforderungen

- **REQ-NF01 - Universelle Lauffähigkeit**  
  Die Software ist auf Windows und Linux lauffähig
- **REQ-NF02 - Reaktionszeit**  
  Die Reaktionszeit auf Temperaturveränderung beträgt max. 2 s
- **REQ-NF03 - Testbarkeit**  
  Die Software ist testbar mit Unit-Tests
- **REQ-NF04 - Sauberer Code**  
  Lesbarer Code mit PEP8-Konformität