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

![image](https://github.com/user-attachments/assets/6a31d1b0-ea28-4cc4-953f-2b8221261645)
Beim Fenster das aufpoppt auf „Features hinzufügen“ klicken
Weiter
Features auswählen überspringen (Da sich die nötigen Features durch den vorherigen Klick installieren)
AD DS – Weiter
DHCP-Server – Weiter
Bestätigung – Installieren
Sobald installieren abgeschlossen ist – Schließen
Nun sollte sich im Server-Manager oben rechts ein Gelbes Dreieck befinden
Dort auf „Server zu einem Domänencontroller heraufstufen“
![image](https://github.com/user-attachments/assets/6b6e80f6-9468-4d86-8456-f0fd64ca295a)

Beim Bereitstellungsvorgang:
![image](https://github.com/user-attachments/assets/a3d21564-37e3-4e3f-9c47-b3775f4fb939)

Name der Stammdomäne für unsere Testszenarien sind wie folgt: NACHNAHME.local
Weiter
Hier das DSRM Kennwort vergeben (z.B. Pa$$wort)
![image](https://github.com/user-attachments/assets/0b34acf5-9959-4dfa-8e72-5a729b966474)

Weiter
DNS-Optionen – Weiter
NetBIOS Name – hier sollte nun der NACHNAHME stehen, ohne dem .local
Weiter
Pfade – Weiter
Auswahl prüfen – Weiter
Voraussetzungsüberprüfung – Installieren
Der Server startet sich automatisch nach Beendigung der Installation neu
Im Anmeldebildschirm wie gewohnt mit dem Administrator anmelden
![image](https://github.com/user-attachments/assets/69aa6d89-52af-4f90-b377-baf4d24f4be4)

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
![image](https://github.com/user-attachments/assets/36d00872-52da-4a73-b382-8445f21fc097)

Weiter
Name: Clients
Weiter
![image](https://github.com/user-attachments/assets/18a3b9c8-9e53-4567-9fc4-43cca8215fce)

Ausschlüsse und Verzögerungen – Weiter
Leasedauer – Weiter
Ja, diese Optionen jetzt konfigurieren
Weiter
Router: 192.168.0.1 – Hinzufügen
![image](https://github.com/user-attachments/assets/b0af5a3d-41df-438f-b5c3-cca014fb15a6)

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
![image](https://github.com/user-attachments/assets/d06b59b4-9358-4820-98d5-6325483093e8)

Logindaten = Administrator+Passwort vom Domaincontroller Server
Wenn alles funktioniert hat, poppt nach kurzer Zeit dieses Fenster auf:
![image](https://github.com/user-attachments/assets/d73adeca-45c8-40fb-804d-0590d89c34de)

![Uploading image.png…]()
Nach dieser Meldung die VM neustarten
Beim Loginbildschirm wieder mit den Anmeldedaten vom Domaincontroller Server anmelden
Nun ist der Client Mitglied der Domäne



DHCP und DNS müssen autorisiert werden und zeigen auf das Standardgateway
