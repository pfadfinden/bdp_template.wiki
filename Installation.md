**Wichtiger Hinweis:**

Die Versionen 4.x.x sind für die TYPO3 10.4.x. LTS Versionen geeignet.

Ab Version 4 wird nur noch die Installation über den [Composer](https://getcomposer.org/) standardmäßig unterstützt. Grundlegende Informationen über die TYPO3 Installation im Composer Mode findet sich im [Installation and Upgrade Guide](https://docs.typo3.org/m/typo3/guide-installation/master/en-us/QuickInstall/Composer/Index.html).

## TYPO3 10.4 LTS
Erstelle ein eigenes Composer Project für die neue Website. Ein Beispiel findest du hier:

```
{
  "name": "pfadfinden/stamm-weise-dose-website",
  "description": "Beispiel composer.json für eine BdP TYPO3 Website",
  "type": "project",
  "license": "GPL-2.0-or-later",
  "config": {
    "platform": {
      "php": "7.4"
    },
    "sort-packages": true
  },
  "minimum-stability": "stable",
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/pfadfinden/bdp_template.git"
    }
  ],
  "require": {
    "php": "^7.4",
    "b13/container": "^1.3",
    "friendsoftypo3/tt-address": "^5.2",
    "georgringer/news": "^8.5",
    "helhum/dotenv-connector": "^3.0",
    "helhum/typo3-console": "^6.0.0",
    "helhum/typo3-secure-web": "^0.3.1",
    "pfadfinden/bdp_template": "^4.0.0",
    "ssch/typo3-encore": "^3.0",
    "typo3-console/composer-auto-commands": "^0.4.2",
    "typo3/cms-about": "^10.4",
    "typo3/cms-adminpanel": "^10.4",
    "typo3/cms-backend": "^10.4",
    "typo3/cms-belog": "^10.4",
    "typo3/cms-beuser": "^10.4",
    "typo3/cms-core": "^10.4",
    "typo3/cms-dashboard": "^10.4",
    "typo3/cms-extbase": "^10.4",
    "typo3/cms-extensionmanager": "^10.4",
    "typo3/cms-filelist": "^10.4",
    "typo3/cms-filemetadata": "^10.4",
    "typo3/cms-fluid": "^10.4",
    "typo3/cms-fluid-styled-content": "^10.4",
    "typo3/cms-form": "^10.4",
    "typo3/cms-frontend": "^10.4",
    "typo3/cms-impexp": "^10.4",
    "typo3/cms-info": "^10.4",
    "typo3/cms-install": "^10.4",
    "typo3/cms-lowlevel": "^10.4",
    "typo3/cms-opendocs": "^10.4",
    "typo3/cms-recordlist": "^10.4",
    "typo3/cms-recycler": "^10.4",
    "typo3/cms-redirects": "^10.4",
    "typo3/cms-reports": "^10.4",
    "typo3/cms-rte-ckeditor": "^10.4",
    "typo3/cms-scheduler": "^10.4",
    "typo3/cms-seo": "^10.4",
    "typo3/cms-setup": "^10.4",
    "typo3/cms-sys-note": "^10.4",
    "typo3/cms-tstemplate": "^10.4",
    "typo3/cms-viewpage": "^10.4",
    "zeroseven/z7-semantilizer": "^2.1"
  },
  "scripts": {
    "typo3-cms-scripts": [
      "typo3cms install:fixfolderstructure",
      "typo3cms install:generatepackagestates"
    ],
    "post-autoload-dump": [
      "@typo3-cms-scripts"
    ],
    "dbupdate": [
      "typo3cms database:updateschema \"*\""
    ]
  },
  "require-dev": {
    "roave/security-advisories": "dev-latest"
  },
  "extra": {
    "typo3/cms": {
      "root-dir": "private",
      "web-dir": "public"
    }
  }
}
```

## Update
Folge den Anweisungen 2. - 5. der Installation, allerdings muss beim upload der Erweiterung die Option _Überschreiben_ ausgewählt werden.

![update](https://cloud.githubusercontent.com/assets/13420422/17269783/65ff0c12-5652-11e6-8795-b33892fc2c67.PNG)