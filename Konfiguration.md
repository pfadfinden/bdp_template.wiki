# Template
Wähle im Menü Web-->Template aus und bearbeite den Template Datensatz der Anfangsseite der Webseite (root-Template). Solltest du noch kein Template angelegt haben, erstelle einen neuen Template Datensatz.

![template_uebersicht](https://cloud.githubusercontent.com/assets/13420422/16871746/eff9dcd8-4a88-11e6-87d4-e627dac90f10.PNG)

Im Reiter Enthält solltest du im Abschnitt Statische Templates einschließen die Objekte _Content Elements(fluid_styled_content)_, _Content Elements CSS(fluid_styled_content)_, _News(news)_, _Gridelements(gridelements)_, _Classic CSS-based template(cal)_, _Addresses(tt_address)_ und _BdP Website Template(bdp_template)_ in dieser Reihenfolge aktivieren. Speichere anschließend die Änderung am Template Datensatz. 

![template_1](https://cloud.githubusercontent.com/assets/13420422/16869558/af6244ae-4a7d-11e6-8b88-e87f92f25ac1.PNG)

Für alle weiteren Anpassungen wechsel nun in den TypoScript-Object-Browser. 

![template_analyser_uebersicht](https://cloud.githubusercontent.com/assets/13420422/16872317/6cc9d8e6-4a8c-11e6-8936-65c2397870c0.PNG)

Alle wichtigen Einstellungen sind nun unter  [plugin]-->[tx_bdptemplate] zu finden. Dort kannst du diese direkt editieren. Nach Änderungen am Template ist es sinnvoll, zwischengespeicherte Versionen der Webseite zu löschen. Klicke hierfür auf das Blitz-Symbol rechts oben und wähle Frontend-Caches leeren und Allgemeinen Case leeren.

![template_analyser_edit](https://cloud.githubusercontent.com/assets/13420422/16872298/4bdb2d9c-4a8c-11e6-9205-a193deb015c9.PNG)

Wechsele noch in das Menü Web/Seite und editiere die Seiteneigenschaften der Anfangsseite(Weltkugel). Im Reiter Ressourcen findest du das Feld _Seiten-TSconfig einbinden (aus Erweiterungen)_. Wähle dort das Object _BdP Root PageTS(bdp_template)_ aus und speichere die Seite. 

![template_pagets](https://cloud.githubusercontent.com/assets/13420422/16872539/a862171e-4a8d-11e6-9dac-5633b332ec04.PNG)


# Backend

Die Login Seite kann ganz einfach unter Adminwerkzeuge-->Erweiterungen-->Backend an das BdP CD angepasst werden:

 ![](https://cloud.githubusercontent.com/assets/13420422/16869559/af62573c-4a7d-11e6-810d-7f24bf4a63a2.PNG)

In den Einstellungen der Backend-Erweiterung trag ihr folgende Werte ein, wobei ihr auch Hintergrundbild eurer Wahl verwenden könnt

 ![](https://cloud.githubusercontent.com/assets/13420422/16869560/af651774-4a7d-11e6-87c0-b668c48f7fc1.PNG)