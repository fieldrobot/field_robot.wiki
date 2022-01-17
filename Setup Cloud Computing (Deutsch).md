Willkommen bem Setup des Cloud Computings!

Dies ist eine Anleitung zum Einrichten einer nutzbaren Arbeitsumgebung in der Cloud. Die folgende Anleitung bezieht sich auf Google's Cloud Platform. Analoge Setups dürften jedoch auch bei anderen Anbeitern möglich sein.

Bitte immer berücksichtigen, dass die Dienste der Google Cloud Platform Geld kosten.

# Google Cloud Setup

Gehe zur [Websites von Google Cloud](http://console.cloud.google.com) und logge dich mit deinem Google Konto ein.

![Website von Google Cloud](https://github.com/fieldrobot/field_robot/wiki/google_cloud.png)

Nun wirst du aufgefordert werden, mehrere Setup-Schritte durchzuführen. Wenn du sämtiche Schritte erledigt hast gehe auf [Google Cloud Console](). Ggf. wirst du nach dem Setup auch automatisch dorthin umgeleitet.

![Google Cloud Console](https://github.com/fieldrobot/field_robot/wiki/google_cloud_console.png)  

Nach dem ersten Einrichten nutzt du automatisch das [Google Cloud Free Program](https://cloud.google.com/free/docs/gcp-free-tier). Dieses ermöglicht dir das Testen der Umgebung, ohne dass dir Kosten entstehen.

Allerdings können mit dem Free Program keine GPUs genutzt werden. Dementsprechend muss ein Upgrade auf ein kostenpflichtiges Cloud-Rechnungskonto durchgeführt werden. Das kostenlose Guthaben kann trotzdem weiterhin genutzt werden. (Zumindest beim Verfassen dieser Dokumentation.)

Eine Anleitung zum Upgrade findest du [hier](https://cloud.google.com/free/docs/gcp-free-tier#how-to-upgrade).

# Google Cloud konfigurieren

GPUs sind eine begrenzt Ressource. Für jeden Nutzer gibt es entsprechend ein begrenztes [Kontingent](https://cloud.google.com/compute/quotas). Dieses muss zunächst erhöht werden. Für die Nutzung eines Servers auf 1.

Über das Burger-Menü auf der Linken seite können die Kontingente eingestellt werden: IAM & Admin > Quotas. (Die deutsche Benennung variiert wahrscheinlich etwas.)

![Google Cloud Quota](https://github.com/fieldrobot/field_robot/wiki/google_cloud_quota.png)

Beim Filter der verschiedenen Kontingente kann nun "GPU" eingegeben werden.
Zum einen muss das Kontingent für alle Regionen auf mindestens 1 erhöht werden. Zum anderen muss das Kontingent für die Region des später ausgewählten Rechenzentrums auf mindestens 1 erhöht werden.
Für die Standard-Rechenzentren ist jedoch standardmäßig ein ausreichend hohes Kontingent eingestellt.

Da wir eine Tesla K80 GPU verwendet werden, bitte sicherstellen, dass folgende Kontingente auf mindestens 1 stehen:
![Google Cloud Quota All Regions](https://github.com/fieldrobot/field_robot/wiki/google_cloud_qouta_all_regions.png)
![Google Cloud Quota US Central 1](https://github.com/fieldrobot/field_robot/wiki/google_cloud_qouta_us_central1.png)

Für das erhöhen der Kontingente bitte [diesen Guide](https://cloud.google.com/docs/quota#requesting_higher_quota) berücksichtigen.

# den Server erstellen

Nun kann der eigentliche Server erstellt werden. Dazu kann [diese Anleitung](https://cloud.google.com/compute/docs/gpus/create-vm-with-gpus#create_vms_with_attached_gpus) als Leitfaden genutzt werden. Allerdings können nicht alle Schritte aus dieser Anleitung durchgeführt werden. Konkret das Installieren der GPU Treiber hat mit einer alternativen Methode besser funktioniert.

Zunächst muss man über das Bürger-Menü in den Bereich der VM Instanzen.
![Google Cloud VM Instances](https://github.com/fieldrobot/field_robot/wiki/google_cloud_vm_instances.png)

Nun ist die Virtuelle Maschine zu erstellen.
![Google Cloud create VM Instance](https://github.com/fieldrobot/field_robot/wiki/google_cloud_create_VM_instance.png)

Hier können allgemeine Einstellungen an der VM vorgenommen werden. Name etc. sind natürlich frei wählbar.
![Google Cloud general VM Configuration](https://github.com/fieldrobot/field_robot/wiki/google_cloud_general_vm_configuration.png)

Damit die GPU zur Verfügung steht, sind folgende Einstellungen notwendig.
![Google Cloud VM Instances](https://github.com/fieldrobot/field_robot/wiki/google_cloud_machine_configuration.png)

Auch muss noch das Betriebssystem ausgewählt und der Festplattenspeicher erhöht werden.
![Google Cloud VM Boot Disk](https://github.com/fieldrobot/field_robot/wiki/google_cloud_vm_boot_disk.png)
![Google Cloud VM Boot Disk Details](https://github.com/fieldrobot/field_robot/wiki/google_cloud_vm_boot_disk_details.png)

Alle weiteren Einstellungen können unverändert bleiben.

Die VM kann jetzt über den Button unten auf der Seite erstellt werden.

# den Server einrichten

Für das Einrichten des Servers wird nichts außer dem Webbrowser benötigt, da der SSH Zugriff über den Webbrowser erfolgen kann.

Zunächst muss man über das Bürger-Menü in den Bereich der VM Instanzen.
![Google Cloud VM Instances](https://github.com/fieldrobot/field_robot/wiki/google_cloud_vm_instances.png)

Wählt man eine VM an, kann die VM über die drei Punkt gestartet werden. Nach dem Erstellen startet sie automatisch. Fährt man die VM später herunter, muss dies natürlich manuell gemacht werden.
![Google Cloud VM Instances](https://github.com/fieldrobot/field_robot/wiki/google_cloud_vm_instance_options.png)

Ist die VM gestartet, kann über folgenden Button eine SSH-Verbindung im Webbrowser aufgebaut werden. Dabei ist darauf zu achten, dass der Browser das Pop-Up nicht blockiert.
![Google Cloud VM Instances](https://github.com/fieldrobot/field_robot/wiki/google_cloud_vm_start_ssh.png)

Ein SSH Browserfenster sieht ungefährt so aus.
> Hier fehlt ein Bild!

## Vorhaben

1. Installation der Grafiktreiber
2. Installation der GUI
3. Installation von VirtualGL
4. Installation von TurboVNC

## Setup

### Installation der Grafiktreiber

### Installation der GUI

### Installation von VirtualGL

### Installation von TurboVNC

# den Client einrichten

Wird noch ergänzt.

# korrekte Nutzung der Arbeitsumgebung

Wird noch ergänzt.

# Tips & Hinweise

- Fahre die Cloud Virtual MAchine immer herunter, wenn du sie nicht nutzt. Ansonsten kann es ziemlich teuer werden.
- Manchmal wird beim Versuch, die VM zu starten, die Fehlermeldung angezeigt, dass nicht ausreichende Ressourcen zur verfügung stünden. Dies ist eine Notwendigkeit beim Cloud Computing. Es gibt zwei Möglichekeiten: Entweder einen anderen Standort/ein anderes Rechenzentrum einrichten oder warten. Wir empfehlen zu warten, da auch andere Rechenzentren Ressourcenmangel haben.
    
    Es ist jedoch zu berücksichtigen, dass unterschiedilche Regionen einen unterschiedlichen Ressourcenmangel haben. Am zuverlässigsten sind allgemein die Server in Nordamerika (meist in den USA).
- Wenn man mit mehreren Personen zusammen arbeitet empfiehlt es sich, auch eine Cloud VM zu teilen. Dazu kann das Google Cloud Platform Projekt mit den anderen Teammitgliedern geteilt werden. Es darf nicht vergessen werden, die notwendigen Berechtigungen zu aktivieren.