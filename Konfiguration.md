
*     Wähle im Menü Web/Liste aus und bearbeite den Template Datensatz der Anfangsseite der Webseite (root-Template). Solltest du noch kein Template angelegt haben, erstelle einen neuen Template Datensatz.
*     Im Reiter Enthält solltest du im Abschnitt Statische Templates einschließen die Objekte css_styled_content, news, gridelements und BdP Template in dieser Reihenfolge aktivieren. Speichere anschließend die Änderung am Template Datensatz.
*     Wechsel nun in das Menü Web/Template. Wähle in der Ansicht Template-Werkzeug die Kategorie BdP Template aus. Es werden dir alle Konfigurationen angezeigt, die du am Template vornehmen kannst. Nach Änderungen klicke auf das Speicher-Symbol (Diskette) am oberen Bildschirmrand. Bei der ersten Installation ist es sinnvoll den kompletten Inhalt von bdp_template/Configuration/TypoScript/Constants/base.ts in die Konstanten zu kopieren und anzupassen.
*     Wechsele noch in das Menü Web/Seite und editiere die Anfangsseite(Weltkugel). Im Reiter Ressourcen findest du das Feld Seiten-TSconfig (PageTS). Kopiere dort den Inhalt von bdp_template/Configuration/PageTS/page.ts herein und speichere die Seite.
*     Nach Änderungen am Template ist es sinnvoll, zwischengespeicherte Versionen der Webseite zu löschen. Klicke hierfür auf das Blitz-Symbol rechts oben und wähle Frontend-Caches leeren und Allgemeinen Case leeren.

# Backend

Die Login Seite kann ganz einfach unter Adminwerkzeuge-->Erweiterungen-->Backend an das BdP CD angepasst werden:

 ![](https://cloud.githubusercontent.com/assets/13420422/16869559/af62573c-4a7d-11e6-810d-7f24bf4a63a2.PNG)

In den Einstellungen der Backend-Erweiterung trag ihr folgende Werte ein, wobei ihr auch Hintergrundbild eurer Wahl verwenden könnt

 ![](https://cloud.githubusercontent.com/assets/13420422/16869560/af651774-4a7d-11e6-87c0-b668c48f7fc1.PNG)