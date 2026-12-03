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


# UIQ — Übergabeprotokoll 03.12.2026 → 04.12.2026

**Datum:** 03.12.2026 (Donnerstag), Session ca. 07:12–07:55 Uhr MEZ (Fortsetzung der Sitzung vom 02.12.)
**Status:** Eine manuelle Produktionsmaßnahme (Neuerzeugung des Public Digest für den 02.12., Freigabe Axel). Keine Codeänderung. SUITE fortgeschrieben bis v4.55 (№84, №85 mit Entscheidung zum 02.12.) auf `main`. Schlüsselwechsel abgeschlossen. Keine Einsicht in Track-Record-Ergebnisse ab 09.11.2026 (nur Logzeilen mit Anzahl).
**Zweck:** Festhalten des Vorfalls „Digest und Track-Record-Snapshot aus Intraday-Lauf“, der Korrektur, der Sicherung mit Prüfsummen, der Entscheidung zu Runde 2 und der offenen Punkte.

> Quellenhinweis: Laufdaten aus den GitHub-Actions-Logs von `ahsub/ko-aggregator` (Läufe `46932714696`, `47033825674`, `47049139760`), am 03.12.2026 abgerufen. Zeitstempel der Sicherung direkt an den Dateien auf Axels Rechner geprüft. Reviews durch ChatGPT, von Axel als Text übermittelt.

## 1. Stand der Repos

| Repository | Branch | Commit | Inhalt |
|---|---|---|---|
| UIQ-Suite | `main` | `2208d9d` | SUITE v4.55: №84 (EIC-Belegregeln, nach Runde 2), №85 (Intraday-Vorfall, Anforderungen, Entscheidung 02.12.) |
| ko-aggregator | `main` | `2fea038` | unverändert |
| ko-modules | `main` | `6fabca4` | unverändert (2.56.1) |
| axel-scanner | `main` | `113429d` | unverändert (v518) |

№82-Implementierungsbranches (`impl-82-eingabe-begriffe` in ko-modules `2eb8db5`, UIQ-Suite `9e2345f`, axel-scanner `33c9030`) unverändert, weder gemergt noch deployt.

## 2. Ablauf und Entscheidungen

1. **Schlüssel im Nachtlauf bestätigt** (Lauf `47033825674`, 04:15 UTC): KI-Enrichment (20 + 50 Kandidaten) und Morning Briefing liefen mit dem neuen GitHub-Schlüssel; keine Authentifizierungs- oder Workspace-Fehler.
2. **Vorfall:** Der zeitgesteuerte Lauf (cron 22:00 UTC) des 01.12. startete erst am 02.12. um 17:17 UTC (Lauf `46932714696`, während der US-Sitzung), erzeugte den Digest für den 02.12. und schrieb `tr:snap:2026-12-02` auf Intraday-Basis. Der Nachtlauf übersprang Digest und Snapshot (Handelstag-Check, Dedupe). Einziger Start in der US-Sitzung seit 09.11.2026. Einzelheiten: SUITE №85.
3. **Korrektur** (Freigabe Axel, 07:19 MEZ): Lauf `47049139760` mit `force_regenerate=true`, Referenztag 02.12., Marktstand `SNAP-20261203-062713Z`. 14/15 Strategien neu; **Dividend ohne Anfrage** (Grund im Batch-Modus nicht protokolliert), Dividend-Text bleibt aus dem Intraday-Lauf. Archiv `2026/12/02` unverändert (Intraday-Fassung), `internal/ai_budget/2026-12-02` überschrieben. Digest-Kosten 0,743 USD. Entscheidung Axel: Dividend-Text stehen lassen, kein Löschen, keine weitere Neuerzeugung.
4. **Runde 2** (Entscheidung Axel auf Empfehlung des Reviewers, vor der Auswertung): 02.12.2026 nicht auswertbar, aus der primären Auswertung ausgeschlossen, Snapshot unverändert, Ersatz durch den nächsten gültigen Tag im festgelegten Zeitraum, keine Verlängerung (SUITE №85, v4.55).
5. **SUITE:** №84 und №85 nach Reviewer-Prüfung und Freigabe Axel per Fast-Forward auf `main` (`823d951` → `2b405f3` → `2208d9d`).
6. **Schlüssel:** Alter Schlüssel und nicht benötigte Schlüssel (Bereich „Organization“) von Axel gelöscht. Im Einsatz: je ein Schlüssel mit Workspace „Default“ für GitHub `ko-aggregator` und den Worker `ko-ai`.
7. **Wrangler:** für die Sicherung angemeldet, danach abgemeldet (`whoami`: „not authenticated“).

## 3. Sicherung der korrigierten Fassung

Ablage lokal auf Axels Rechner unter `~/uiq-test82/digest-neu-2026-12-02/` (enthält Einzeltitel, nicht öffentlich). Zeitstempel geprüft: Digest `DIGEST-20261202`, erzeugt 03.12. 06:30:24 UTC; Marktstand 06:27:13 UTC; 14 KI-Texte 06:30:19 UTC; **Dividend 02.12. 17:27:59 UTC** (Intraday-Fassung). Ein erster Exportversuch ergab leere Dateien (Wrangler nicht angemeldet), beiseitegelegt unter `~/uiq-test82/leer-2026-12-03/`, nicht Teil des Nachweises.

| Datei | SHA-256 |
|---|---|
| ai_output_atmna.json | `7e01303be1b71dfc304a2ce54228c70092a3715ccfcce0af5440a710f71ef540` |
| ai_output_breakdown.json | `50d4b0e2de5eddcdaf0715d5d14e3fd8234084a37de98d78b4befbbb75fb52c0` |
| ai_output_breakout.json | `2f9c2415ed1807ac3ea9555586298803077df17bd0f1a18dd85fae52e8583561` |
| ai_output_cc.json | `44c87476f0d3f3f8f9f726dcd77807ad0bfeb1a842c57d802156c9cd1883f028` |
| ai_output_collar.json | `2572e1ddcdba5f819585671822a3e4b65bccc5a5689b73533699d1be2d060a5d` |
| ai_output_csp_wheel.json | `cfac86ca2ec0644ce318cc9a448e49548bf801d36946a1b1baa62dcfaa51a9c9` |
| ai_output_dividend.json | `4f30a8b7f6fc470ca169e39102489e094a5e9f429cb9802fdab83460f1fbfd85` |
| ai_output_fading_short.json | `651d17f2dd4872afc544fab0f55ecd0355d1cac7e5518c9e1ffb3d4510dc8a62` |
| ai_output_ko.json | `c943febb1e75b8f1e809223b565d6a05000f355ab478bece91aa8f6a4bb874f0` |
| ai_output_meanrev.json | `ecbc55db927af996c037c3d2ff43e24c33a5c5cb2ba9ecd4e4f932037edc5476` |
| ai_output_momentum.json | `953cc7affc6fbb245ba19e4384d364120edbbe3ff165c790528d2c1e4d980df1` |
| ai_output_swing.json | `8ac50db7d5be22c04825b05c270593317edf8e01b647c38edf683f8c2b359857` |
| ai_output_value.json | `7b8bfd98d4b95c46fe32196fcfd5eb675f271a356a94c2ace78d9bd657c91d4a` |
| ai_output_vcp.json | `a6f784c8cbdc6e17501445c9a71720264cde9ca48a2c27e8dae33813d673d671` |
| ai_output_weekly_income.json | `11b82ce3bc30a76b40760bf5b7b0c0ea6f0cbfe8713fa2000e7e806c029c1ef5` |
| internal_ai_budget_2026-12-02.json | `b406533901296a64a938935a95866e4d2c0dc33256bec315084d3bc3a95ec645` |
| public_digest_latest.json | `39549d1d3c7630ed9cd93f4216a121b946cd0b39cf8fe3215ac21ba48b9427c4` |
| public_marketstate_latest.json | `f28ce6207444570f5678acd9dd672a4420dc9927aa118eb45cd73416967d0b50` |

## 4. Offene Punkte

1. **04.12. früh:** regulären Lauf prüfen — Digest 15/15, Dividend wieder mit aktuellem Text („dividend (Batch)“ im Log), kein Schlüsselfehler.
2. **Bis zur Umsetzung von №85:** Verspätete zeitgesteuerte Läufe während der US-Sitzung sind weiter möglich; bei einem Lauf zwischen 14:30 und 21:00 UTC sofort prüfen.
3. **№85 umsetzen** (eigener Review): Session-Schranke, Klärung des Cloudflare-Auslösers, Batch-Protokoll, Korrektur-Archiv.
4. **Merge №82:** eigene Merge-Prüfung und Freigabe Axel (Reihenfolge und Ein-Änderung-je-Nacht siehe Übergabe 02.12., Nachtrag P4).
5. **Nach Runde 2:** №83, №84 und die übrigen Backlog-Punkte aus der Übergabe 02.12.
6. **Lokale Testserien:** bei Bedarf eigener Schlüssel mit Workspace „Default“ (Schlüssel mit Bereich „Organization“ scheitern ohne `anthropic-workspace-id`).
7. **Samstag 05.12., 12:00 Uhr:** Prüfung des TR-Backups (unverändert).

## 5. Fehler und Korrekturen

- **Erster Wrangler-Export leer (Claude):** Befehl ohne vorherige Prüfung der Wrangler-Anmeldung ausgegeben; wiederholt nach `wrangler login`, mit Leerprüfung im Befehl.
- **Laufnummer in einer Reviewer-Notiz:** Dividend-Text stammt aus Lauf `46932714696`, nicht aus `47033825674`; in SUITE №85 korrekt.
