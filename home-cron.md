Erstellen Sie die Skript-Datei uptimelog.sh:







>nano uptimelog.sh
>chmod +x uptimelog.sh


a) Installieren Sie die CIFS/SMB-Pakete, falls sie noch nicht installiert sind:


>sudo apt install cifs-utils
b) Mounten Sie das Remote-Verzeichnis:

Zuerst erstellen Sie einen Mount-Punkt (Verzeichnis):


>sudo mkdir -p /mnt/data
Dann mounten Sie die Netzwerkfreigabe:


>sudo mount -t cifs //192.168.0.136/data /mnt/data -o username=USERNAME,password=PASSWORD
Ersetzen Sie USERNAME und PASSWORD durch die Anmeldedaten, die für die Freigabe benötigt werden.

Ändern Sie das Skriptnano uptimelog.sh, um den gemounteten Pfad zu verwenden: Ändern Sie die Pfadangabe im Skript von //192.168.0.136/data/ auf den gemounteten Pfad /mnt/data:


>echo "$(date) - VM ist online" >> /mnt/data/uptimelog.txt

Testen Sie das Skript: Führen Sie das Skript aus, um sicherzustellen, dass es funktioniert:

bash
Code kopieren
>./uptimelog.sh
Prüfen Sie danach, ob die Datei uptimelog.txt im gemounteten Verzeichnis /mnt/data/ die Zeile mit dem Datum und der Nachricht enthält.

Damit wird jedes Mal, wenn Sie das Skript uptimelog.sh ausführen, das aktuelle Datum und die Meldung VM ist online in die Datei uptimelog.txt geschrieben.

Lassen Sie mich wissen, ob Sie weitere Anpassungen benötigen!






Du:
erstellen sie einen cron-job der die datei jede minute ausführt
ChatGPT:
ChatGPT
Um einen Cron-Job zu erstellen, der das Skript uptimelog.sh jede Minute ausführt, können Sie die folgenden Schritte durchführen:

Schritte:
Stellen Sie sicher, dass das Skript korrekt funktioniert. Testen Sie das Shell-Skript zuerst manuell, um sicherzustellen, dass es wie gewünscht ausgeführt wird:

bash
Code kopieren
./uptimelog.sh
Öffnen Sie die Cron-Tabellen-Konfiguration: Sie können die Crontab-Datei bearbeiten, um einen neuen Cron-Job hinzuzufügen:

bash
Code kopieren
crontab -e
Beim ersten Mal werden Sie möglicherweise aufgefordert, einen Texteditor auszuwählen (wählen Sie nano, wenn Sie unsicher sind).

Fügen Sie den Cron-Job hinzu: Um das Skript jede Minute auszuführen, fügen Sie diese Zeile am Ende der Crontab-Datei hinzu:

bash
Code kopieren
* * * * * /pfad/zu/ihrem/skript/uptimelog.sh
Ersetzen Sie /pfad/zu/ihrem/skript/ mit dem tatsächlichen Verzeichnis, in dem Ihr uptimelog.sh-Skript gespeichert ist. Zum Beispiel, wenn das Skript in Ihrem Home-Verzeichnis unter ~/scripts/ liegt, wäre der Pfad ~/scripts/uptimelog.sh.
Speichern Sie die Crontab-Datei:

Wenn Sie den Editor nano verwenden, drücken Sie CTRL + X, dann Y, und Enter, um die Datei zu speichern.
Überprüfen Sie, ob der Cron-Job aktiv ist: Sie können prüfen, ob der Cron-Job erfolgreich hinzugefügt wurde, indem Sie die Liste der geplanten Cron-Jobs anzeigen:

bash
Code kopieren
crontab -l
Überprüfen Sie die Ausführung: Das Skript wird nun jede Minute ausgeführt. Sie können das Logfile uptimelog.txt überprüfen, um sicherzustellen, dass neue Einträge hinzugefügt werden:

bash
Code kopieren
cat /mnt/data/uptimelog.txt
Beispiel für die Cron-Zeile:
bash
Code kopieren
* * * * * /home/username/uptimelog.sh
