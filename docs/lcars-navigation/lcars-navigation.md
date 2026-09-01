# LCARS-Navigation · Vier Ebenen

RolandOS — LCARS-Neuaufbau (`index-neu.html`). Stand 2026-09-01.

Textfassung der Artifact-Zeichnungen. Die interaktiven SVG-Diagramme (anklickbare Kästen, Sprung zur Beschreibung) stehen in `lcars-navigation.html` im selben Ordner.

## 1 · Der Bildschirm

Reale Maße aus `index-neu.html` (Flexbox-Breiten).

```
+---------------------------------------------+
|  Kopfzeile (oben)                            |
|----------+----------------------+-----------|
| Kaskade  |  Mitte (Inhalt)        | Spine     |
| 112px    |  380px                 | 166px     |
|----------+----------------------+-----------|
|  Pad-Leiste (unten, 11 Kacheln)              |
+---------------------------------------------+
```

| Bereich | ID | Inhalt |
|---|---|---|
| ROLANDOS-Block | `#kopf-elbow` | `#kopf-elbow-titel` („ROLANDOS"), `#kopf-elbow-sub` („47·0·5 · LCARS V5") |
| Statuszeile | — | `#stardate`, `#clock`, `#context-ampel`, `#linkbar`, `#section-title`, `#link-state`, `#section-sub` |
| Kaskade | `#kaskade` | Laufende Zahlenreihen (optisch) |
| Mitte | `#animation`, `#fenster-schritt`, `#readouts` | Kreisgrafik, nächster Schritt, vier Messkarten |
| Dienste-Fenster | `#fenster-dienste` | „DIENSTE AM KNOTEN" |
| Meldungen-Fenster | `#fenster-meldungen` | „MELDUNGEN & FRISTEN" |
| Pad-Leiste | `#pads` | 11 Kacheln 47·01–47·11 |
| Spine | `#spine` | `#nav`, `#toggle-sound`, `#toggle-voice`, `#spine-dienste`, `#mil`/`#session`/`#uptime`/`#knoten` |

## 2 · Navigation, Teil 1 — Ebene 0 → Ebene 1

Vier Hauptpunkte, elf Menüpunkte. Aus dem `GROUPS`/`NAV`-Datensatz in `index-neu.html`.

- **DASHBOARD** `47·00`
  - ÜBERSICHT — `over · 47·01`
  - SYSTEM — `system · 47·07`
  - UMGEBUNG — `env · 47·05`
  - LOGBUCH — `log · 47·04`
- **MILESTONES** `47·20`
  - MISSIONEN — `missions · 47·02`
  - REGELN — `regel · 47·09`
- **INDEX** `47·40`
  - DOKUMENTE — `docs · 47·03`
  - KONSTRUKTION — `bau · 47·08`
  - VAULT — `vault · 47·10`
- **ADMIN** `47·60`
  - BEFEHLE — `cmd · 47·06`
  - ADMIN — `admin · 47·11`

## 3 · Navigation, Teil 2 — Ebene 1 → Ebene 2 → Ebene 3 → Ebene 4

Die Hauptpunkte (Ebene 0) stehen schon in Teil 1. Ab hier: je Menüpunkt seine Datenquelle(n) (Ebene 2) und die einzelnen Endpunkte darin (Ebene 3), aus `UI-ZUORDNUNG.md` (alt → neu). Hat ein Endpunkt selbst benannte Unterpunkte, stehen die als Ebene 4 (Optionen) darunter — sonst endet der Zweig bei Ebene 3.

- **ÜBERSICHT** `over · 47·01`
  - Dashboard & Status
    - `tagesaufgabe`
    - `priority`
    - `next-task`
    - `active-mission`
    - `alerts`
    - `fristen`
    - `sysdash`
    - `dienste-status`
    - `system/status`
    - `ai-status`
- **SYSTEM** `system · 47·07`
  - CMS
    - `status`
    - `routing`
    - `budget`
    - `costs`
    - `models`
    - `model-states`
    - `providers`
  - Modell-Auswahl
    - `model-info`
    - `model-selection`
  - KI-Status
    - `ai-status`
- **UMGEBUNG** `env · 47·05`
  - Geräte
    - `devices (/api/devices)`
- **LOGBUCH** `log · 47·04`
  - Git
    - `log`
    - `status`
    - `branches`
    - `commit`
    - `push`
    - `merge`
  - CMS
    - `sessions`
    - `events`
- **MISSIONEN** `missions · 47·02`
  - Missionen & Aufgaben
    - `milestones`
    - `tasks/*`
      - `current`
      - `next`
      - `previous`
      - `queue`
      - `done`
      - `by-milestone`
      - `backlog`
    - `ea/*`
      - `status`
      - `next`
- **REGELN** `regel · 47·09`
  - Regelwerk
    - `/api/rules`
- **DOKUMENTE** `docs · 47·03`
  - Scans & Import
    - `scans`
    - `import`
    - `backup`
  - Dateien
    - `files`
      - `write`
    - `import/*`
      - `sources`
      - `stats`
      - `fristen`
- **KONSTRUKTION** `bau · 47·08`
  - Bauindex
    - `system/index`
    - `by-milestone`
    - `backlog`
      - `raw`
    - `vorgaben`
      - `raw`
- **VAULT** `vault · 47·10`
  - Vault
    - `/api/vault/*`
      - `status`
      - `list`
      - `health`
      - `verify`
      - `add`
- **BEFEHLE** `cmd · 47·06`
  - Skripte
    - `/api/scripts/*`
      - `list`
      - `list-frag`
      - `run`
- **ADMIN** `admin · 47·11`
  - Verwaltung
    - `/api/admin/*`
      - `apply`
      - `backup`
      - `fenster`
      - `integrity`
      - `files`
      - `source-directories`
      - `… (weitere)`
    - `auth/*`
      - `login`
      - `logout`
      - `status`
    - `system/web-*`
      - `start`
      - `stop`
      - `restart`
    - `scan-*`
      - `start`
      - `stop`
      - `dirs`
    - `auto-update`

## 4 · Referenz — Bildschirm-Bereiche

| Teil | ID | Beschreibung |
|---|---|---|
| ROLANDOS-Block | `#kopf-elbow` | Goldener Block links oben mit Titel und Untertitel |
| Statuszeile | — | Sternzeit, Uhr, Kontext-Ampel, Verbindungsstatus, Seitentitel |
| Kaskade | `#kaskade` | Schmale linke Spalte, 112px, rein optisch |
| Mitte | — | Animation, Schritt-Fenster, vier Messkarten |
| Dienste-Fenster | `#fenster-dienste` | Linkliste zu den Hauptseiten mit Online-Status |
| Meldungen-Fenster | `#fenster-meldungen` | Uncommittete Änderungen, Fristen |
| Pad-Leiste | `#pads` | Elf farbige Kacheln, ein Klick pro Menüpunkt |
| Spine | `#spine` | Rechte Leiste, 166px, volle Höhe, Navigation + Statusdaten |

## 5 · Referenz — Navigationspunkte (Ebene 0 + Ebene 1)

### DASHBOARD `47·00`

Hauptpunkt. Kinder: ÜBERSICHT, SYSTEM, UMGEBUNG, LOGBUCH.

| Menüpunkt | ID | Beschreibung |
|---|---|---|
| ÜBERSICHT | `over · 47·01` | Dashboard-Ansicht · Lage in einem Blick. Standardseite beim Start. |
| SYSTEM | `system · 47·07` | Live-Fenster aller Dashboard-Endpunkte. |
| UMGEBUNG | `env · 47·05` | Wetter und Hausensoren. |
| LOGBUCH | `log · 47·04` | Erfassung und Sitzungshistorie. |

### MILESTONES `47·20`

Hauptpunkt. Kinder: MISSIONEN, REGELN.

| Menüpunkt | ID | Beschreibung |
|---|---|---|
| MISSIONEN | `missions · 47·02` | LCAR- und TASK-Register. |
| REGELN | `regel · 47·09` | Verfassung · Regelwerk. |

### INDEX `47·40`

Hauptpunkt. Kinder: DOKUMENTE, KONSTRUKTION, VAULT.

| Menüpunkt | ID | Beschreibung |
|---|---|---|
| DOKUMENTE | `docs · 47·03` | Archiv, Scans, OCR-Index. |
| KONSTRUKTION | `bau · 47·08` | Baumindex des Projektaufbaus. |
| VAULT | `vault · 47·10` | Verschlüsselte Ablage. |

### ADMIN `47·60`

Hauptpunkt. Kinder: BEFEHLE, ADMIN.

| Menüpunkt | ID | Beschreibung |
|---|---|---|
| BEFEHLE | `cmd · 47·06` | Skriptausführung mit Ausgabe. |
| ADMIN | `admin · 47·11` | Steuerung · Anmeldung nötig. |

## 6 · Referenz — Datenquellen je Menüpunkt (Ebene 2 + Ebene 3 + Ebene 4)

Aus `UI-ZUORDNUNG.md` (alt → neu). Spalte „Optionen" ist leer, wenn ein Endpunkt keine hat.

| Menüpunkt | Ebene 2 — Datenquelle | Ebene 3 — Endpunkt | Ebene 4 — Optionen |
|---|---|---|---|
| ÜBERSICHT | Dashboard & Status | `tagesaufgabe` | — |
| ÜBERSICHT | Dashboard & Status | `priority` | — |
| ÜBERSICHT | Dashboard & Status | `next-task` | — |
| ÜBERSICHT | Dashboard & Status | `active-mission` | — |
| ÜBERSICHT | Dashboard & Status | `alerts` | — |
| ÜBERSICHT | Dashboard & Status | `fristen` | — |
| ÜBERSICHT | Dashboard & Status | `sysdash` | — |
| ÜBERSICHT | Dashboard & Status | `dienste-status` | — |
| ÜBERSICHT | Dashboard & Status | `system/status` | — |
| ÜBERSICHT | Dashboard & Status | `ai-status` | — |
| SYSTEM | CMS | `status` | — |
| SYSTEM | CMS | `routing` | — |
| SYSTEM | CMS | `budget` | — |
| SYSTEM | CMS | `costs` | — |
| SYSTEM | CMS | `models` | — |
| SYSTEM | CMS | `model-states` | — |
| SYSTEM | CMS | `providers` | — |
| SYSTEM | Modell-Auswahl | `model-info` | — |
| SYSTEM | Modell-Auswahl | `model-selection` | — |
| SYSTEM | KI-Status | `ai-status` | — |
| UMGEBUNG | Geräte | `devices (/api/devices)` | — |
| LOGBUCH | Git | `log` | — |
| LOGBUCH | Git | `status` | — |
| LOGBUCH | Git | `branches` | — |
| LOGBUCH | Git | `commit` | — |
| LOGBUCH | Git | `push` | — |
| LOGBUCH | Git | `merge` | — |
| LOGBUCH | CMS | `sessions` | — |
| LOGBUCH | CMS | `events` | — |
| MISSIONEN | Missionen & Aufgaben | `milestones` | — |
| MISSIONEN | Missionen & Aufgaben | `tasks/*` | `current`, `next`, `previous`, `queue`, `done`, `by-milestone`, `backlog` |
| MISSIONEN | Missionen & Aufgaben | `ea/*` | `status`, `next` |
| REGELN | Regelwerk | `/api/rules` | — |
| DOKUMENTE | Scans & Import | `scans` | — |
| DOKUMENTE | Scans & Import | `import` | — |
| DOKUMENTE | Scans & Import | `backup` | — |
| DOKUMENTE | Dateien | `files` | `write` |
| DOKUMENTE | Dateien | `import/*` | `sources`, `stats`, `fristen` |
| KONSTRUKTION | Bauindex | `system/index` | — |
| KONSTRUKTION | Bauindex | `by-milestone` | — |
| KONSTRUKTION | Bauindex | `backlog` | `raw` |
| KONSTRUKTION | Bauindex | `vorgaben` | `raw` |
| VAULT | Vault | `/api/vault/*` | `status`, `list`, `health`, `verify`, `add` |
| BEFEHLE | Skripte | `/api/scripts/*` | `list`, `list-frag`, `run` |
| ADMIN | Verwaltung | `/api/admin/*` | `apply`, `backup`, `fenster`, `integrity`, `files`, `source-directories`, `… (weitere)` |
| ADMIN | Verwaltung | `auth/*` | `login`, `logout`, `status` |
| ADMIN | Verwaltung | `system/web-*` | `start`, `stop`, `restart` |
| ADMIN | Verwaltung | `scan-*` | `start`, `stop`, `dirs` |
| ADMIN | Verwaltung | `auto-update` | — |

---

Quelle: `PROJECTBASE/APP/WEB/PUBLIC/index-neu.html` (Layout-Maße, `GROUPS`/`NAV`) · `PROJECTBASE/APP/WEB/UI-NEU/ELEMENT-IDS.md` (Bauteil-Beschreibungen) · `UI-ZUORDNUNG.md` (alte API-Endpunkte → neue Menüpunkte, als Ebene 2/3/4 dargestellt).
