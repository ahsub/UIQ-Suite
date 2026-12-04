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


# UIQ — Übergabeprotokoll 04.12.2026 → 05.12.2026

**Datum:** 04.12.2026 (Freitag), Session ca. 18:16–19:20 Uhr MEZ
**Status:** Neues privates Repository `ahsub/uiq-tracker` als repoübergreifendes Aufgabenregister eingerichtet. Migrationsliste nach zwei Review-Runden auf `main` (`3faac27`); 69 Issues angelegt (#2–#70). Repoübergreifender Querverweistest (PR #3 in `uiq-devtools`) bestanden mit dokumentierter Einschränkung; Testdatei und Test-Branch entfernt. Keine Änderung an Produktionscode, Workflows, Workern, Digest, KV oder `SUITE.md`.
**Zweck:** Festhalten des Tracker-Aufbaus, der Freigaben und ihrer Grenzen, des Testergebnisses, des tatsächlichen Stands von №85 sowie der offenen Folgearbeiten.

> Quellenhinweis: Repository-Stände per `git ls-remote` und GitHub-API am 04.12.2026 abgefragt. Reviews durch ChatGPT, von Axel als Text übermittelt. Freigaben durch Axel im Chat.

## 1. Stand der Repos

| Repository | Branch | Commit | Inhalt / Änderung in dieser Session |
|---|---|---|---|
| uiq-tracker (privat, neu) | `main` | `3faac27` | `README.md` (Anlage durch Axel), `docs/MIGRATIONSLISTE-2026-12-04.md` (Fassung 2.1) |
| uiq-devtools | `main` | `7113606` | Merge PR #3 (`6b0a869`) und Entfernen der Testdatei (`7113606`); Netto-Inhalt gegenüber `2cd642d` unverändert (0 geänderte Dateien) |
| UIQ-Suite | `main` | `5b76531` | unverändert (SUITE v4.55) |
| ko-aggregator | `main` | `5baa70b` | in dieser Session unverändert. Seit `d8825e6` nur Nachtlauf- und Bot-Commits (`098aba7`, `8572234`, `c01fcb6`, `5baa70b`) |
| axel-scanner | `main` | `113429d` | unverändert (v518) |
| ko-modules | `main` | `6fabca4` | unverändert (2.56.1) |

## 2. Tracker-Migration

1. **Entscheidung Werkzeug:** GitHub Issues in einem privaten, repoübergreifenden Repository statt Notion, Linear oder Obsidian. Gründe: gemeinsamer Zugriff von Autor und Reviewer, kein zweites Wahrheitssystem neben dem Code, Tickernamen bleiben privat.
2. **Status als Labels, nicht als Project-Felder:** GitHub Projects (V2) ist aus Claude-Sessions nicht bearbeitbar (GraphQL gesperrt). Ein Project-Board kann später als reine Ansicht dazukommen.
3. **Labels:** Status (7): `offen`, `in-arbeit`, `review`, `gemergt`, `live-test`, `abgenommen`, `zurueckgestellt`. Phase (4), Bereich (8), Quelle (5). Dazu `gesperrt:runde2` als **Umsetzungssperre, nicht als Status**.
4. **Milestones:** `Go/No-Go Dezember 2026` (#1; ohne Fälligkeitsdatum, ohne zugeordnete Issues) und `Runde 2` (#2; 4 Termin-Issues).
5. **Migrationsliste:** Fassung 1 (`b3383d7`) → Review „Änderungen erforderlich“ (R1–R6) → Fassung 2 (`3de3a70`) → Review „im Wesentlichen bestanden“ mit einem Zusatzpunkt (Freigabebedingung №77 für alle Teilpunkte) → Fassung 2.1 (`3faac27`). Per Fast-Forward nach `main` übernommen, nach Freigabe durch Axel. SHA-256-Präfix der Datei: `7978390b2888335d`.
6. **Angelegt (#2–#70):** 20 Issues aus 13 aktiven SUITE-Einträgen (№77 in 8 Issues), 20 geparkte SUITE-Einträge (`status:zurueckgestellt`), 17 Punkte aus Übergabeprotokollen und Dokumenten, 4 Runde-2-Termine (#59–#62), 7 Research-Punkte `regime-test` (#63–#69), 1 Branch-Aufräumen (BR-1, #70). Abgleich aller 69 Issues gegen die geprüfte Vorlage: keine Abweichung.
7. **Nicht übernommen:** 43 Punkte ungeklärten Status (33 SUITE-Haupteinträge, 4 Teilpunkte, 6 Punkte aus Übergaben und Dokumenten). Sie bleiben außerhalb des Trackers, bis Axel sie einzeln eingeordnet hat.
8. **Geltungsbereich:** Der Tracker ist **im festgelegten Teilumfang betriebsbereit und dient als Aufgabenregister. Die Anlage der Issues ist keine Umsetzungsfreigabe.** Er ist kein vollständiges UIQ-Backlog (Lücken: Abschnitt 7).

## 3. Stichprobe (Axel, 04.12.2026)

| Bereich | Ergebnis |
|---|---|
| #8–#15 (№77) | bestanden: Freigabebedingung „Freeze unverändert; keine Umsetzung vor ausdrücklicher Freigabe“ (SUITE Z. 2630) in allen acht; B1, B2, B4, B8 zusätzlich `gesperrt:runde2` |
| #16, #17 (№80/№81) | bestanden: drei Abnahme-Ebenen (Reviewer-Bewertung, Merge-/Deployment-Freigabe Axel, Abnahme nach Live-Betrieb = nicht belegt), `status:live-test`, Verweis auf #48 |
| #21 (№85) | bestanden: „Ausgeliefert“ und „Offen“ getrennt |
| #48 (U-10a) | bestanden: kanonisches Issue Gate-Datenbasis, `gesperrt:runde2`. Redaktionelle Wiederholung der kanonischen Zuordnung am Ende (kein sachlicher Fehler) |
| #59–#62 | bestanden: offen, Milestone „Runde 2“ |

## 4. Repoübergreifender Querverweistest

| Schritt | Beleg |
|---|---|
| Testobjekte | Tracker-Issue #1, PR #3 in `uiq-devtools` mit `Closes ahsub/uiq-tracker#1` in PR-Text und Commit-Nachricht |
| Querverweis | Timeline-Ereignis `cross-referenced` 17:41:58 UTC |
| Vorprüfung vor Merge | 1 Commit (`e95d556`), 1 Datei (`_tracker-test/README.md`, +1/−0), Basis `main` `2cd642d` unverändert |
| Merge (Freigabe Axel) | 18:06:23 UTC, Methode „merge“, Merge-Commit `6b0a869` |
| Schließen | Issue #1 `closed` 18:06:27 UTC, `state_reason` completed; kein manuelles Schließen |
| Dokumentation | Kommentar in Issue #1 **vor** dem Aufräumen |

**Einschränkung:** Das `closed`-Ereignis trägt keinen `commit_id` und nennt den PR nicht als Auslöser. Der Nachweis beruht auf der zeitlichen Abfolge (4 s) und darauf, dass in der Session kein Schließ-Aufruf erging. Er ist kein direkter kausaler Ereignisnachweis. **Der Test bestätigt nur den geprüften Weg** (öffentliches Repository → privater Tracker, Merge in den Default-Branch), keine allgemeine Zuverlässigkeit repoübergreifender Verknüpfungen.

## 5. Aufräumen

- Testdatei entfernt: `uiq-devtools` `7113606` (direkt auf `main`, 1 Datei, −1 Zeile).
- Test-Branch `test/tracker-querverweis`: Löschversuche aus der Claude-Session abgewiesen (API HTTP 403, `git push --delete` Verbindungsabbruch). Von Axel um ca. 19:14 MEZ gelöscht, per API geprüft (HTTP 404). Abschluss in Issue #1 vermerkt.
- Verbleibende Branches in `uiq-devtools`: `main`, `review-runde2-v1.1.1`, `review-runde2-v1.1.4`. Die beiden Review-Branches gehören zu BR-1 (#70) und werden erst nach Diff-Prüfung und Freigabe entschieden.
- In `uiq-tracker` besteht noch `review-migrationsliste` (0 vor, 0 hinter `main`). Löschen optional.

## 6. №85 — tatsächlicher Stand

Korrektur zum Protokoll vom 03.12.2026: Dort steht ko-aggregator `2fea038` „unverändert“. Nach Sitzungsende (07:55 MEZ) kamen zwei Commits zu №85 auf `main`. Ob sie sich im Nachtlauf zum 04.12. wie vorgesehen ausgewirkt haben, wurde in dieser Session **nicht** geprüft.

**Ausgeliefert**
- `ko-aggregator` `08e3cf4` (03.12.2026, 08:32 MEZ): „SUITE №85 Sofortmaßnahme (Prüfstand): Session-Schranke für zeitgesteuerte Läufe“; geändert nur `.github/workflows/market-aggregator.yml` (+35 Zeilen).
- `ko-aggregator` `d8825e6`: „SUITE №85 Sofortmaßnahme: Grenzen A/B im Workflow-Kommentar dokumentiert (nach Review)“.

**Offen (№85 ist nicht erledigt; Tracker #21, `status:in-arbeit`)**
- Klärung des Cloudflare-Auslösers: deployte Cron-Trigger von `ko-watchdog` und `ko-cron-trigger`, tägliche Dispatches 04:15 UTC, verspätete zeitgesteuerte Läufe (Übergabe 01.12. und 03.12.).
- Batch-Protokoll (Grund für die fehlende Dividend-Anfrage im Batch-Modus).
- Korrektur-Archiv.
- SUITE №85 führt weiterhin den Status „DOKUMENTIERT“. Die Fortschreibung auf den Teilstand gehört in die nächste reguläre SUITE-Runde (nicht in dieser Session geändert).

## 7. Offene Punkte

1. **PRs und Issues in UIQ-Suite und ko-modules** nicht erfasst (API-Anbindung in der Claude-Session abgelehnt, Webseite rate-limitiert). Nicht als „keine offenen Punkte“ werten.
2. **43 ungeklärte Punkte** einordnen (aktiv / geparkt / erledigt / noch prüfen), in einer eigenen Entscheidungsrunde. Vorlage je Punkt: alte Nummer, Kurztitel, Fundstelle, Statusbegründung. „Erledigt“ nur mit Beleg.
3. **Übergabeprotokolle 09.07.–07.10.2026** (ca. 80 Dateien) nicht einzeln ausgewertet; Grenze der Migrationsliste §0.2.
4. **Milestone „Go/No-Go Dezember 2026“:** Fälligkeitsdatum und zugeordnete Issues festlegen (Axel).
5. **GitHub-Rechte ChatGPT:** Die App meldet `admin`/`push`. Sofern es sich um eine installierte GitHub App handelt, kann der Installierende den vom Anbieter festgelegten angeforderten Rechteumfang nicht selbst auf „Read“ herabsetzen. Möglich sind die Einschränkung des Repository-Zugriffs auf ausgewählte Repositories, das Suspendieren oder Deinstallieren der App sowie gegebenenfalls der separate Widerruf einer Benutzerautorisierung. Änderungen am angeforderten Rechteumfang nimmt der App-Anbieter vor; neue Berechtigungen müssen vom Installierenden genehmigt werden. Aktueller Stand: Selbstverpflichtung des Reviewers, nichts ohne Freigabe zu ändern. Gegebenenfalls Repository-Zugriff einschränken (Axel).
6. **Aus dem Protokoll vom 03.12. (in dieser Session nicht bearbeitet):**
   - **Prüfung des regulären Laufs am 04.12. früh:** Status am Sessionende nicht nachgetragen; insbesondere Digest 15/15, Aktualität der Dividend-Daten und Schlüsselfehler nicht als geprüft bestätigt.
   - Merge №82 (#18): unverändert offen.
   - TR-Backup-Prüfung Sa 05.12., 12:00 Uhr (#59): unverändert offen.

## 8. Fehler und Korrekturen

- **Migrationsliste Fassung 1 (Claude):** №77 nur mit vier von neun Teilpunkten erfasst; Mengenkontrolle nicht disjunkt; Vollständigkeit zu stark formuliert. Durch Review R1–R6 aufgedeckt, in Fassung 2 behoben.
- **Zeilennummern №77 in Fassung 2 (Claude):** zunächst um eine Zeile verschoben, vor dem Commit gegen SUITE.md geprüft und korrigiert. Ebenso vor dem Commit korrigiert: zwei Zählangaben (E 17 → 16; Übergabe-Issues 18 → 17).
- **Voreiliger Kommentar in Issue #1 (Claude):** meldete den Test-Branch als gelöscht, bevor die Löschung gelungen war. Sofort auf den tatsächlichen Stand korrigiert.
- **Reviewer-Empfehlung ≠ Freigabe:** Eine als Text übermittelte Empfehlung des Reviewers wurde nicht als Freigabe behandelt. Die Issue-Anlage und der Merge-Test erfolgten erst nach Axels ausdrücklicher Freigabe.
