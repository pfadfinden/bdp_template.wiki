**Wichtiger Hinweis:**

Die Versionen 5.x.x sind für die TYPO3 11.5.x. LTS Versionen geeignet.
Die Versionen 4.x.x sind für die TYPO3 10.4.x. LTS Versionen geeignet.

Ab Version 4 wird nur noch die Installation über den [Composer](https://getcomposer.org/) standardmäßig unterstützt. Grundlegende Informationen über die TYPO3 Installation im Composer Mode findet sich im [Installation and Upgrade Guide](https://docs.typo3.org/m/typo3/guide-installation/master/en-us/QuickInstall/Composer/Index.html).

## TYPO3 11.5 LTS
Erstelle ein eigenes Composer Project für die neue Website. Ein Beispiel findest du hier:

```
{
  "name": "pfadfinden/stamm-weise-dose-website",
  "description": "Beispiel composer.json für eine BdP TYPO3 Website",
  "type": "project",
  "license": "GPL-2.0-or-later",
   "config": {
    "platform": {
      "php": "7.4.1"
    },
    "sort-packages": true,
    "allow-plugins": {
      "typo3/cms-composer-installers": true,
      "typo3/class-alias-loader": true,
      "helhum/dotenv-connector": true
    }
  },
  "minimum-stability": "stable",
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/pfadfinden/bdp_template.git"
    }
  ],
  "require": {
    "php": ">=7.4.1",
    "friendsoftypo3/tt-address": "^7.0",
    "georgringer/news": "^10.0",
    "georgringer/numbered-pagination": "^1.0",
    "helhum/dotenv-connector": "^3.0",
    "helhum/typo3-console": "^7.1",
    "helhum/typo3-secure-web": "^0.3.2",
    "lochmueller/staticfilecache": "^12.4",
    "pfadfinden/bdp_template": "^5.0.0",
    "typo3-console/composer-auto-commands": "^v0.5.2",
    "typo3/cms-about": "^11.5",
    "typo3/cms-adminpanel": "^11.5",
    "typo3/cms-backend": "^11.5",
    "typo3/cms-belog": "^11.5",
    "typo3/cms-beuser": "^11.5",
    "typo3/cms-core": "^11.5",
    "typo3/cms-dashboard": "^11.5",
    "typo3/cms-extbase": "^11.5",
    "typo3/cms-extensionmanager": "^11.5",
    "typo3/cms-filelist": "^11.5",
    "typo3/cms-filemetadata": "^11.5",
    "typo3/cms-fluid": "^11.5",
    "typo3/cms-fluid-styled-content": "^11.5",
    "typo3/cms-form": "^11.5",
    "typo3/cms-frontend": "^11.5",
    "typo3/cms-impexp": "^11.5",
    "typo3/cms-info": "^11.5",
    "typo3/cms-install": "^11.5",
    "typo3/cms-lowlevel": "^11.5",
    "typo3/cms-opendocs": "^11.5",
    "typo3/cms-recordlist": "^11.5",
    "typo3/cms-recycler": "^11.5",
    "typo3/cms-redirects": "^11.5",
    "typo3/cms-reports": "^11.5",
    "typo3/cms-rte-ckeditor": "^11.5",
    "typo3/cms-scheduler": "^11.5",
    "typo3/cms-seo": "^11.5",
    "typo3/cms-setup": "^11.5",
    "typo3/cms-sys-note": "^11.5",
    "typo3/cms-tstemplate": "^11.5",
    "typo3/cms-viewpage": "^11.5"
  },
  "scripts": {
    "typo3-cms-scripts": [
      "typo3cms install:fixfolderstructure"
    ],
    "post-autoload-dump": [
      "@typo3-cms-scripts"
    ],
    "post-install-cmd": [
      "@staticfilecache"
    ],
    "post-update-cmd": [
      "@staticfilecache"
    ],
    "dbupdate": [
      "typo3cms database:updateschema \"*\""
    ],
    "staticfilecache": [
      "ln -sf ../../private/typo3temp/tx_staticfilecache public/typo3temp/tx_staticfilecache"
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

Update die Extension normal über den composer:
```
composer update pfadfinden/bdp_template --with-all-dependencies
```

Update den TYPO3 core:
```
composer update typo/cms-* --with-all-dependencies
```