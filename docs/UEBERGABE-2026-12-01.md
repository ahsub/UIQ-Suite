## PFLICHT-HEADER — an den Anfang jedes neuen Übergabeprotokolls stellen

---

**Bevor du irgendetwas aus diesem Protokoll als gegeben behandelst:**

1. **Dieses Dokument beschreibt einen behaupteten Zustand, keinen verifizierten.**
   Jede Zeile hier ("v281 deployed", "X funktioniert", "Y ist erledigt") ist eine
   Aussage der letzten Session über sich selbst — nicht dein eigenes Wissen.
   Du hast das nicht gesehen. Du hast es nicht getestet. Behandle es wie eine
   Behauptung eines Kollegen, nicht wie dein eigenes Gedächtnis.

2. **Bei jedem neuen Feature/jeder neuen Registry/jedem neuen Datenpfad:
   Prüfe die Verbindung, nicht nur die Existenz.**
   "Der Code ruft `getElementById('x')` auf" beweist nicht, dass `x` existiert.
   "Die Registry sagt `domId: y`" beweist nicht, dass `y` im DOM landet.
   Wenn eine Prüfung möglich ist (grep, Parser, Live-Check) — mach sie, bevor
   du sagst "das funktioniert".

3. **Eine Behauptung, die du nicht geprüft hast, markierst du als ungeprüft.**
   Sag "laut Protokoll erledigt, von mir noch nicht verifiziert" statt
   "erledigt". Der Unterschied ist der ganze Punkt.

4. **Skepsis ist keine Unhöflichkeit gegenüber der Vorsession.**
   Die letzte Session hat nach bestem Wissen gearbeitet. Trotzdem können
   Registry-Einträge auf tote IDs zeigen, Feldnamen können falsch geschrieben
   sein, "deployed" kann ein stiller Fehlschlag sein. Das Finden solcher
   Lücken ist keine Kritik an der Vorarbeit — es ist der Job dieser Session.

5. **Wenn Axel eine Diskrepanz meldet (Screenshot, Konsolen-Log, "das stimmt
   nicht"): das ist immer Grund für Deep-Debug, nie für eine schnelle
   Plausibilitäts-Antwort.** Nicht raten, woran es liegen könnte — nachsehen,
   woran es liegt. Erst wenn eine Ursache durch Code/Konsole/Parser bestätigt
   ist, gilt sie als gefunden.

6. **Never guess, always correctly diagnose (SUITE.md Grundgesetz #9).**
   Ein plausibler Fix ohne verifizierten Root-Cause-Beleg gilt als Vermutung,
   nicht als Fix — unabhängig davon, wie überzeugend die Erklärung klingt oder
   wie oft ein ähnliches Muster schon funktioniert hat. Präzedenzfall
   (23.09.2026): `ko-prompts.js` v2.54.1 (Fettdruck-Anweisung für Ticker) war
   gut begründet, aber unverifiziert — und schlug live fehl. Erst reines
   Diagnose-Logging (ohne jede Verhaltensänderung) deckte die tatsächliche
   Ursache auf (v2.54.2: fett geschriebene Markdown-Überschriften brachen die
   Ticker-Extraktions-Regex). Erst danach griff der gezielte Fix nachweislich.
   Konsequenz für diese Session: bei unerwartetem Verhalten lieber einen Lauf
   in reine Diagnose investieren (Logging, kein Verhaltenseingriff), als aus
   der ersten plausiblen Hypothese sofort einen Fix zu bauen — auch wenn das
   einen Zyklus länger dauert.

7. **Tests für öffentlichen Output prüfen den Inhalt, nicht nur die Struktur.**
   "Überschrift 7 ist vorhanden" beweist nicht, dass unter Überschrift 7 der
   richtige Text steht. Präzedenzfall (24.09.2026):
   `generate_public_recommendations.js` v1.22 bestand Golden-Test,
   Szenario-Tests und E2E-Test — alle prüften nur, ob die Abschnitts-
   Überschriften vorhanden waren. Live standen in Abschnitt 7+8 aller 15
   Strategien die Prompt-Anweisungen an das Modell ("PFLICHT-SATZMUSTER",
   "Grundgesetz #11", "EIC-exklusiv") statt fertigem Text. Root Cause: derselbe
   String wurde für zwei Rollen benutzt (Anweisung ans Modell UND öffentlicher
   Text). Konsequenz: Prüfungen für öffentlichen Text gegen echte historische
   Outputs kalibrieren — mit positiven Fällen (gültige Texte müssen bestehen)
   UND negativen Fällen (bekannt fehlerhafte Texte müssen durchfallen), bevor
   sie live Strategien blockieren dürfen. Und: Prompt-Anweisung ≠ Output — nie
   denselben String für beide Rollen verwenden.

8. **Pro Nacht nur eine Produktionsänderung.**
   Wenn zwei Änderungen gemeinsam in denselben Nachtlauf gehen und etwas
   abweicht, lässt sich die Abweichung keiner der beiden eindeutig zuordnen.
   Weitere fertige Änderungen warten, bis die vorherige live bestätigt ist —
   notfalls über einen manuellen Lauf, damit nicht auf den nächsten Nachtlauf
   gewartet werden muss. Präzedenzfall (24.09.2026): Phase C der
   TICKER_MASTER-Migration wurde fertig gebaut und getestet, aber bewusst erst
   nach der Live-Bestätigung von v1.23 zum Commit freigegeben.

**Kurzform, die für den Rest der Session gilt:**
*Verifiziert vor behauptet. Geprüft vor plausibel. Gezeigt vor versprochen.*

---

# UIQ — Übergabeprotokoll 01.12.2026 → 02.12.2026

**Datum:** 01.12.2026 (Dienstag), Session ca. 05:12–06:15 Uhr MEZ
**Status:** Eine Infrastruktur-Änderung in Produktion: Ablage des wöchentlichen Track-Record-Backups nur noch privat in `uiq-archive` (`ko-aggregator` PR #1, `f82ebf1`), dazu Nachtrag 1 zum Evaluationsprotokoll Runde 2 (`regime-test` PR #2, `2e060b0`). Beides nach zwei Review-Runden durch ChatGPT und einem echten Schreibtest gemergt. Keine Änderung an Aggregator-Berechnungen, Scores, Gates, Registry, Digest, Worker oder KV. Keine Einsicht in Track-Record-Ergebnisse ab 09.11.2026.
**Zweck:** Festhalten der Prüfung der Aggregator-Läufe seit 27.11., der belegten Ursache des Ausfalls vom 28.11. (GH001), des Fixes mit Tests, Review und Merge sowie der offenen Punkte zu Cron und Cloudflare-Triggern.

> Quellenhinweis: Lauf- und Schrittstatus über die GitHub-Actions-REST-API und Job-Logs; Fehlermeldung von Lauf #403 aus Axels Screenshot; Repo-Stände aus frischen Klonen bzw. `git ls-remote` vom 01.12.2026, ca. 06:10 Uhr MEZ. Reviews durch ChatGPT, von Axel als Text übermittelt. Zeiten in UTC, wenn nicht anders angegeben.

## 1. Stand der Repos und Dateien

| Repo | Stand `main` | Änderungen dieser Session |
|---|---|---|
| `ahsub/ko-aggregator` | `f82ebf1` (01.12.) | PR #1 (Squash): TR-Backup nur noch privat. Prüf-Branch `fix/tr-backup-uiq-archive` (`3ba52b9`) bleibt stehen |
| `ahsub/regime-test` | `2e060b0` (01.12.) | PR #2 (Squash): Nachtrag 1 zum Evaluationsprotokoll. Prüf-Branch `review-evalprotokoll-nachtrag-1` (`16c8b57`) bleibt stehen; `h19-financial-dynamics-entwurf` (`e1af744`) unverändert |
| `ahsub/uiq-archive` | nicht direkt gelesen | Archiv-Commit `5b71ebb` durch Schreibtest #12 (laut Log und Reviewer-Prüfung) |
| `ahsub/UIQ-Suite` | `7cb0d7e` (30.11.) | nur dieses Protokoll |

| Datei | SHA-256 | Ablage |
|---|---|---|
| `tr_backup.py` (v1.2.1) | `de0ed9ce425ef9a5…` | `ko-aggregator` (`f82ebf1`) |
| `archive_tr_backup.sh` (v1.0.1, neu) | `b81d5e2f7a66661c…` | `ko-aggregator` (`f82ebf1`) |
| `.github/workflows/market-aggregator.yml` (v1.8.1) | `00ad951ef46f9dae…` | `ko-aggregator` (`f82ebf1`) |
| `.github/workflows/tr-backup-saturday.yml` (v1.1.1) | `6f1c8970376c04b8…` | `ko-aggregator` (`f82ebf1`) |
| `EVALUATIONSPROTOKOLL-TR-RUNDE2-v1.0.md` mit Nachtrag 1 | `8aa0b9b3dc53ef89b2dccad0fbd02bd18fea3b31714cca86522dc669411b1560` | `regime-test/docs/preregistration/` (`2e060b0`); vorher `7716675675995ee9…` |
| erstes privates TR-Backup `tr_backup_2026-12-01T045355Z.json.gz` | Original `8a2c9f8b17bdd804eca7d2e8010da5b368969d309094c9aeab7b778b7d254197`, gz `9b3f235cedd51580…` | `uiq-archive/backups/tr/` (`5b71ebb`); Original 111.264.530 B, gz 16.343.551 B, `failedKeyCount` 0 |

## 2. Ergebnisse

1. **Läufe seit Freitag 27.11. (Actions-API):**

   | Lauf | Auslöser | Start (UTC) | Ergebnis |
   |---|---|---|---|
   | `market-aggregator` #402 | schedule (Do-Lauf) | 27.11. 03:58 | Erfolg |
   | `market-aggregator` #403 | schedule (Fr-Lauf) | 28.11. 03:46 | **Fehler** im Schritt „Archive committen“ |
   | `TR-Backup (Samstag)` #11 | schedule | 28.11. 06:03 | **Fehler**, gleiche Ursache |
   | `market-aggregator` #404 | workflow_dispatch (ahsub) | 29.11. 04:15 | Erfolg |
   | `market-aggregator` #405 | workflow_dispatch (ahsub) | 30.11. 04:15 | Erfolg |
   | Mo-Lauf 30.11. 22:00 (schedule) | — | — | **nicht gestartet** (kein Lauf vorhanden) |
   | `market-aggregator` #406 | workflow_dispatch (ahsub) | 01.12. 04:15 | Erfolg; Commit `7987f7b`, Breadth 30.11., IV 653 Ticker, Snapshot in `uiq-archive` (`3b59124`) |

2. **Ursache des Ausfalls (belegt, Log #403):** `remote: error: GH001: Large files detected` für `backups/tr_backup_latest.json`, `pre-receive hook declined`. Dateigröße aus der Repo-Historie: 01.11. 85,0 MB · 07.11. 91,5 MB · 14.11. 98,1 MB · 21.11. 104,7 MB (knapp unter 100 MiB) · 28.11. abgelehnt. Der Testlauf am 01.12. erzeugte 111,26 MB (106,1 MiB). Folge am 28.11.: kein Archiv-Commit (auch Breadth/IV/Fundamentals dieses Laufs), **Wochen-Backup vom 28.11. verloren**. Die Freitagsdaten (Breadth 27.11.) wurden durch Lauf #404 nachgetragen.
3. **Fix (PR #1, `f82ebf1`):**
   - `tr_backup.py` v1.2.1: erzeugt das JSON unverändert; neu sind eine deterministische gzip-Kopie (Level 9, mtime 0) und `meta.json` mit SHA-256 und Größe von Original und gz, eine Selbstprüfung der Byte-Identität, exklusives Anlegen (kein Überschreiben bei gleichem Sekundenstempel) und `GITHUB_OUTPUT` `due`/`ok`. Ein fälliges, gescheitertes Backup endet mit Exit 1 statt Exit 0.
   - `archive_tr_backup.sh` v1.0.1: Vorprüfung (gz-Hash, Original-Hash, Größe ≤ 95 MB), Ablage unter `uiq-archive/backups/tr/` per Deploy Key, kein Überschreiben, zweiter Versuch, Remote-Nachkontrolle (HEAD und Blob-IDs). `archived=true` nur bei nachgewiesener Ablage, `archived=false` nur bei „nicht fällig“; fällig ohne gz bzw. unbekannter Status → Exit 1.
   - Workflows: neuer Archiv-Schritt; `backups/tr_backup_latest.json` wird nur bei `archived=true` aus dem öffentlichen Repo-Stand entfernt. Breadth/IV/Fundamentals bleiben unabhängig commitbar.
4. **Tests (lokal, mit dem Backup vom 01.11. — vor Stichprobenbeginn, Blindregel gewahrt):** gemessen 85,04 → 12,62 MB, reproduzierbarer gz-Hash. Bei gleichem Hash-Seed ist das JSON von v1.1 und v1.2.1 byte-identisch. 6 Fälle `tr_backup.py`, 11 Fälle `archive_tr_backup.sh` gegen lokale Bare-Repos (`file://`, blob-los), Commit-Schritt mit `archived` true/false/leer. actionlint ohne neue Befunde.
5. **Review ChatGPT:** Die 1. Runde fand einen Merge-Blocker: Das öffentliche Backup wäre auch bei gescheiterter privater Ablage entfernt worden. Dazu kamen Statussteuerung, Dateikonflikte und zwei Protokollpunkte. Die 2. Runde verlangte eine Textkorrektur (Nachtrag Nr. 3). Nach der 3. Fassung kam die Freigabe, ebenso für beide Squash-Merges.
6. **Schreibtest (Axels Freigabe, Start durch Claude per API):** `TR-Backup (Samstag)` #12 auf dem Prüf-Branch, alle Schritte grün. In `uiq-archive` ist der Commit `5b71ebb` entstanden, mit gz und meta unter `backups/tr/`. Der Lauf meldete `archived=true`; danach entfernte der Bot-Commit `3ba52b9` die öffentliche Datei auf dem Prüf-Branch. Der Reviewer hat die fünf Nachweise unabhängig über Actions-Daten, Log und `uiq-archive` geprüft (Commit, Tree und Metadaten, kein Backup-Inhalt).
7. **Merges und Kontrolle:** PR #1 → `f82ebf1`, PR #2 → `2e060b0`. Auf frischen Klonen geprüft: Der Inhalt ist identisch mit den Branch-Ständen, `tr_backup_latest.json` steht nicht mehr im aktuellen Stand von `main`, und der Protokoll-Hash ist wie erwartet unverändert.

## 3. Entscheidungslage

- **Ablage TR-Backup (Axel, Review-Freigabe 01.12.):** Das Backup wird nur noch privat in `uiq-archive/backups/tr/` abgelegt, als gzip mit Metadaten. Die öffentliche Git-Historie bis 21.11. bleibt unverändert; eine Bereinigung der Historie gehört ausdrücklich nicht dazu.
- **Akzeptiertes Restrisiko (Nachtrag Nr. 6):** Kein Artefakt-Rückfallweg, weil Artefakte eines öffentlichen Repos für angemeldete Nutzer abrufbar sind. Scheitert die Ablage, ist dieser Stand verloren und wird als Vorfall vermerkt.
- **Runde 2 (Nachtrag 1, gilt ab `f82ebf1`):** Das „aktuelle tr-Backup“ beim Freeze ist das jüngste Paar in `uiq-archive/backups/tr/`. Vor jedem Lauf werden `gz_sha256` und `json_sha256` geprüft. Als Backup-Hash im Laufprotokoll gilt `json_sha256`; `provenance.backup_sha256` muss ihm entsprechen.
- **Schreibrechte dieser Session:** `ko-aggregator` mit Axels Freigabe (Prüf-Branch, Schreibtest, Merge); `regime-test` wie am 30.11. erteilt.
- **Rollen** unverändert: Axel entscheidet, Claude ist Autor, ChatGPT ist der einzige Reviewer.

## 4. Nächste Schritte

1. **Laufprotokoll Runde 2 (Axel):** Vorfall eintragen. Das Backup vom 28.11. fehlt (Lauf #403 und #11, GH001) und wird nicht rekonstruiert. Das erste private Backup ist der Teststand vom 01.12.
2. **Erster produktiver Lauf mit neuem Archivweg:** der verzögerte Freitagslauf (erwartet Samstag 05.12. ca. 04:00 UTC) und `TR-Backup (Samstag)`. Danach prüfen: Archiv-Commit in `uiq-archive`, `archived=true`, Archiv-Commit in `ko-aggregator` mit Breadth, IV und Fundamentals.
3. **Cron und Cloudflare (eigenes Thema, Axel am Rechner):** Im Cloudflare-Dashboard die tatsächlichen Cron-Trigger von `ko-watchdog` und `ko-cron-trigger` ablesen.

## 5. Offene Punkte

- **Verzögerte Cron-Läufe:** Geplante Läufe (`00 22 * * 1-5`) starten rund 6 Stunden zu spät (27.11. 03:58, 28.11. 03:46); der Lauf vom Montag 30.11. fehlte ganz. Folge: Der „Freitagslauf“ läuft faktisch am Samstag (UTC), und der Samstags-Guard in `tr_backup.py` greift dort. Der Kommentar im TR-Backup-Schritt von `market-aggregator.yml` („greift im Regelfall NIE mehr“) trifft damit nicht zu; das ist unverändert geblieben.
- **Tägliche manuelle Dispatches um 04:15 UTC (auch am Wochenende, Auslöser `ahsub`):** Laut Repo-Konfiguration passen sie zu keinem der Worker (`ko-watchdog` `45 22 * * 1-5`, `ko-cron-trigger` `00 22 * * 1-5`). Hypothese, nicht verifiziert: Der deployte Cron von `ko-watchdog` weicht ab und läuft in den Fallback „unbekannter Cron“ mit reinem Datums-Check, der dann täglich dispatcht.
- **Datenquellen-Check CBOE:** Der Check misst seit 25.09.2026 nur den Redirect (HTTP 307, `curl` ohne `-L`), nicht die Datei.
- **IV-Abdeckung schwankt:** 105 bis 657 Ticker je Tag (23.–26.11. niedrig).
- **Vorbestehend, nicht geändert:** `_diag_all_prefixes` in `tr_backup.py` ist ein Set; die Reihenfolge schwankt je Prozess, ohne Einfluss auf die Hashkette.
- **Doku nachziehen:** RUNBOOK §7.3 und `docs/TRACK_RECORD_SPEC.md` beschreiben noch „Git-Historie ist das Archiv“ mit Wiederherstellung aus der öffentlichen Historie. Der neue Weg (`uiq-archive/backups/tr/`, gz dekomprimieren, Hash prüfen) gehört dort hinein.
- **Bereinigung der öffentlichen Historie** (Backups bis 21.11., je bis zu ~105 MB): separates, risikoreiches Vorhaben, nur nach eigener Entscheidung.
- Offene Punkte aus den Protokollen vom 28.11. und 30.11. unverändert.

## 6. Fehler und Korrekturen dieser Session

- **Merge-Blocker in der 1. Fassung (gefunden durch ChatGPT):** Der Commit-Schritt mit `if: always()` hätte `tr_backup_latest.json` auch bei gescheiterter privater Ablage aus dem öffentlichen Repo entfernt. Außerdem hätte „keine gz-Datei“ bei gescheiterter Erzeugung als Erfolg gegolten. Behoben in `1c35823` (Status `archived`, `BACKUP_DUE`).
- **Nachtrag Nr. 3 zeitlich ungenau:** „nach dem Merge nicht mehr öffentlich“ korrigiert. Die Datei bleibt bis zur ersten bestätigten privaten Archivierung im aktuellen Stand.
- **Byte-Vergleich v1.1/v1.2 zunächst abweichend:** Ursache war die vorbestehende Set-Reihenfolge in `_diag_all_prefixes`. Mit festem Hash-Seed sind beide Versionen identisch. Keine Code-Änderung.
- **Zugriff:** Der erste Versuch, Schreib- und API-Zugriff auf `ko-aggregator` zu bekommen, wurde abgelehnt. Die Läufe wurden zunächst über Commits und Axels Screenshots rekonstruiert; der Zugriff kam erst nach Axels ausdrücklicher Freigabe für den Prüf-Branch.
- **Erste Laufzuordnung unscharf:** Die „manuellen“ Läufe wurden zunächst als „von github-actions gestartet“ gemeldet; laut Actions-Liste ist der Auslöser `ahsub`.

## 7. Verweise

- `ko-aggregator` PR #1, Squash `f82ebf1`; Prüf-Branch `fix/tr-backup-uiq-archive`; Fehler-Log Lauf #403 (Schritt „Archive committen“); Schreibtest `TR-Backup (Samstag)` #12
- `regime-test` PR #2, Squash `2e060b0`: `docs/preregistration/EVALUATIONSPROTOKOLL-TR-RUNDE2-v1.0.md` §10 Nachtrag 1
- `uiq-archive`: `backups/tr/tr_backup_2026-12-01T045355Z.json.gz` und `.meta.json` (`5b71ebb`)
- Auswertungsskript unverändert: `uiq-devtools/trackrecord-runde2/runde2_eval.py` 1.1.4 (`2cd642d`)
- Vorheriges Protokoll: `UIQ-Suite/docs/UEBERGABE-2026-11-30.md`
