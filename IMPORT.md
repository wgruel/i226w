# Import und Aktualisierung (v10)

Voraussetzungen: Python 3, GitHub CLI (`gh auth login`, bei Bedarf `gh auth refresh -s project`), Repository mit Issues und beschreibbarem Standardbranch, eigenes IT2-Project.

Vorschau (offline): `python3 import_github.py OWNER/REPO --project 1 --course-status`

Kursprojekt aktualisieren: `python3 import_github.py OWNER/REPO --project 1 --course-status --apply`

Persönliches Projekt: `python3 import_github.py OWNER/REPO --project 1 --apply`

OWNER/REPO und Projektnummer ersetzen; bei anderem Project-Owner `--owner PROJECT_OWNER` ergänzen.

Das Skript schreibt README.md und LERNZIELE.md in den Standardbranch (bestehende Dateien werden nach lokalem Backup ersetzt), aktualisiert die Stories anhand stabiler Import-IDs und übernimmt die Meilensteine und Datumsfelder. Es konfiguriert Status in der Reihenfolge Backlog, Next up, In Progress, Covered, Maybe later und entfernt das überflüssige Project-Feld Sprint. Dabei gehen dessen Werte verloren; sie sind im lokalen Backup der Project-Items enthalten, soweit die CLI sie ausgibt. Bestehende Statusoptionen werden nach Möglichkeit per ID wiederverwendet. Bei fremden Project-Items stoppt die Feldmigration. Persönliche bekannte Statuswerte werden übertragen; Kursstatus wird nur mit --course-status gesetzt. Keine Issues werden gelöscht oder geschlossen. Alte Struktur-Issues bleiben unverändert. Ansichtsfilter und Workflows werden nicht automatisch angepasst; die Board-Ansicht muss nach Status gruppiert sein.

In der JSON-Datei bleibt der ursprüngliche v10-Lehrstand unverändert. Später wird zu Backlog (auch bei verbindlichem Selbstlernen), Wird wiederholt zu In Progress, Als Nächstes zu Next up, Behandelt zu Covered. Maybe later startet leer. Die Vorschau der Inhalte enthält weiterhin die originalen v10-Bezeichnungen.

Lokale Sicherung vor Änderungen; kein Live-Test gegen GitHub. Bei einem Fehler kann der Import erneut gestartet werden. Ein Backup ist keine automatische Wiederherstellung.
