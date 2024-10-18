Installation Active Directory Domaincontroller + DHCP
Virtuelle Maschine erstellen:
    • 4GB RAM
    • 2 CPU Kerne
    • 20 GB Festplatte
    • Gen 2. (Hyper-V)
    • Installations ISO: Windows Server 2016/2019
    • (Hyper-V) Netzwerkkarte: 1x Externer und 1x Interner Switch
    • (VMWare) Netzwerkkarte: 1x Bridged 1xVMCustom
Bei der Installation Serverversion mit Desktopdarstellung wählen
Einstellungen am OS:
    • Datum/Uhrzeit kontrollieren
    • Externe/Bridged NW-Karte auf DHCP stellen (Für Internetverbindung am Server)
    • Interne/VMCustom NW-Karte IP Statisch vergeben (192.168.0.1/24), Beim DNS den Server selbst eintragen (192.168.0.1) – Gateway nicht notwendig
    • Computernamen ändern (z.B. ADDC01 (Active Directory Domain Controller))
    • (VMWare) VMWare Tools installieren

Nach dem Neustart im Server Manager:
Verwalten – Rollen und Features hinzufügen
![image](https://github.com/user-attachments/assets/bf5dd02d-6f48-47b0-b4ea-df568d2b1b61)
Weiter
Installationstyp - Rollenbasierte oder featurebasierte Installation
Serverauswahl – Eigenen Server auswählen
Serverrollen – Active Directory-Domänendienste + DHCP


Beim Fenster das aufpoppt auf „Features hinzufügen“ klicken
Weiter
Features auswählen überspringen (Da sich die nötigen Features durch den vorherigen Klick installieren)
AD DS – Weiter
DHCP-Server – Weiter
Bestätigung – Installieren
Sobald installieren abgeschlossen ist – Schließen
Nun sollte sich im Server-Manager oben rechts ein Gelbes Dreieck befinden
Dort auf „Server zu einem Domänencontroller heraufstufen“

Beim Bereitstellungsvorgang:

Name der Stammdomäne für unsere Testszenarien sind wie folgt: NACHNAHME.local
Weiter
Hier das DSRM Kennwort vergeben (z.B. Pa$$wort)

Weiter
DNS-Optionen – Weiter
NetBIOS Name – hier sollte nun der NACHNAHME stehen, ohne dem .local
Weiter
Pfade – Weiter
Auswahl prüfen – Weiter
Voraussetzungsüberprüfung – Installieren
Der Server startet sich automatisch nach Beendigung der Installation neu
Im Anmeldebildschirm wie gewohnt mit dem Administrator anmelden

Danach im Server Manager wieder auf das gelbe Dreieck – DHCP Konfiguration abschließen
Weiter
Commit ausführen
Schließen
(Dies dient zu Autorisierung des DHCP Servers im Active Directory)
Nun zu den DHCP Einstellungen:
Im Server Manager
Tools
DHCP
Hier auf den Server klicken – Dann auf IPv4 rechtsklick – Neuer Bereich…

Weiter
Name: Clients
Weiter

Ausschlüsse und Verzögerungen – Weiter
Leasedauer – Weiter
Ja, diese Optionen jetzt konfigurieren
Weiter
Router: 192.168.0.1 – Hinzufügen

DNS: Kontrollieren, ob die IP 192.168.0.1 eingetragen ist.
Wenn nicht, händisch ergänzen, weiter
Wenn ja, weiter
WINS-Server – weiter
Bereich aktivieren – weiter
Fertig stellen
ADDC + DHCP sind nun fertig konfiguriert
Client in die Domäne einbinden:
Neue Virtuelle Maschine erstellen:
    • 2GB RAM
    • 2 CPU Kerne
    • 15 GB HDD
    • ISO Windows 10
    • Interne Netzwerkkarte/VMNet Netzwerkkarte
Win 10 installieren
Datum/Uhrzeit
Interne NW-Karte auf DHCP/Automatisch beziehen
Computernamen ändern + Domäne beitreten:


Logindaten = Administrator+Passwort vom Domaincontroller Server
Wenn alles funktioniert hat, poppt nach kurzer Zeit dieses Fenster auf:

Nach dieser Meldung die VM neustarten
Beim Loginbildschirm wieder mit den Anmeldedaten vom Domaincontroller Server anmelden
Nun ist der Client Mitglied der Domäne



DHCP und DNS müssen autorisiert werden und zeigen auf das Standardgateway
