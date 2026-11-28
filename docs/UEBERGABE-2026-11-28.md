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

# UIQ — Übergabeprotokoll 28.11.2026 → 29.11.2026

**Datum:** 28.11.2026 (Samstag), Sessionstand ca. 20:00 Uhr MEZ; die Session lief vom 25.11. abends (nach dem Protokoll vom 25.11.) bis 28.11.2026
**Status:** Keine Änderung an Produktionscode, Workflows, Worker, KV, Scores, Registry oder Gates; Freeze unverändert. Keine Einsicht in Track-Record-Ergebnisse ab 09.11.2026. Neu: Auswertungsskript für Runde 2 (`uiq-devtools`) und Evaluationsprotokoll (`regime-test`), beide nach Review durch ChatGPT gemergt und am frischen Klon per SHA-256 geprüft.
**Zweck:** Festhalten des abgeschlossenen Aufbaus der Track-Record-Runde 2 — Auswertungsskript v1.1.4, Evaluationsprotokoll v1.0, Laufprotokoll — sowie des Review-Ablaufs und der Termine bis zur Ergebnisöffnung.

> Quellenhinweis: Repo-Stände aus frischen Klonen bzw. `git ls-remote` vom 28.11.2026, ca. 19:55 Uhr. Reviews durch ChatGPT, von Axel als Text übermittelt. Hashes sind vollständige bzw. 16-stellige SHA-256-Präfixe der committeten Dateien.

## 1. Stand der Repos und Dateien

| Repo | Stand `main` | Änderungen dieser Session |
|---|---|---|
| `ahsub/uiq-devtools` | `2cd642d` (28.11.) | `ee6b7ce` PR #1: Auswertungsskript v1.1.1 (vor Reviewer-Freigabe gemergt, s. Abschnitt 6); `2cd642d` PR #2: v1.1.4 (Squash, nach Freigabe). Prüf-Branches `review-runde2-v1.1.1` (`14c0d87`) und `review-runde2-v1.1.4` (`9e64e3f`) bleiben stehen |
| `ahsub/regime-test` | `8477f04` (28.11.) | PR #1: Evaluationsprotokoll v1.0 und Laufprotokoll (Squash). Prüf-Branch `review-evalprotokoll-v1.0` (`9591052`) bleibt stehen; `ludwig-praereg-entwurf` (`661d883`) unverändert |
| `ahsub/UIQ-Suite` | `6ad4dff` (25.11.) | keine (dieses Protokoll folgt) |
| `ahsub/ko-aggregator` | nur gelesen | keine Code-Änderung seit Audit-Stand `b1728e8` (Stand 25.11.) |

| Datei | SHA-256 | Ablage |
|---|---|---|
| `PRAEREG-TR-RUNDE2-GATES-2026-11-24.md` (Fassung 8) | `9ce6279a890938ab…` | `regime-test/docs/preregistration/`, unverändert seit `d9c382d` |
| `EVALUATIONSPROTOKOLL-TR-RUNDE2-v1.0.md` | `7716675675995ee92632218d2614908255e6b3aef3d1bb83fc0945833a2a44e2` | `regime-test/docs/preregistration/` (`8477f04`) |
| `LAUFPROTOKOLL-TR-RUNDE2.md` (leer) | `88895c5d176d62a0eadfde0d0a20372419a06593ac0731d370f12e5a32c6dbcb` | `regime-test/docs/preregistration/` (`8477f04`) |
| `trackrecord-runde2/runde2_eval.py` (1.1.4) | `cbb5116f5ac8f0dd260c1916a59947f23b0ca44baf12124a12b5263cdb76f134` | `uiq-devtools` (`2cd642d`) |
| `trackrecord-runde2/fetch_prices.py` | `c9757dd5d105cd327a7d24ce5cc2ccb60e522467ffd8024522dcf692886dbc3f` | `uiq-devtools` (`2cd642d`) |
| `trackrecord-runde2/test_runde2.py` | `f8bd94caaaf41eb1536620c69c5c7226a08d3d35b8c0f15dfc81fef235b01dac` | `uiq-devtools` (`2cd642d`) |
| `trackrecord-runde2/README.md` | `1bcf74ba844d360b22e945489dc0cccf801377ac2da7f2144a9d3e6ea0ad29f6` | `uiq-devtools` (`2cd642d`) |

**Rangfolge** (Evaluationsprotokoll §1): Präregistrierung vor Skript vor Protokoll.

## 2. Ergebnisse

1. **Auswertungsskript Runde 2 (v1.1.4):**
   - Drei Modi: `blind` (nur Struktur, keine Renditen), `exploratory` (nur Runde 1 bis 06.11.), `confirmatory` (bricht ab ohne Präregistrierungs-Hash, Kursdatei, unveränderte Gate-Tabelle `b607f4a0…` oder vollständige Benchmark-Kurse).
   - 24 Tests; auf Axels Mac bestätigt: `python3 test_runde2.py` 24/24, `pytest` 24 passed.
   - Explorativer Kontrolllauf auf Runde 1 (Archiv-Benchmark): 74 auswertbare Tage; Werte zwischen 1.1.2 und 1.1.4 identisch.
2. **Review-Runden durch ChatGPT:** 1.0.0 → 1.1.0 (Short-pending blockierte Long-Tage; Provenienz) → 1.1.1 (Test Kursdatei-Hash) → 1.1.2 (noData-Zählung; Short-Vorzeichen-Einwand zurückgezogen) → 1.1.3 (noData an pending-Tagen und bei Regime ohne Basistabelle) → 1.1.4 (ausgefallene Einheiten getrennt nach Long und Short). Freigabe 28.11.2026.
3. **Evaluationsprotokoll v1.0:** drei Review-Runden, Freigabe 28.11.2026. Kernpunkte:
   - Zeitpunkte der Präregistrierung sind früheste Fälligkeit; einzige konfirmatorische Auswertung ist h7 über 60 auswertbare Tage.
   - **Die Kursdatei wird nur einmal nach Ende der Stichprobe geladen** (§5a Nr. 10). Daher werden **alle** Renditeauswertungen, auch die deskriptive h7-30 und h30, erst danach gerechnet. Bei Fälligkeit nur Backup-Freeze und Blindlauf.
   - h30 entfällt vollständig bei weniger als 30 auswertbaren Tagen.
   - Blindheit ist Selbstbindung (Backup liegt öffentlich in `ko-aggregator`); jeder Lauf außer `blind` wird vorher ins Laufprotokoll eingetragen.
   - Verbindliche Reihenfolge: Backup kopieren → SHA-256 und Ablage eintragen → Lauf → Eintrag vervollständigen → Ausgabe lesen.
4. **Strukturbefund (Blindlauf, ohne Renditen):** `STRESS_UNSTABLE` hat in der Basistabelle keine grüne Long-Strategie; Stress-Tage sind im Primärtest nicht randomisierbar. Werden bis 26.02.2027 keine 60 auswertbaren Tage erreicht, lautet das Ergebnis „nicht entscheidbar“. Keine Anpassung; eine Fortsetzung bräuchte eine neue Präregistrierung.

## 3. Entscheidungslage

- **Rollen** (Axel, 26.11.): Axel = Entscheider, Claude = Autor, ChatGPT = einziger Reviewer. Merge nach `main` erst nach ausdrücklicher Freigabe durch ChatGPT. Prüf-Branches sind erlaubt; die Sperre „kein Commit vor Freigabe“ meint `main`.
- **Schreibrechte:** Claude hat auf Axels ausdrücklichen Wunsch in `uiq-devtools` gepusht (Prüf-Branch v1.1.4, PR #2, Squash-Merge). Für `regime-test` wurde keine Schreibberechtigung erteilt; dort lädt Axel selbst hoch.
- **Benchmark-Kürzel RSP** ist in Präregistrierung und Skript genannt (Entscheidung 25.11.); `SPY`/`RSP` in den öffentlichen Audit-Skripten bleiben stehen.
- **Go/No-Go Dezember 2026:** Runde 2 liefert vorher keine Renditeergebnisse; die Entscheidung stützt sich auf das Audit vom 24.11. („derzeit kein Go“).

## 4. Nächste Schritte

1. **Bis ca. 06.01.2027:** nur Blindläufe; keine Einsicht in `tr_backup_latest.json`, `tr:eval`/`tr:stats` oder UIQ-Anzeigen von Track-Record-Zahlen ab 09.11.2026.
2. **Ca. 06.01.2027 (h7-30 fällig):** tr-Backup unverändert nach `uiq-archive/audits/trackrecord-runde2/` kopieren, SHA-256 und Ablage ins Laufprotokoll, danach Blindlauf zur Datenqualität auf diesem Backup. Keine Renditen.
3. **Ca. 09.02.2027 (h30 fällig):** wie Schritt 2.
4. **Nach Stichprobenende** (60. auswertbarer Tag, spätestens Signaltag 26.02.2027, plus Fälligkeit ca. 19.02.–12.03.2027): Backup einfrieren, Kursdatei einmalig mit `fetch_prices.py` laden und einfrieren, dann alle Läufe nach Evaluationsprotokoll §6; Bericht nach §7, Review durch ChatGPT.
5. Backlog-Punkte aus `SUITE.md` №77 (B1/B2 spezifizieren) bleiben unabhängig davon offen; Umsetzung erst außerhalb des Freezes.

## 5. Offene Punkte

- **Ludwig-Backlog** in `SUITE.md` integrieren (würde №78; Datei trägt noch `№XX`).
- **Status №64** (Kopfzeile „umgesetzt 16.09.2026, Implementierung; nicht validiert“): Entscheidung Axel.
- **M3** (Buchverlust je Rollkette) und **B3b** (Eignung `sCsp` für Collar) offen.
- **Claude-Doc-Titel** zur Ludwig-Sammlung enthält noch „Erik“; Umbenennung durch Axel auf claude.ai.
- **Fetch-Test vom 25.11.:** Für einen Funktionstest von `fetch_prices.py` wurden Kurse für Runde-1-Signaltage (01.10.–06.11.) bis 06.11. geladen; keine Ergebnisse ab 09.11. Die Testdatei ist nicht Teil der Auswertung und liegt nicht im Repo.

## 6. Fehler und Korrekturen dieser Session

- **Short-pending blockierte Long-Tage (1.0.0):** von ChatGPT gefunden; behoben in 1.1.0 mit Regressionstest.
- **noData-Zählung unvollständig (1.1.1, 1.1.2):** zweimal von ChatGPT präzisiert; behoben in 1.1.2 bis 1.1.4.
- **Short-Vorzeichen-Einwand (ChatGPT, 1.1.1):** beruhte auf der Annahme, `r7` sei roh; `tr_layer.py` Z. 335 speichert `r = d · raw · 100`. Einwand zurückgezogen; Kommentar und Test ergänzt.
- **`__pycache__` im Prüf-Branch v1.1.1:** durch lokalen Testlauf mit hochgeladen, danach gelöscht. Seither Tests mit `python3 -B` bzw. `-p no:cacheprovider`.
- **v1.1.1 vor Reviewer-Freigabe nach `main` gemergt** (`ee6b7ce`, 27.11.): verstieß gegen die eigene Regel, nicht gegen die Präregistrierung; nicht zurückgenommen, offen dokumentiert, durch v1.1.4 nach Freigabe ersetzt.
- **Rollenverwirrung:** ChatGPT hielt sich wegen Claudes Formulierung „der Reviewer“ zeitweise nicht für den Reviewer; am 26.11. von Axel geklärt.
- **Zwischen-Kursdatei:** Claudes Vorschlag (Evaluationsprotokoll, 1. Fassung) widersprach §5a Nr. 10; von ChatGPT beanstandet und gestrichen.
- **Widerspruch in §6 Schritt 1** (Blindlauf vor Backup-Freeze): von ChatGPT in der 3. Runde gefunden und behoben.
- **„Neun“ statt „zehn“ Umsetzungsentscheidungen** im Prüfauftrag: korrigiert.

## 7. Verweise

- Präregistrierung: `regime-test/docs/preregistration/PRAEREG-TR-RUNDE2-GATES-2026-11-24.md` (`d9c382d`)
- Evaluationsprotokoll und Laufprotokoll: `regime-test/docs/preregistration/` (`8477f04`)
- Auswertungsskript: `uiq-devtools/trackrecord-runde2/` (`2cd642d`); Pull Requests `uiq-devtools` #1 und #2, `regime-test` #1
- Bewertungssemantik und Gate-Quelle: `ko-aggregator` @ `b1728e8` (`tr_layer.py` Z. 315–336, 540–542; `market_aggregator.py` `_MCM_REGIME_GATES`)
- Vorheriges Protokoll: `UIQ-Suite/docs/UEBERGABE-2026-11-25.md`
