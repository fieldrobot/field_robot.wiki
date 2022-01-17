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

# den Server erstellen

# den Server einrichten

# den Client einrichten

# korrekte Nutzung der Arbeitsumgebung

# Tips & Hinweise

- Fahre die Cloud Virtual MAchine immer herunter, wenn du sie nicht nutzt. Ansonsten kann es ziemlich teuer werden.
- Manchmal wird beim Versuch, die VM zu starten, die Fehlermeldung angezeigt, dass nicht ausreichende Ressourcen zur verfügung stünden. Dies ist eine Notwendigkeit beim Cloud Computing. Es gibt zwei Möglichekeiten: Entweder einen anderen Standort/ein anderes Rechenzentrum einrichten oder warten. Wir empfehlen zu warten, da auch andere Rechenzentren Ressourcenmangel haben.
    
    Es ist jedoch zu berücksichtigen, dass unterschiedilche Regionen einen unterschiedlichen Ressourcenmangel haben. Am zuverlässigsten sind allgemein die Server in Nordamerika (meist in den USA).
- Wenn man mit mehreren Personen zusammen arbeitet empfiehlt es sich, auch eine Cloud VM zu teilen. Dazu kann das Google Cloud Platform Projekt mit den anderen Teammitgliedern geteilt werden. Es darf nicht vergessen werden, die notwendigen Berechtigungen zu aktivieren.