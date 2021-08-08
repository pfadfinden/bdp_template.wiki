### Hat diese Extension Einfluss auf alle Seiten meiner TYPO3 Installation?

Nein, diese Extension wirkt sich nur auf Seiten aus, die das statische Template BdP Template einschließen.

### Tauscht diese Extension Informationen mit anderen Systemen aus?

Nein, die Extension tauscht keinerlei Informationen aus.

### Kann ich in der selben TYPO3 Installation auch Webseiten komplett selbst gestalten?

Ja, dies ist möglich und z.B. bei Microsites zu Veranstaltungen oder Lagern sinnvoll. Nur Seiten die das statische Template BdP Template einschließen, werden angepasst.

### Wo kann ich individuelle Änderungen am Template vornehmen?

Alle Konfigurationen des Templates können ergänzt oder überschrieben werden. Diese Änderungen solltest du in dem root-Template Datensatz deines TYPO3 Systems vornehmen. Bitte beachte: Es ist keine gute Idee, Änderungen direkt im Extensionverzeichnis typo3conf/ext/bdp_template vorzunehmen. Änderungen in diesem Verzeichnis werden bei Updates der Erweiterung automatisch gelöscht. Empfehlenswert ist es ein eigenes Sitepackage zu erstellen, das das bdp_template als Basis benutzt.