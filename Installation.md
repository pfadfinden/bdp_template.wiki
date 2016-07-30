**Wichtiger Hinweis:**

Die Versionen 1.x.x sind für die TYPO3 Versionen 6.2.x geeignet
Die Versionen 2.x.x sind für die TYPO3 Versionen 7.6.x LTS geeignet

## TYPO3 7.6.x LTS
1: Installiere alle benötigten Erweiterungen(news, gridelements, etc.) laut README.md

2: Lade die aktuelle Version des Templates unter [Github Releases](https://github.com/pfadfinden/bdp_template/releases) als .zip Datei herunter.

![releases](https://cloud.githubusercontent.com/assets/13420422/17269800/edf1f864-5652-11e6-9f37-f326b1f22bfa.PNG)

3: Entpacke die Dateien und erstelle eine neue .zip mit dem Namen _bdp_template.zip_, die die Dateien(README.md, etc.) direkt im Root-Verzeichnis liegen hat:

![installation](https://cloud.githubusercontent.com/assets/13420422/17269808/7002660e-5653-11e6-91c6-a1fa9097f014.PNG)

4: Logge dich als Administrator im Backend deiner TYPO3 Installation an und wähle den Menüpunkt Adminwerkzeuge/Erweiterungen.

5: Am oberen Bildschirmrand findest du das kleine Upload Icon "Erweiterung hochladen", klicke dies an. Es erscheint ein Formular in dem du die zuvor erstellte .zip-Datei des Templates angibst und auf Hochladen klickst.

![installation_upload](https://cloud.githubusercontent.com/assets/13420422/17269782/65d5b420-5652-11e6-8684-97d88cc4cd2c.PNG)

6: In der Liste "Erweiterungen verwalten" findest du nun die Erweiterung BdP Template. Aktiviere diese Klick auf das Bausteinsymbol vor dem Dateinamen.

**Achtung: Bitte deaktiviert die Erweiterung css_styled_content, bei Migration aus einer alten Installation sollte der Migrationsassistent von fluid_styled_content ausgeführt werden.**

![installation_2](https://cloud.githubusercontent.com/assets/13420422/17269809/70260582-5653-11e6-9a26-e2952bc2510d.PNG)
![installation_3](https://cloud.githubusercontent.com/assets/13420422/17269810/7041e40a-5653-11e6-87b4-af34d0960c89.PNG)

## Update
Folge den Anweisungen 2. - 5. der Installation, allerdings muss beim upload der Erweiterung die Option _Überschreiben_ ausgewählt werden.

![update](https://cloud.githubusercontent.com/assets/13420422/17269783/65ff0c12-5652-11e6-8795-b33892fc2c67.PNG)