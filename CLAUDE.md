# dia-bremen.de (Hugo)

Zu Beginn jeder Sitzung zuerst `git pull` ausführen, da Teammitglieder über das CMS direkt auf `main` committen.

## Inhalte, die im CMS gepflegt werden (Sveltia CMS, `static/admin/`)

- Termine: eine Datei pro Termin in `content/termine/`. Karten erscheinen über die Shortcodes
  `{{< termine bereich="1|2|3" >}}` (Angebote) und `{{< termine standort="lesum" >}}` (Standortseiten).
  Adressdaten für die automatischen Veranstaltungs-Daten (JSON-LD): `data/standorte.yaml`.
- Digitale Impulse: `content/impulse/*.md`. Neue optionale Felder: `autor`, `schlagwoerter`, `bildquelle`, `startseite`.

Nicht im CMS: Impressum, Datenschutz, Barrierefreiheit, die Serie „Speicher voll?“.
