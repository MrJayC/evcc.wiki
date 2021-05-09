## Herzlich Willkommen!

Du hast Interesse, die bei dir erzeugte Solarenergie optimal zu nutzen? Dann bist du hier genau richtig!
Wir beschreiben im folgenden, wie du evcc für dich nutzen kannst.
Damit das klappt, bitte wir dich: Befolge die Anleitung und hilf mit, das Open-Source-Projekt voranzubringen.
Evcc lebt von der freiwilligen und kosenlosen Mitarbeit vieler. Programmierer, Tester, Autoren, Tipp-Gebern und natürlich auch Gönnern.

## Start

So, und nun gleich mal ein Hinweis der Mitwirkenden des Projekts:
Bitte bedenke, dass der aktuelle Stand von evcc nocht nicht fertig und bgesclossen ist und dass es sich um ein nicht-kommerzielles Projekt mit einem Support rund um die Uhr handelt. die Gemeinschaft wird versuchen, dass auch du evcc nutzen kannst und somit die Sonnenenergie optimal nutzen kannst. Ohne Gedult und das Befolgen der Anleitung wird es jedoch selten etwas.
Das heißt, du wirst auch etwas tun dürfen und ggf. Hausaufgaben zu erledigen haben. Aber keine Sorge, die Anleitung wird dich durch alles führen:
Stand heute bestehen die Aufgaben, um evcc ans Laufen zu bekommmen aus einigen manuellen Schritten die du daurcharbeiten musst.
Ist dies für dich zu kompliziert oder wird auf Kenntnissen aufgesetzt, die du (noch) nicht hast, gibt es zwei Optionen: 1) Du folgst der Hinweisen in den jeweiligen Abschnitten und lernst etwas neues hinzu oder 2) du wartest, bis evcc so ausgereift und "fertig" ist, wie du es dir erhoffst.

### Zeig mal her, was für evcc alles zu tun ist

Du bist noch dabei? Prima, dann zeigen wir dir, wie wir uns eine Inbetriebnahme von evcc vorstellen:

![](https://user-images.githubusercontent.com/17777937/115767317-49ecfa80-a3a9-11eb-9311-6c6a941422fd.png) 

Es sind somit insgesamt 7 (!) Schritte durch die wir dich nun führen möchten.

## 1. Anlagenkonfiguration ermitteln

Jetzt bist du erstmal am Zug!
Um evcc zu nutzen, verschaffe dir einen Überblick über deine individuelle Anlge zuhause. Schaue dir dazu das folgende Diagramm an und ordne deine Komponenten und Fahrzeuge zu. Vielleicht hilft dir hierbei sogar ein Blatt Papier und Bleistift?

![](https://evcc.io/img/evcc-schema.svg) 

Weißt du auch, wie die Komponenten untereinander kommunizieren oder verbunden sind?
Hast du die ggf. notwendigen Zugangsdaten, um deren Konfiguration zu prüfen oder anzupassen? Nein, dann los, wende dich an deinen Solateur!

### Messstellen (evcc-Begriff: *meter*)

evcc benötigt die folgenden zwei Messstellen:
- PV-Anlagen-Messstelle: Damit evcc ermitteln kann, wie viel Strom gerade von der Sonne bei dir ankommt.
- Netzübergabe-Messstelle (*grid meter*): Damit evcc weiß, wie viel Überschuss gerade vorhanden ist, um dann deine Hausbatterie oder dein Auto optimal zu laden.
Durch evcc unterstützte Messstellen sind [hier](https://github.com/andig/evcc#meter) aufgelistet.

### Wallbox (evcc-Begriff: *charger*)

Welche Wallbox hast du? Hersteller und genauer Modell sind hier natürlich wichtig.

Jetzt fragst du dich vielleicht "Und was ist mit meinem Auto"? Dann sagen wir "aber du hast doch gar kein Auto."
Nein, Spaß beiseite, zum Einsteig und für die Basiskonfiguration, und um sich erstmal grundlegend mit evcc zu beschäfitgen reichen die oben erwähnten Baustein oder Komponenten aus. Die Konfiguration eines eAutos kommt, wie auch die eines Heimspeichers, zu einem späteren Zeitpunkt.
Durch evcc unterstützte Lademöglichkeiten sind [hier](https://github.com/andig/evcc#charger) aufgelistet.

## 2. Grundinstallation durchführen

Jetzt weißt du, welche Komponnenten bei dir zuhause vorhanden sind. Eine haben wir noch vergessen: Die sogenannte Zielplattform, also die "Komponente", auf der evcc zukünftig 24 Stunden am Tag an 365 Tagen im Jahr laufen soll.
Folgende Zielplattformen werden für evcc bereits bereitgestellt und du musst keine Version selbst erstellen:
- Linux (x86 64 Bit und ARM 32 und 64 Bit; hierzu zählen auch Raspberry Pi)
- Windows (x86 64 Bit und ARM 32 Bit)
- macOS (x86 64 Bit und Apple Silicon M1)
- Docker (Container für diverse Plattformen)

>Bitte beachte, dass du die folgende Grundinstallation durchführen musst, um ggf. notwendige Anfragen über die [Support-Plattform](https://github.com/andig/evcc/discussions) stellen zu können.

Wähle nun eine für dich geeignete Komponente deiner Grundinstallation aus und folge den weiterführenden Links:
- [Linux](linux.md)
- [Windows](windows.md)
- [macOS](macos.md)
- [Docker](docker.md)