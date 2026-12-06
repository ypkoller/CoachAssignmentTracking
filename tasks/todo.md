# Erste Version (v0.1) – lauffähig im lokalen Docker-Container

## Plan

- [x] Projektgerüst: `pyproject.toml` (Poetry, package-mode = false), `poetry.lock` im Container erzeugt
- [x] Django-Projekt `config` (Settings via Umgebungsvariablen, Europe/Zurich, de-ch, Argon2, Sessions 1 Jahr, WhiteNoise, axes)
- [x] App `accounts`: Custom `User` (E-Mail als Login, case-insensitive eindeutig), `Einladung` (Token gehasht), Login/Logout, Passwort vergessen (rate-limited), Passwort ändern, Registrierung per Einladungslink
- [x] App `einsaetze`: Modelle Verein, Riege, Person, Riegenleitung, Riegenzuteilung, Einsatz
  - [x] Constraints R1–R11 (inkl. `btree_gist`, Exclusion Constraints, Partial Unique Index)
  - [x] DB-Trigger für R8/R9 (Funktion wird aus Zuteilung übernommen)
  - [x] `clean()`-Validierung R8, R9, R13
- [x] Berechtigungen objektbezogen (`permissions.py`), R12 (30 Tage) in den Views
- [x] Views (HTMX + Tailwind, mobile-first, Farben von svfislisbach.ch):
  - [x] Erfassen: Datum wählen → eigene Riegen am Datum, Einsatz per Tipp an/aus
  - [x] Riege (Riegenleiter): alle zugeteilten Leiter am Datum an/aus, Zuteilungen verwalten (hinzufügen / beenden)
  - [x] Auswertung mit Zeitraumfilter
  - [x] Export (CSV / Excel): Anzahl Einsätze pro Person, Riege, Funktion
- [x] Django-Admin für alle Modelle, Einladungslink erstellen
- [x] PWA: Manifest, Service Worker, Icons (SVG + PNG 192/512)
- [x] Docker: Multi-Stage-`Dockerfile`, `docker-compose.yml` (app + postgres:17-alpine), Entrypoint (migrate, Cache-Tabelle, gunicorn)
- [x] Demo-Daten: `manage.py seed_demo`
- [x] Tests (Constraints, Trigger, Berechtigungen, Views): 32 Tests grün
- [x] Verifikation: `docker compose up`, Login, Erfassen, Riegenansicht, Export, PWA-Endpunkte per HTTP geprüft

## Review

- Farbschema aus dem CSS von svfislisbach.ch: `#33708C` (Hauptfarbe), `#125B76` (Header), `#1F9AC6` (Akzent),
  `#B4E3F3` / `#E7F5FA` (hell), Text `#333333`, Schrift Roboto.
- Zusatzregel: Eine Zuteilung kann nicht so verkürzt werden, dass erfasste Einsätze ausserhalb liegen
  (sonst wäre R9 nachträglich verletzt).

## Offen / nächste Schritte

- ~~Tailwind und HTMX kommen noch per CDN~~ → erledigt im Branch `coolify-deployment`
- Funktionswechsel einer Zuteilung ändert bereits erfasste Einsätze nicht (Funktion zum Erfassungszeitpunkt bleibt)
- Ansicht im Browser auf dem Handy prüfen (bisher nur per HTTP getestet)
- Coolify-Deployment (HTTPS, `DJANGO_SECURE_COOKIES` weglassen → Secure-Cookies aktiv)

# mypy als Prüfwerkzeug

- [x] `mypy` + `django-stubs[compatible-mypy]` als Dev-Abhängigkeit, Konfiguration in `pyproject.toml`
  (`check_untyped_defs`, Django-Plugin, Migrationen ausgenommen)
- [x] Gefundene Typfehler behoben: `UserManager` generisch, `GleicherVereinMixin` typisiert,
  `ZuteilungForm` (ModelChoiceField), `RegistrierungForm.clean`, `parse_datum` (Default `None`), Test-Attribute
- [x] `mypy .` → keine Fehler, `manage.py check` → keine Fehler
- [x] Testsuite in Docker: 32 Tests grün
- [ ] Optional: schrittweise auf `strict = true` umstellen (aktuell 274 Meldungen, v. a. fehlende Annotationen)

# Aufräumarbeiten: Englisch + Audit-Felder

Entscheide: alles inkl. Datenmodell übersetzen · Audit-FK auf `accounts.User` · Entwickler-Details aus README nach CLAUDE.md verschieben.
**UI-Texte (Labels, Meldungen, Templates-Text) bleiben deutsch**, nur Code, Bezeichner, Kommentare und DB-Schema werden englisch.

## Glossar (bitte prüfen)

| Deutsch | Englisch |
|---|---|
| App `einsaetze` | App `training` (Tabellen `training_*`) |
| Verein | `Club` |
| Riege | `Squad` |
| Person (name, vorname, jahrgang, aktiv, verein) | `Person` (`last_name`, `first_name`, `birth_year`, `is_active`, `club`) |
| Riegenleitung / Riegenleiter | `SquadLeadership` / squad leader |
| Riegenzuteilung | `SquadAssignment` |
| Funktion (HAUPTLEITER / HILFSLEITER) | `Role` (`HEAD_LEADER` / `ASSISTANT_LEADER`), Anzeige bleibt «Hauptleiter»/«Hilfsleiter» |
| Einsatz (datum, funktion) | `Attendance` (`date`, `role`) |
| gueltig_ab / gueltig_bis | `valid_from` / `valid_until` |
| Einladung (gueltig_bis, benutzt_am) | `Invitation` (`expires_at`, `used_at`) |
| heute(), fruehestes_datum(), gueltig_am() | `today()`, `earliest_date()`, `valid_on()` |
| darf_einsatz_bearbeiten, darf_riege_leiten, geleitete_riegen, sichtbare_einsaetze, datum_erlaubt, person_von | `can_edit_attendance`, `can_lead_squad`, `led_squads`, `visible_attendances`, `date_allowed`, `person_of` |
| Views erfassen, riege_tag, einsatz_umschalten, zuteilungen, einsaetze_liste, registrieren | `record`, `squad_day`, `toggle_attendance`, `assignments`, `attendance_list`, `register` |
| URL-Pfade `/erfassen/`, `/riege/…`, `/passwort-vergessen/` … | `/record/`, `/squad/…`, `/password-reset/` … (URL-Namen ebenso) |

## Schritte

- [x] 1. Umbenennen: App, Modelle, Felder, Funktionen/Methoden, Klassen, Variablen, Konstanten, Kommentare/Docstrings,
      Tests, Admin, Forms, Management-Command, URL-Namen/-Pfade, Template-Dateinamen und Template-Variablen
- [x] 2. DB-Trigger (R8/R9) mit englischen Tabellen-, Spalten- und Funktionsnamen neu schreiben
- [x] 3. Audit-Felder auf **allen eigenen Tabellen** (Club, Squad, Person, SquadLeadership, SquadAssignment, Attendance, User, Invitation):
      `created_at`, `created_by`, `updated_at`, `updated_by` (FK → User, `SET_NULL`, nicht editierbar)
  - abstrakte Basisklasse `AuditedModel` mit `save()`: beim Erzeugen **ein** Zeitstempel für `created_at` = `updated_at`
    und `created_by` = `updated_by`; beim Ändern nur `updated_*` (auch bei `save(update_fields=…)`)
  - aktueller User per Middleware in einer `contextvar` → gilt automatisch für Views, Admin und Formulare;
    ohne Request (seed_demo, Shell) bleibt der User leer
  - ersetzt die bisherigen Felder `Einsatz.erfasst_von/erfasst_am`, `Einladung.erstellt_am`, `User.date_joined`
  - reines Login (`last_login`) zählt nicht als Änderung
  - Admin: Audit-Felder schreibgeschützt anzeigen
- [x] 4. Migrationen neu erzeugen (statt Rename-Migrationen; die App ist noch nicht deployed).
      **Lokale DB wird dabei zurückgesetzt** (`docker compose down -v`, danach `seed_demo`)
- [x] 5. Tests übersetzen + neue Tests für die Audit-Felder (Erzeugen, Ändern, ohne Request)
- [x] 6. README auf Englisch; Entwickler-Details (Umsetzung R1–R13, Trigger, mypy, Konventionen, Befehle) nach CLAUDE.md
- [x] 7. Verifikation: mypy, ruff (nur neue Befunde), Tests in Docker, App starten und Login/Erfassen/Export per HTTP prüfen

## Review

- 38 Tests grün (32 übersetzt + 6 neue Audit-Tests), mypy ohne Befunde, `makemigrations --check` ohne Änderungen
- HTTP geprüft: Login, Erfassen, Riegenansicht, Zuteilungen, Auswertung, CSV-Export, Admin (Audit-Felder sichtbar)
- Alte Migrationen gelöscht und neu erzeugt, lokale DB zurückgesetzt und neu befüllt (`seed_demo`)
- Beim Erzeugen ist `updated_at == created_at` (ein Zeitstempel) und `updated_by == created_by`
- Ohne Request (seed_demo, Shell) bleiben `created_by`/`updated_by` leer; die Selbstregistrierung ebenso
- Ruff: nur die bekannten RUF012-Hinweise (Django-Meta/Admin-Listen)

# Coolify-Deployment – Branch `coolify-deployment`

Entscheide: App per **Dockerfile-Build-Pack**, Postgres als **eigene Coolify-Ressource** (mit Backups),
`docker-compose.yml` bleibt nur für lokal · Tailwind/HTMX werden **lokal ausgeliefert**.

## Gefundene Probleme für den Betrieb hinter dem Proxy

- **Login-Sperre trifft alle:** axes und django-ratelimit sehen hinter Traefik nur die Proxy-IP.
  5 Fehlversuche irgendeiner Person sperren alle für 1 h, das Passwort-Reset-Limit gilt global.
- `check --deploy`: HSTS nicht gesetzt (W004), kein SSL-Redirect in Django (W008, macht Traefik).
- Kein Healthcheck: Coolify kann nicht erkennen, ob ein neues Deployment bereit ist (Zero-Downtime).
- Tailwind-CDN ist laut Tailwind nicht für Produktion gedacht; Google Fonts lädt von Google (Datenschutz).

## Schritte

- [x] 1. Client-IP hinter dem Proxy: axes (`AXES_IPWARE_*`) und ratelimit (`RATELIMIT_IP_META_KEY`) auf
      `X-Forwarded-For` mit Proxy-Anzahl aus Env (`DJANGO_PROXY_COUNT`, Default 1); Tests dazu
- [x] 2. Security-Settings per Env: `DJANGO_HSTS_SECONDS` (Default 0, in Produktion z.B. 31536000);
      SSL-Redirect bleibt bei Traefik (W008 mit Begründung stummschalten)
- [x] 3. Healthcheck `/health/` (prüft DB-Verbindung) als Middleware vor dem Host-Check, damit er auch
      mit `Host: localhost` funktioniert; `curl` ins Image, `HEALTHCHECK` im Dockerfile; Test dazu
- [x] 4. Gunicorn: Worker-Anzahl über `WEB_CONCURRENCY` (Default 3), Timeout, Logs auf stdout
- [x] 5. Frontend lokal: Tailwind-Standalone-CLI im Docker-Build (gleiche Version 3.4.x, Konfiguration mit
      SVF-Farben aus `base.html`), HTMX 2.0.4 und Roboto-Schrift unter `static/`; CDN-Links entfernen
- [x] 6. Lokales Compose an das neue Image anpassen (weiterhin `docker compose up` für Entwicklung)
- [x] 7. Doku: README-Abschnitt «Deployment (Coolify)» mit Schritt-für-Schritt-Anleitung und Env-Tabelle,
      CLAUDE.md ergänzen
- [x] 8. Verifikation: Tests, mypy, `check --deploy` ohne Warnungen, Image mit Produktions-Env lokal starten,
      Healthcheck, UI ohne CDN im Browser/HTTP prüfen
- [x] 9. Nach Freigabe: in Coolify einrichten (durch dich, mit Anleitung) → erstes Deployment →
      `createsuperuser` im Coolify-Terminal → Login und Erfassen auf der echten Domain testen

## Benötigte Angaben

1. Domain (z.B. `training.svfislisbach.ch`) – zeigt der DNS-Eintrag schon auf den Coolify-Server?
2. Coolify: Version (v4?), ist Server/Projekt eingerichtet? Ist das GitHub-Repo privat (dann GitHub App oder Deploy Key)?
3. Welcher Branch wird deployed (Empfehlung: `master` nach Merge) und Auto-Deploy bei Push ja/nein?
4. SMTP für den Passwort-Reset: Host, Port, TLS/SSL, Benutzer, Absenderadresse
   (Passwort **nicht** mir schicken, sondern direkt in Coolify eintragen)
5. Backups der DB: nur lokal auf dem Server oder auf S3? Gewünschter Rhythmus (Empfehlung: täglich)?
6. E-Mail für den ersten Administrator
7. Läuft vor Coolify noch ein weiterer Proxy (z.B. Cloudflare)? Wichtig für die Client-IP
8. Startdaten: werden Verein, Riegen und Personen von Hand im Admin erfasst, oder gibt es eine Liste zum Import?

### Antworten (2026-10-18)

Domain `training-svfislisbach.duckdns.org` (Server/Coolify v4 noch in Einrichtung) · Repo privat (GitHub App) ·
Auto-Deploy nur `master` · SMTP folgt später · Backups täglich nur auf dem Server · erster Admin per
`createsuperuser` (E-Mail nicht im Repo) · kein weiterer Proxy vor Coolify (Proxy-Anzahl 1) · Startdaten von Hand

## Review

- Client-IP über `config.client_ip` (rechter Eintrag von `X-Forwarded-For`, Proxy-Anzahl aus Env, Default 0);
  axes und ratelimit nutzen beide diese Funktion. Test: Sperre gilt nur noch für den betroffenen Client.
- `/health/` per Middleware (vor dem Host-Check), prüft die DB; Docker-`HEALTHCHECK` mit `curl`
- HSTS per `DJANGO_HSTS_SECONDS`, `includeSubDomains`; W008 (Redirect macht Traefik) und W021 (kein Preload) begründet stummgeschaltet
  → `check --deploy` mit Produktions-Env: keine Befunde
- Tailwind 3.4.16 Standalone-CLI im Docker-Build (Version + sha256 gepinnt, amd64/arm64), HTMX 2.0.4 (gleicher
  Hash wie vorher) und Roboto lokal → keine externen Quellen mehr
- Zusätzlich: `EMAIL_USE_SSL` für SMTP über Port 465 (z.B. Bluewin)
- 44 Tests grün, mypy ohne Befunde, Healthcheck «healthy», Seiten nach Login per HTTP geprüft
- Schritt 9 erledigt (2026-10-18): live auf https://training-svfislisbach.duckdns.org, Zertifikat gültig,
  HTTP→HTTPS, `/health` 200, Admin angelegt, Login funktioniert. Stolpersteine:
  - Build Pack stand auf Nixpacks (Python 3.13) → auf Dockerfile umgestellt
  - Coolify fragt `/health` ohne Slash ab → Middleware akzeptiert beide (Test ergänzt, 45 Tests)
  - Coolify-Terminal braucht Ports 6001/6002 → Admin per SSH + `docker exec` angelegt
- Offen: SMTP-Zugang; HSTS einschalten, wenn HTTPS einige Tage stabil läuft

---

# Benutzer beim Erfassen einer Person anlegen (Branch `person-user-account`)

Antworten (2026-10-18): Einladungslink **und** optionales Startpasswort · zusätzlich Mehrfach-Aktion in der
Personen-Liste · Link per E-Mail senden **und** im Admin anzeigen.

## Plan

- [x] 1. Service `accounts/invitations.py`: `invite(person, request, password=None) -> url`
      – Login holen oder anlegen (E-Mail = Person, ohne Passwort bzw. mit Startpasswort), Einladung erzeugen,
      Mail an die Person senden (Fehler beim Versand → Warnung, kein Abbruch), Link zurückgeben.
      Alles in einer Transaktion.
- [x] 2. Mail-Vorlagen `templates/accounts/email/invitation_subject.txt` / `invitation.txt` (deutsch,
      mit Link und Gültigkeit in Tagen).
- [x] 3. Personen-Formular im Admin: Abschnitt «Benutzer» mit Checkbox «Benutzer anlegen und einladen» und
      «Startpasswort (optional)» (Django-Passwortregeln). Nur sichtbar, solange die Person noch keinen
      Login hat; sonst ein Link auf den bestehenden Benutzer. Prüfung: E-Mail nicht schon von einem anderen
      Login belegt, Person aktiv. Nach dem Speichern: Meldung mit Link (nur jetzt sichtbar).
- [x] 4. Aktion in der Personen-Liste «Benutzer anlegen und einladen»: für alle markierten Personen;
      übersprungen werden inaktive Personen und solche, die schon ein Passwort haben (bereits registriert).
      Wer noch nicht registriert ist, erhält eine neue Einladung. Links gesammelt in einer Meldung.
- [x] 5. `InvitationAdmin` nutzt denselben Service (dann wird auch dort gemailt).
- [x] 6. Tests: Formular mit/ohne Passwort, E-Mail-Konflikt, Aktion (neu / bereits registriert / inaktiv),
      Mail im `mail.outbox`, Registrierung über den erzeugten Link.
- [x] 7. Verifikation: Tests, mypy, ruff, im Admin lokal durchklicken; README/CLAUDE.md kurz ergänzen.

## Review

- `accounts/invitations.py`: `invite()` legt den Login an (ohne Passwort oder mit Startpasswort), erzeugt die
  Einladung und mailt sie; Versandfehler werden geloggt, der Link wird trotzdem angezeigt
- Personen-Admin: Abschnitt «Login» (Status mit Link auf den Benutzer, Checkbox, Startpasswort mit
  Passwortregeln), Spalte «registriert», Aktion für mehrere Personen; `InvitationAdmin` nutzt denselben Versand
- 52 Tests grün (7 neue), mypy ohne Befunde, ruff nur RUF012; Admin-Seiten lokal geprüft, Mail-Text gerendert

---

# Haupt-Admin und Vereins-Admin, Login mit Verein (Branch `club-admins`)

Antworten (2026-10-18): ein Login für mehrere Vereine · Vereins-Admin im Django-Admin (gefiltert) ·
Haupt- und Vereins-Admins ernennen Vereins-Admins · Vereins-Admin hat bei Einsätzen im Verein Admin-Rechte
(ohne 30-Tage-Grenze) · alte Daten dürfen verloren gehen.

## Plan

- [x] 1. Datenmodell
      - `Person.user` (FK → User, `related_name="persons"`) statt `User.person`; höchstens eine Person je
        Login und Verein. `Person.email` eindeutig **je Verein** statt global (R3)
      - `Person.is_club_admin` («Vereins-Admin»); Haupt-Admin = `User.is_superuser` (unverändert)
      - `User.is_staff` als Feld entfernen, wird Eigenschaft: Haupt-Admin oder Vereins-Admin im gewählten Verein
      - Migrationen als Folge-Migrationen (keine DB-Neuinstallation auf dem Server); bestehende Verknüpfungen
        werden übernommen
- [x] 2. Login und Sitzung
      - Login-Formular mit Feld «Verein» (optional); Pflicht nur, wenn der Login in mehreren Vereinen aktiv ist.
        Haupt-Admin ohne Person braucht keinen Verein
      - Gewählter Verein in der Sitzung; Middleware setzt `request.user.person` (Person im gewählten Verein).
        Wird die Person deaktiviert, endet die Sitzung sofort (wie heute)
      - Menü zeigt den Verein; bei mehreren Vereinen «Verein wechseln» ohne neues Login
      - `/admin/login/` leitet auf das normale Login um (sonst fehlt die Vereinswahl)
- [x] 3. Berechtigungen in der App (`training/permissions.py`): Vereins-Admin = Admin-Rechte im eigenen Verein
      (alle Riegen leiten, alle Einsätze sehen/ändern/exportieren, keine 30-Tage-Grenze)
- [x] 4. Django-Admin gefiltert (Mixin für alle Admin-Klassen)
      - Haupt-Admin: alles, inkl. Vereine und Benutzer (Logins)
      - Vereins-Admin: Riegen, Personen, Riegenleitungen, Riegenzuteilungen, Einsätze, Einladungen **nur im
        eigenen Verein**; Auswahllisten (Verein, Person, Riege) ebenfalls eingeschränkt; kann Vereins-Admins ernennen
      - Benutzer (Logins) verwaltet der Vereins-Admin über die Person (Login anlegen, einladen, Person
        deaktivieren); die Benutzer-Verwaltung selbst bleibt dem Haupt-Admin, weil ein Login mehrere Vereine betrifft
- [x] 5. Einladung bei mehreren Vereinen: gibt es zur E-Mail schon einen Login, wird die Person damit verknüpft
      (keine zweite Registrierung). Startpasswort nur bei einem neu angelegten Login (sonst könnte ein Verein das
      Passwort eines fremden Logins setzen). E-Mail einer verknüpften Person ändert nur der Haupt-Admin am Login
      (wird dann auf alle Personen übertragen)
- [x] 6. Demo-Daten: zweiter Verein, Vereins-Admin, eine Person in beiden Vereinen
- [x] 7. Tests: Login mit/ohne Verein, Vereinswechsel, Filter im Admin (fremde Daten weder sichtbar noch per ID
      erreichbar), Berechtigungen Vereins-Admin, Einladung mit bestehendem Login, Deaktivierung
- [x] 8. Doku (README Rollen/Datenmodell/R3, CLAUDE.md), Verifikation (Tests, mypy, ruff, lokal durchklicken)

## Review

- Datenmodell: `Person.user` (FK) + `is_club_admin`, E-Mail eindeutig je Verein, `User.is_staff` ist eine
  Eigenschaft; Migrationen `0003_persons_per_club` (Verknüpfungen werden per SQL übernommen)
- Login mit optionalem Verein (`EmailLoginForm`), `ClubMiddleware`, Vereinswechsel im Menü, `/admin/login/`
  leitet auf das normale Login um (eingeloggt ohne Rechte: 403 statt Umleitungsschleife)
- `ClubScopedAdmin`/`ClubScopedInline`: Querysets, Auswahllisten und Filter auf den Verein beschränkt;
  Benutzer und Vereine nur für den Haupt-Admin
- Einladung verknüpft bestehende Logins; Startpasswort nur für neue Logins; E-Mail-Änderung am Login wird auf
  alle Personen übertragen
- 69 Tests grün (17 neue), mypy ohne Befunde, ruff nur RUF012, `makemigrations --check` ohne Änderungen,
  Migration auf bestehender DB getestet; Demo-Logins per HTTP durchgespielt

# Automatisierte Sicherheitsprüfung

- [x] ruff `S` (flake8-bandit) aktiviert; 3 bewusste Ausnahmen mit Begründung (`noqa`), Tests ausgenommen
- [x] Semgrep (`p/django`, `p/python`, `p/secrets`, `p/dockerfile`): CSV-/Formel-Injection im Export gefunden
  → `spreadsheet_safe()` für CSV und Excel, Regressionstest
- [x] pip-audit (Poetry-Export): keine bekannten Schwachstellen
- [x] Trivy: `poetry.lock` und Dockerfile sauber; Image hatte 5 HIGH/CRITICAL in pip-internen Bibliotheken
  → pip aus dem Laufzeit-Image entfernt → 0
- [x] `manage.py check --deploy --fail-level WARNING` mit Produktionseinstellungen: keine Meldungen
- [x] `.github/workflows/security.yml` (Push, PR, wöchentlich) und `.github/dependabot.yml`
- [x] Verifikation: alle CI-Schritte lokal nachgestellt, 71 Tests grün, mypy sauber, `/health/` ok
- [ ] Auf GitHub einschalten: CodeQL (Default setup), Dependabot alerts, Secret scanning + Push protection

---

# Änderungsprotokoll (Branch `feature/audit-log`)

Antworten (2026-11-01): sehen dürfen **nur Admins** (Haupt-Admin alles, Vereins-Admin sein Verein) ·
**eigene Seite** in der App · Export **Excel + CSV** · protokolliert werden Benutzer, Personen, Einsätze,
Riegenleitung, Riegenzuteilung **und Riegen**.

## Design

- Neue App `auditlog`, Modell `AuditEntry` («Änderung»), erbt `AuditedModel`:
  `created_at` = wann, `created_by` = wer (aus `CurrentUserMiddleware`, ohne Request leer = «System»).
  Zusätzlich:
  - `actor_name`: Name bzw. E-Mail des Handelnden zum Zeitpunkt der Änderung, damit es auch nach dem Löschen eines Logins lesbar bleibt
  - `action`: Erstellt / Geändert / Gelöscht
  - `content_type` (Bereich), `object_id`, `object_repr`
  - `changes` (JSON: `{feld: [alt, neu]}`, als lesbarer Text zum Zeitpunkt der Änderung)
  - `club` und `squad` (FK, `SET_NULL`) für die Filter; Indizes auf Zeitpunkt, Verein, Riege, Handelnden
- Erfassung per Django-Signale für die registrierten Modelle (keine Änderung an den bestehenden Modellen):
  - `pre_save`: alten Stand aus der DB lesen
  - `post_save`: Unterschied speichern. Hat sich kein protokolliertes Feld geändert (z.B. nur `last_login`), entsteht kein Eintrag
  - `post_delete`: alter Stand. Gilt auch für Löschen im Admin (Mehrfachauswahl) und kaskadierte Löschungen, z.B. Person → Zuteilungen
- Werte als Anzeige-Text: Fremdschlüssel → Name, Auswahl → «Hauptleiter», Ja/Nein, Datum `TT.MM.JJJJ`.
  Nicht protokolliert: Audit-Felder, `last_login`. **Passwort**: nur «geändert», nie der Hash.
- Verein/Riege je Eintrag: Riege → Verein + Riege; Person → Verein; Riegenleitung/Zuteilung/Einsatz → Riege
  + deren Verein; Benutzer (Login) → kein Verein, nur für den Haupt-Admin sichtbar
- Einträge sind schreibgeschützt: keine Bearbeitung/Löschung über die Oberfläche
- Berechtigung in `training/permissions.py`: `can_view_audit(user)`, `visible_audit_entries(user)`

## Plan

- [x] 1. App `auditlog`: Modell, Migration, Registry + Signale, Wert-Formatierung
- [x] 2. Berechtigungen (Haupt-Admin alles, Vereins-Admin nur Einträge seines Vereins)
- [x] 3. Seite «Änderungen» (`/changes/`) im Stil der Auswertung:
      - Filter: Von/Bis, Verein (nur Haupt-Admin), Riege, geändert von, Bereich
      - Tabelle: Zeitpunkt, geändert von, Bereich, Aktion, Objekt, «Feld: alt → neu», seitenweise je 100 Einträge
      - Menüpunkt «Änderungen» nur für Admins
- [x] 4. Export Excel/CSV (`/changes/export/`) mit denselben Filtern, eine Zeile je geändertem Feld,
      `spreadsheet_safe`
- [x] 5. Tests:
      - Erstellen/Ändern/Löschen je Modell, Handelnder aus dem Request
      - Passwort ohne Hash; Login (`last_login`) ohne Eintrag
      - kaskadiertes Löschen und Mehrfach-Löschen im Admin
      - Erfassen/Löschen über `toggle_attendance`
      - Sichtbarkeit Haupt-/Vereins-Admin/Leiter (403), alle Filter, Export inklusive Formel-Schutz
- [x] 6. Doku: README (Änderungsprotokoll), CLAUDE.md (Glossar, Konvention: neue Modelle in der Registry eintragen)
- [x] 7. Verifikation: Tests, mypy, ruff, `makemigrations --check`; lokal mit `docker compose up` + `seed_demo`
      als Haupt-Admin und Vereins-Admin durchspielen. Lokal testen kannst du danach selbst, siehe unten

## Lokal testen (für dich)

```bash
docker compose up -d --build
docker compose exec web python manage.py seed_demo   # Passwort demo1234!
```
Als Admin bzw. Vereins-Admin einloggen, Einsätze erfassen, im Admin Personen/Zuteilungen ändern →
Menü «Änderungen» → Filter ausprobieren, Excel/CSV herunterladen.

## Offen / Hinweise

- Änderungen von vor der Einführung sind nicht im Protokoll (die bestehenden Felder «erstellt/geändert von» bleiben)
- Keine automatische Löschung alter Einträge; bei Bedarf später eine Aufbewahrungsfrist festlegen

## Review

- App `auditlog`: `AuditEntry` + Signale (`tracking.py`, Registry `TRACKED`), Migration `0001_initial`
- Einträge entstehen auch bei Mehrfach-Löschen im Admin und kaskadiertem Löschen; Verweise auf
  Verein/Riege/Handelnden ohne DB-Constraint, damit Einträge gelöschte Objekte überdauern
  (sonst würde das Löschen einer Riege samt Zuteilungen scheitern)
- Seite `/changes/` (Menü ☰ → «Änderungsprotokoll»), Filter Von/Bis, Verein, Riege, geändert von, Bereich;
  100 pro Seite; Export Excel/CSV. Gemeinsame Hilfsfunktion `spreadsheet_response` für beide Exporte
- 87 Tests grün (15 neue), mypy und ruff sauber, `makemigrations --check` ohne Änderungen
- Lokal per HTTP geprüft: Einsatz erfassen/löschen als Vereins-Admin und Haupt-Admin, Person im Admin
  ändern → Einträge mit richtigem Handelnden, alt → neu, Verein/Riege; Vereins-Admin sieht keine Logins
  und hat keinen Vereinsfilter; Filter und CSV/Excel-Download funktionieren

# Abhängigkeiten aktualisieren (2026-12-06)

- [x] `poetry update --lock`: alle Pakete auf den neuesten Stand (u. a. Django 6.1.4, django-axes 9.1.0, gunicorn 27.0.1)
- [x] Changelogs der Major-Updates geprüft (axes 9, gunicorn 27): keine Auswirkung auf unsere Einstellungen
- [x] Trivy fand behebbare HIGH-CVEs in Debian-Paketen des Basis-Images (OpenSSL, zstd) → `apt-get upgrade` in der Runtime-Stage
- [x] Verifikation: ruff, mypy, 87 Tests, `makemigrations --check`, pip-audit, Trivy (Image + Dockerfile) sauber

## Review

- Die Schwachstellen lagen im Basis-Image, nicht in den Python-Paketen (pip-audit war schon vorher sauber).
  `apt-get upgrade` holt Debian-Sicherheitsupdates bei jedem Build, ohne auf ein neues `python:3.14-slim` zu warten.
