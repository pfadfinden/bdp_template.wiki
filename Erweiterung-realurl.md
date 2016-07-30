# Erweiterung realurl

## Beispiel Konfiguration
Template Setup Konfiguration:
```
plugin.tx_cal_controller.sessionPiVars = page_id, type

plugin.tx_cal_controller.view.location.locationViewPid = 51
plugin.tx_cal_controller.view.list.listViewPid = 16
plugin.tx_cal_controller.view.event.eventViewPid = 44
```

Datei _realurl_autoconf.php_ im Ordner _typo3conf_:
```php
<?php
$GLOBALS['TYPO3_CONF_VARS']['EXTCONF']['realurl'] = array(
  '_DEFAULT' =>
  array(
    'init' =>
    array(
      'appendMissingSlash' => 'ifNotFile,redirect',
      'emptyUrlReturnValue' => '/',
      'enableCHashCache' => 1,
    ),
    'pagePath' =>
    array(
      // page id der Startseite
      'rootpage_id' => '1',
    ),
    'fileName' =>
    array(
      'defaultToHTMLsuffixOnPrev' => 0,
      'acceptHTMLsuffix' => 1,
      'index' =>
      array(
        'print' =>
        array(
          'keyValues' =>
          array(
            'type' => 98,
          ),
        ),
        'calendarRSS.xml' =>
        array(
          'keyValues' =>
          array(
            'type' => 151,
          ),
        ),
        'calendar.ics' =>
        array(
          'keyValues' =>
          array(
            'type' => 150,
          ),
        ),
      ),
    ),
    'fixedPostVars' => array(
      // Konfiguration der Detailseite der news-Erweiterung
      'newsDetailConfiguration' => array(
        array(
          'GETvar' => 'tx_news_pi1[year]',
        ),
        array(
          'GETvar' => 'tx_news_pi1[month]',
        ),
        array(
          'GETvar' => 'tx_news_pi1[day]',
        ),
        array(
          'GETvar' => 'tx_news_pi1[news]',
          'lookUpTable' => array(
            'table' => 'tx_news_domain_model_news',
            'id_field' => 'uid',
            'alias_field' => 'title',
            'addWhereClause' => ' AND NOT deleted',
            'useUniqueCache' => 1,
            'useUniqueCache_conf' => array(
              'strtolower' => 1,
              'spaceCharacter' => '-'
            ),
            'languageGetVar' => 'L',
            'languageExceptionUids' => '',
            'languageField' => 'sys_language_uid',
            'transOrigPointerField' => 'l10n_parent',
            'autoUpdate' => 1,
            'expireDays' => 180,
          ),
        ),
      ),
      // Konfiguration der Event-Detailseite der cal-Erweiterung
      'calEventConfiguration' => array(
        0 => array(
          'GETvar' => 'tx_cal_controller[view]',
          'valueMap' =>
            array(

            ),
          'noMatch' => 'bypass',
        ),
        1 => array(
          'GETvar' => 'tx_cal_controller[type]',
          'valueMap' =>
            array(

            ),
          'noMatch' => 'bypass',
        ),
        2 => array(
          'GETvar' => 'tx_cal_controller[year]',
        ),
        3 => array(
          'GETvar' => 'tx_cal_controller[month]',
        ),
        4 => array(
          'GETvar' => 'tx_cal_controller[day]',
        ),
        5 => array(
          'GETvar' => 'tx_cal_controller[uid]',
          'lookUpTable' =>
            array(
              'table' => 'tx_cal_event',
              'id_field' => 'uid',
              'alias_field' => 'title',
              'addWhereClause' => ' AND NOT deleted',
              'useUniqueCache' => 1,
              'enable404forInvalidAlias' => 1,
              'useUniqueCache_conf' =>
                array(
                  'strtolower' => 1,
                  'spaceCharacter' => '-',
                ),
                'autoUpdate' => 1,
                'expireDays' => 180,
            ),
        ),
        6 => array(
          'GETvar' => 'tx_cal_controller[lastview]',
          'noMatch' => 'bypass',
        ),
      ),
      // Konfiguration der Orts-Detailseite der cal-Erweiterung
      'calLocationConfiguration' => array(
        array(
          'GETvar' => 'tx_cal_controller[view]',
          'noMatch' => 'bypass',
        ),
        array(
          'GETvar' => 'tx_cal_controller[type]',
          'noMatch' => 'bypass',
        ),
        array(
          'GETvar' => 'tx_cal_controller[year]',
          'noMatch' => 'bypass',
        ),
        array(
          'GETvar' => 'tx_cal_controller[month]',
          'noMatch' => 'bypass',
        ),
        array(
          'GETvar' => 'tx_cal_controller[day]',
          'noMatch' => 'bypass',
        ),
        array(
          'GETvar' => 'tx_cal_controller[getdate]',
          'noMatch' => 'bypass',
        ),
        array(
          'GETvar' => 'tx_cal_controller[uid]',
          'lookUpTable' =>
          array(
            'table' => 'tx_cal_location',
            'id_field' => 'uid',
            'alias_field' => 'name',
            'addWhereClause' => ' AND NOT deleted',
            'useUniqueCache' => 1,
            'useUniqueCache_conf' =>
            array(
              'strtolower' => 1,
              'spaceCharacter' => '-',
            ),
          ),
        ),
        array(
          'GETvar' => 'tx_cal_controller[lastview]',
        ),
      ),
      // Zuweisung der page-ids auf denen die Erweiterung mit entsprechender Plugin-Konfiguration eingebunden ist zu den realurl-Konfigurationen
      '31' => 'newsDetailConfiguration',
      '46' => 'newsDetailConfiguration',
      '44' => 'calEventConfiguration',
      '51' => 'calLocationConfiguration',
     ),
    'postVarSets' =>
    array(
      '_DEFAULT' =>
      array(
      'dateFilter' => array(
          array(
            'GETvar' => 'tx_news_pi1[overwriteDemand][year]',
          ),
          array(
            'GETvar' => 'tx_news_pi1[overwriteDemand][month]',
          ),
        ),
        'page' => array(
          array(
            'GETvar' => 'tx_news_pi1[@widget_0][currentPage]',
          ),
        ),
      ),
    ),
  ),
);
```