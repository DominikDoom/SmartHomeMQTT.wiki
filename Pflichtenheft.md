
# Pflichtenheft Smart Home
## Einleitung
### Auftraggeber
 
| ![THM Logo](https://www.thm.de/_thm/logos/thm.svg) | Modul Softwarequalität|
|--|--|
|Ansprechparter: ⁣⁣ ⁣ ⁣  ⁣ ⁣ ⁣⁣ ⁣ ⁣ ⁣ ⁣ ⁣ ⁣ ⁣ ⁣ ⁣ ⁣ ⁣ ⁣ ⁣ ⁣ ⁣ ⁣ ⁣| Prof. Dr. Christian Überall |

### Auftragnehmer
Richardt Reckling & Dominik Reh

### Abstract
Das Projekt ist ein Smart-Home-Prototyp und beinhaltet Front- und Backend für Steuerung eines Smart Homes über einen Windows-PC. Der Nutzer kann ***Fenster***, ***Heizungsthermostate***, sowie ***Steckdosen*** in der Oberfläche hinzufügen und steuern. Das Programm bietet Einstellungsmöglichkeiten und Automatismen, über die z.B. automatisch die Temperatur angepasst werden kann.

## Auftrag
Entwicklung eines Programms (Front- und Backend), welches Status für Heizungsthermostate, Fenstersensoren und Steckdosen visualisieren kann. Sobald ein definierter Status erreicht ist, soll dieses bearbeitet werden.
Smart-Home-Geräte kommunizieren über einen öffentlichen MQTT-Broker mit dem Programm.

Relevante Geräte und ihr Status sind:
- Heizungsthermostat
	- An / Aus
	- Eingestellte Temperatur
- Fenstersensor
	- Offen / Geschlossen
- Steckdose
	- An / Aus

Das Programm muss folgende Interaktionen mit den Sensoren ermöglichen:
- Hinzufügen von Thermostaten, Fenstersensoren und Steckdosen (mit
Verwendungsort, wie z.B. Wohnzimmer, Schlafzimmer, usw.)
- Einstellen der Temperatur über Frontend
- Öffnen und Schließen der Fenster über Frontend
- Ein- und Ausschalten der Steckdosen

### Weitere Anforderungen
- Dokumentation
	- Ausführliche Code-Doku (Kommentare)
	- UML Klassen- und Zustandsdiagramm
- Umfassende Unit-Tests
	- Optimal Test Coverage > 80%

## Technische Rahmenbedingungen
Das Steuerungsprogramm ist als WPF (Windows Presentation Foundation)-Anwendung für Windows konzipiert.
Das Frontend wird dahingehend über XAML konstruiert. Data Binding und das MVVM-Prinzip werden genutzt, um die Backend-Logik von der Nutzeroberfläche zu trennen.
Der verwendete MQTT-Broker ist öffentlich und erreichbar über broker.hivemq.com.
Um auf dem öffentlichen Broker versehentliches Mithören oder Verwechslung mit anderen Instanzen der Software zu vermeiden, wird je Client eine UUID erzeugt, welche Teil des Topic-Strings ist. Somit kann gewährleistet werden, dass nur Frontends mit Kenntnis dieser einzigartigen ID das Topic abonnieren können.

## Bearbeitungszeit
Das Projekt muss bis **Dienstag, 13. September 2022** fertiggestellt sein.
Die verfügbare Arbeitszeit entspricht dabei grob **drei Tagen**.

## Benötigte Software / Hardware
Als Smart Home-Anwendung ist die Software für das fertige Produkt auf diverse physische Sensoren angewiesen, welche für diesen Prototyp des Umfangs halber allerdings ***simuliert*** werden.

## Problemanalyse
Erwartete Probleme:
- Kommunikation mit und über den Broker
	- Lösungsansatz: Verwendung vorgefertigter Libraries, spezifisch [MQTTnet](https://github.com/dotnet/MQTTnet)
- Strikte Trennung von Front- und Backend zur Steigerung der Qualität und Stabilität
	- Lösungsansatz: Verwendung von striktem MVVM und Data Binding

## Qualitätsanforderungen
- Dokumentation (siehe [oben](#weitere-anforderungen))
- Hohe Stabilität
- Intuitive Bedienung ohne Einführung

## Entwicklung
- 11.09.2022
	- Aufsetzen des Github-Repos
	- Erstellen der MVVM-Struktur mit benötigten View Models
	- Einfaches Back- und Frontend
		- Verbindung und Kommunikation mit dem Broker
- 12.09.2022
	- Schreiben von noch fehlenden Tests und Dokumentationskommentaren
	- Ausarbeitung UML Klassen- und Zustandsdiagramm
- 13.09.2022
	- Vorstellung und Rücksprache
