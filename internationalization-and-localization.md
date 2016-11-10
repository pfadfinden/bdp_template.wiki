# Internationalisierung und Lokalisierung
## Default Sprache im Backend setzen
Dem PageTS der Root-Seite folgenden Code hinzufügen 
```
# Anzeige Default-Sprache im Backend als Deutsch festlegen
mod.SHARED {
   defaultLanguageFlag = de
   defaultLanguageLabel = Deutsch
}
```
## Sprache hinzufügen
Über Liste-->Root Page(id=0) Website-Sprache hinzufügen
![select_language](https://cloud.githubusercontent.com/assets/13420422/20181598/180ba94e-a75f-11e6-8a79-8da2b6696d17.PNG)
## Realurl
Der Realurl-Konfiguration die PreVars anpassen, sodass der Parameter &L=  berücksichtigt wird.
```
'preVars' => 
    array (
      0 => 
      array (
        'GETvar' => 'L',
        'valueMap' => 
        array (
          'en' => '1',
        ),
        'noMatch' => 'bypass',
      ),
    ),
```

## Template Konfiguration anpassen
### Konstanten anpassen:
![config](https://cloud.githubusercontent.com/assets/13420422/20181770/c07277de-a75f-11e6-9717-a8b54e820986.PNG)
### Setup anpassen:
```
config.linkVars = L(0-1)
config.sys_language_mode = content_fallback; 0
config.sys_language_overlay = 1
config.sys_language_softMergeIfNotBlank = tt_content:image, sys_file_reference
# Bedingung für Seiten mit der Sprach-ID 2 (hier Englisch)
[globalVar = GP:L = 1]
   # ID der Frontend-Sprache, ISO-Kennung und Locale setzen
   config.sys_language_uid = 1
   config.language = en
   config.locale_all = en_UK.UTF8
[global]
```