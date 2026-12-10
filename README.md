# ebd-sitemap-archive

Snapshots der News-Sitemap von einfachbacken.de
(`https://www.einfachbacken.de/article-news-sitemap.xml`), zweimal täglich
automatisch via GitHub Actions (`.github/workflows/fetch.yml`, 5:30 und 15:30 UTC).
Läuft in der Cloud, unabhängig davon, ob ein Rechner an ist. Lokal läuft nichts.

- `snapshots/`: die rohen XML-Dateien, Dateiname `article-news-sitemap-JJJJ-MM-TT-HHMM.xml`
  (Zeitstempel in Europe/Berlin).
- `events.csv`: wird nach jedem Fetch aus **allen** Snapshots neu gebaut (`build_events.py`).

Gleicher Aufbau wie `lek-sitemap-archive`; Schwester-Repos: `msg-sitemap-archive`.

## events.csv

Eine Zeile ist ein Publikations-Event, nicht eine URL.

| Spalte | Bedeutung |
|---|---|
| `node_id` | Artikel-Identität, Zahl am Slug-Ende (`…-di-13345` → `13345`). **Bei Rezepten leer**, siehe unten |
| `section` | erstes Pfadsegment: `rezepte`, `magazin`, … |
| `publication_date` | `news:publication_date` aus der Sitemap |
| `url` | zuletzt beobachtete URL-Variante |
| `title` | zuletzt beobachteter `news:title` (Discover-Card-Titel) |
| `first_seen` / `last_seen` | erster/letzter Snapshot-Tag mit diesem Event |
| `seen_days` | an wie vielen Tagen das Event in der Sitemap stand |
| `repub_no` | 1 = erste beobachtete Veröffentlichung, 2+ = Republishing |

Ändert sich das `publication_date` eines Artikels, entsteht eine neue Zeile mit
höherem `repub_no`. So wird Republishing sichtbar, statt in URL-Varianten
unterzugehen.

### Rezepte haben keine Node-ID in der URL

Stand 2026-12-10: Magazin-URLs tragen die Node-ID am Ende
(`/magazin/…-harry-potter-rezepte-di-13345`), Rezept-URLs nicht
(`/rezepte/orangenzungen`). Auch im eingebetteten Seiten-JSON der Rezeptseite
war keine eigene ID zu finden. Rezepte werden deshalb **über ihre URL**
identifiziert. Das geht gut, solange ein Rezept beim Republishing seine URL
behält. Ob das immer so ist, ist **nicht geprüft**. Ändert sich die URL eines
Rezepts, erscheint es hier als neuer Artikel.

**Wichtig zur Interpretation:** `repub_no = 1` heißt „erstes Publikationsdatum,
das dieses Archiv gesehen hat“, nicht zwingend die echte Erstveröffentlichung.
Artikel, die vor dem ersten Snapshot (2026-12-10) erschienen sind, können älter sein.

## Manuell auslösen

Actions-Tab → „Sitemap-Snapshot holen“ → „Run workflow“.

Hinweis: GitHub deaktiviert geplante Workflows in Repos ohne Commit-Aktivität
nach 60 Tagen. Da jeder Lauf eine neue Snapshot-Datei committet, bleibt er aktiv.
