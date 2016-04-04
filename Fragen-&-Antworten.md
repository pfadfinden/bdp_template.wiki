### Hat diese Extension Einfluss auf alle Seiten meiner TYPO3 Installation?

Nein, diese Extension wirkt sich nur auf Seiten aus, die das statische Template BdP Template einschließen.

### Tauscht diese Extension Informationen mit anderen Systemen aus?

Nein, die Extension tauscht keinerlei Informationen aus. Durch Einsatz von CDN-Links werden möglicherweise jedoch statische Dateien von einem externen Webserver nachgeladen.

### Kann ich in der selben TYPO3 Installation auch Webseiten komplett selbst gestalten?

Ja, dies ist möglich und z.B. bei Microsites zu Veranstaltungen oder Lagern sinnvoll. Nur Seiten die das statische Template BdP Template einschließen, werden angepasst.

### Warum werden einige Dateien über CDN Links geladen?

CDN steht für Content Delivery Network. Es handelt sich hierbei um einen Verbund von Servern, die speziell für die Auslieferung von statischen Dateien optimiert sind. Durch Einsatz des CDN und die Wiederverwendung der selben Resourcen durch Bund und Länder wird die Darstellung der Webseite beschleunigt. Als Standard CDN wird cdn.pfadfinden.de verwendet.

### Wo kann ich individuelle Änderungen am Template vornehmen?

Alle Konfigurationen des Templates können ergänzt oder überschrieben werden. Diese Änderungen solltest du in dem root-Template Datensatz deines TYPO3 Systems vornehmen. Bitte beachte: Es ist keine gute Idee, Änderungen direkt im Extensionverzeichnis typo3conf/ext/bdp_template vorzunehmen. Änderungen in diesem Verzeichnis werden bei Updates der Erweiterung automatisch gelöscht.