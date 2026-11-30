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

# UIQ — Übergabeprotokoll 30.11.2026 → 01.12.2026

**Datum:** 30.11.2026 (Montag), Session ca. 01:38–02:10 Uhr MEZ
**Status:** Keine Änderung an Produktionscode, Workflows, Worker, KV, Scores, Registry oder Gates; Freeze unverändert. Keine Einsicht in Track-Record-Ergebnisse ab 09.11.2026. Keine neuen Backtests. Einzige Repo-Änderung außerhalb dieses Protokolls: Commit `e1af744` auf dem isolierten Branch `regime-test/h19-financial-dynamics-entwurf` (Präregistrierungsentwurf H19, geparkt, kein Merge, kein PR).
**Zweck:** Festhalten der Prüfung externer GitHub-/PyPI-Projekte zu Marketstate-Analyse und Optionsvolatilität, des geparkten Entwurfs H19 und zweier methodischer Befunde zur zeitlichen Integrität der eigenen HMM-Skripte in `regime-test`.

> Quellenhinweis: Repo-Stände aus frischen Klonen bzw. `git ls-remote` vom 30.11.2026, ca. 02:05 Uhr. Fremdprojekte wurden geklont bzw. als Wheel von PyPI geladen und nur gelesen, nicht ausgeführt. PyPI-Angaben abgerufen am 30.11.2026. Externe Übersichten stammen aus Recherchen eines anderen KI-Assistenten, von Axel als Text übermittelt.

## 1. Stand der Repos und Dateien

| Repo | Stand `main` | Änderungen dieser Session |
|---|---|---|
| `ahsub/regime-test` | `8477f04` (unverändert) | `e1af744` auf neuem Branch `h19-financial-dynamics-entwurf` (von `main` abgezweigt): eine neue Datei. Alle anderen Branches unverändert |
| `ahsub/UIQ-Suite` | `7cc99a8` (28.11.) | nur dieses Protokoll |
| `ahsub/uiq-devtools`, `ahsub/ko-aggregator` | nicht berührt | keine |

| Datei | SHA-256 | Ablage |
|---|---|---|
| `H19_financial_dynamics_benchmark_ENTWURF.md` (Rev. H19.0) | `75a8a8297fd4acd77c1b09b8d53fc8475e4f48be6e6996865746148a1dcdb664` | `regime-test/docs/preregistration/` auf Branch `h19-financial-dynamics-entwurf` (`e1af744`) |
| `financial_dynamics-1.0.0-py3-none-any.whl` (PyPI, nicht im Repo) | `0cdab69657bf0661489495a429babb7586fcd187e0bbd8d2c8fade08b5b170df` | im H19-Entwurf festgehalten |

**Schreibrechte:** Axel hat Claude am 30.11.2026 vollen Lese- und Schreibzugriff auf `regime-test` erteilt (bisher lud Axel dort selbst hoch, vgl. Protokoll 28.11. Abschnitt 3) und den Commit dieses Protokolls in `UIQ-Suite` ausdrücklich angewiesen.

## 2. Ergebnisse

1. **Externe Übersicht 1 (zwei Python-Projekte):**
   - `financial-dynamics` 1.0.0 (PyPI, MIT, ein Release vom 12.05.2026, ein Maintainer, keine Provenienz-Attestierung). Kursbasierte Pipeline: 5 Merkmale aus OHLCV, Zuordnung zu fest vorgegebenen Regime-Zentroiden (Softmax), Dirichlet-Übergangsmatrix, Hysterese/Persistenz, Risk-Off-Bestätigung. Die README-Angabe „80,6 % Genauigkeit“ nennt weder Datensatz noch Labels.
   - `volatility-trading` (PyPI): aktuell 0.7.0 vom 16.03.2026, nicht 0.5.0 wie in der Übersicht; Alpha-Status, Python ≥ 3.12; Hauptdatenquelle ORATS (kostenpflichtig).
   - Fehler in der Übersicht: Versionsnummer; `cd volatility_trading` statt `volatility-trading` nach `git clone`; Beispielcode gibt als „Konfidenz“ stets `post_prob_CALM_TREND` aus, unabhängig vom erkannten Regime.
   - Einordnung: `financial-dynamics` als Benchmark-Kandidat für Phase 4 (→ H19); `volatility-trading` nur als Architektur-Referenz (Trennung Strategie/Signal/Margin-Modell), vorgemerkt wie Amber/OpenTraderWorld bis zur Klärung der Datenquelle für Optionshistorien.
2. **H19 – Präregistrierungsentwurf (geparkt):** Fragestellung: Liefert P_stress = `post_prob_RISK_OFF` + `post_prob_VOLATILE_TREND` (Standardkonfiguration, nur SPY-Tagesdaten) inkrementellen Prognosewert für künftige Volatilität über den Phase-4-VIX-Benchmark hinaus? Gegenprobe: Mehrwert von `classify_regime_v2()` gegenüber dieser Kursregime-Pipeline. Zielgröße, Fenster und Tests sind Platzhalter bis zur Phase-4-Präregistrierung.
   Befunde der Quellcode-Sichtung (Wheel 1.0.0, im Entwurf Abschnitt 3): Indikatoren rückwärtsgerichtet, Betrieb balkenweise; Zentroide von Hand gesetzt, nicht angepasst (Herkunft unbekannt → Evaluation, keine unabhängige Validierung); Trendmerkmal ohne Richtung (Betrag der Steigung); Normalisierung relativ zum letzten Jahr (z-Score über 252 Tage + Sigmoid), Einschwingphase 313 Handelstage; Übergangsmatrix bewegt sich kaum vom Prior weg, daher `forecast()` ausgeschlossen; Merkmale überwiegend volatilitätsgetrieben.
3. **Externe Übersicht 2 (drei Regime-Repos), alle nicht übernommen:**

   | Repository | Befund | Entscheidung |
   |---|---|---|
   | `shprite21/Regime-Aware-Systematic-Equities-Trading-Platform` | keine Lizenzdatei; Volatilitäts- und Breitenregime per `fit_predict` auf der gesamten Stichprobe (`scripts/run_research.py`); Walk-Forward nur für eine Momentum-Strategie | nicht übernehmen |
   | `0x596173736972/MarketRegimeTrader` | MIT, letzter Commit 27.05.2025; Walk-Forward vorhanden, aber Viterbi (`predict`) und `predict_proba` über das ganze Testfenster; Strategieerzeugung per genetischer Programmierung (Mehrfachtest-Risiko) | nicht übernehmen |
   | `zanisimone/market_regime_detector` | keine Lizenzdatei; Training/Vorhersage getrennt, rollierende z-Scores, Gewichte mit `shift(1)`; aber Viterbi über den ganzen Out-of-Sample-Block und keine Neuzuordnung der Zustände nach Retraining bei festen Risk-On/Off-Nummern | nicht übernehmen; höchstens methodischer Vergleich |

4. **Selbstprüfung der eigenen HMM-Skripte in `regime-test` (`main` @ `8477f04`):**
   - Korrekt: In `rolling_hmm.py` und `rolling_hmm_enhanced.py` Viterbi über ein rückwärtsgerichtetes 120-Tage-Fenster, verwendet wird nur `hidden_states[-1]`; Training endet vor Tag i (`df.iloc[:end_idx]`); Positionen mit `shift(1)`.
   - **Befund A – Standardisierung über die gesamte Stichprobe:** `rolling_hmm_enhanced.py` Z. 87–94 (Mittelwert/Standardabweichung über den ganzen Datensatz).
   - **Befund B – keine Zustandszuordnung nach Retraining:** Neutraining alle 63 Tage, Positionen über feste Zustandsnummern (`position_map = {0: 0.0, 1: 0.5, 2: 1.0}` in `rolling_hmm*.py`; `state == 2` = Bull in `ensemble_3step.py`). Befund B besteht unabhängig von Befund A.
   - **Folge:** `ensemble_3step.py` liest `rolling_hmm_enhanced_labels.csv`. Die Ensemble-Werte in `docs/08_STRATEGY_COMPARISON.md` (u. a. Max. Drawdown −16,32 % gegenüber −20,29 %, Tradeanzahl) sind methodisch eingeschränkte Exploration: kein Leistungsnachweis, keine Grundlage für Produkt- oder Integrationsentscheidungen.
5. **Herkunft der Baseline-Schwellen:** `classify_regime_v2()` verwendet 0,98 / 1,05 / VIX 25 (`compare_approaches_final_v2.py`). Das Raster in `optimize_classify_regime.py` (77.760 Kombinationen, `data/results/classify_regime_optimization_results.csv`) hat als bestes Ergebnis 0,94 / 1,02 / 25 (Sharpe 0,84). Die Baseline stammt also nicht aus diesem Raster. Ob die Schwellen ursprünglich an Daten kalibriert wurden, die sich mit 2011–2026 überschneiden, ist aus dem Repo nicht feststellbar.

## 3. Entscheidungslage

- **H19 isoliert (Axel, 30.11.):** Branch `h19-financial-dynamics-entwurf` bleibt von `main` getrennt; kein Merge, zunächst kein PR; Commit `e1af744` unverändert konservieren. Keine nachträglichen Änderungen an Hypothese, Schwellen oder Auswertungsregeln aufgrund bekannter Ergebnisse. Das spätere Auffüllen der Platzhalter aus Phase 4 ist zulässig, solange keine Daten des Evaluationsfensters gesichtet wurden, und wird als eigene Revision (H19.1 …) mit Begründung geführt.
- **Keine Vermischung mit №75 (Alpha-Discovery-Framework):** H19 ist eine eigenständige Benchmark-/Prognosefrage, kein Alpha-Kandidat. Eine Übernahme in №75 wäre erst nach positivem Ergebnis und nur über eine neue Hypothese möglich.
- **Reihenfolge:** H5/H6 abschließen → H18 einfrieren → Phase-4-Präregistrierung → unabhängiges Review von H19 gegen die endgültige Methodik → erst dann Entscheidung über Freigabe und PR.
- **Ensemble:** Ergebnisse methodisch zurückgestuft (Abschnitt 2 Nr. 4). Baseline `classify_regime_v2()` bleibt unverändert.
- **Baseline-Klassifikation:** Implementierung = bestehende Baseline; Optimierungsherkunft = nicht aus dem 77.760er-Raster; historische Kalibrierungsunabhängigkeit = ungeklärt; Interpretation = Evaluation, keine gesicherte unabhängige Validierung.
- **DSR/Selektionskontext:** Die 77.760 Varianten gehören nur dann in den DSR-Auswahlkontext, wenn eine daraus optimierte Variante tatsächlich ausgewählt wird; der unveränderten Baseline werden sie nicht automatisch angerechnet. Der gemeinsame Zähler n_trials = 42 bildet den vollständigen historischen Selektionskontext möglicherweise nicht ab; bei einer späteren DSR-Auswertung rekonstruieren.
- **Kein zusätzlicher Scope:** keine Codeänderung, kein neuer Backtest, keine neuen Hypothesen außer dem geparkten H19-Entwurf, keine Änderung an `main` von `regime-test`.

## 4. Nächste Schritte

1. Unverändert: H5/H6 abschließen, H18 einfrieren, Phase-4-Präregistrierung erstellen.
2. Nächste reguläre Doku-Runde in `UIQ-Suite/SUITE.md`: allgemeine methodische Vorgabe **Temporal Integrity** aufnehmen (Wortlaut Axel, 30.11.2026): „Jede historische Modellentscheidung muss ausschließlich Informationen, Transformationen, Parameter und Klassifikationen verwenden, die zum jeweiligen Entscheidungszeitpunkt verfügbar waren. Dies gilt für Training, Skalierung, Imputation, Feature-Selektion, Dekodierung und Zustandszuordnung.“
3. Nächste Überarbeitung von `regime-test/docs/literatur/README.md`:
   - die drei Repos aus Abschnitt 2 Nr. 3 unter „Geprüft und nicht aufgenommen“;
   - bei K10 die Prüfanforderung auf vier Ebenen (Training/Parameter, Feature-Transformation/Standardisierung, Zustandsdekodierung mit Unterscheidung filtered / smoothed / Viterbi, Zuordnung und Stabilität der Zustandslabels über Retraining-Zyklen) sowie die Befunde A und B.
4. Bei der nächsten Bearbeitung von `docs/08_STRATEGY_COMPARISON.md`: methodischer Vorbehalt zu den Ensemble-Werten.
5. Korrektur von Befund A und B erst, wenn das Ensemble wieder als Vergleichsmodell benötigt wird, spätestens in Phase 4.

## 5. Offene Punkte

- Herkunft der Baseline-Schwellen 0,98 / 1,05 / 25 (Kalibrierungszeitraum in UIQ) klären.
- Naive Preis-Regime-Baseline (vorgemerkt 18.10.2026) hat noch keine Nummer und keinen Eintrag im Repo; gemeinsame Korrekturregel mit H19 vor dem Freeze festlegen (H19 Abschnitt 8).
- Literaturangaben im H19-Entwurf sind Suchhinweise und vor dem Freeze gegen die Originale zu prüfen.
- Herkunft der Zentroid- und Fensterwerte von `financial-dynamics` (Autor anfragen oder als unbekannt dokumentieren) → `H19_prior_research.md` vor dem Freeze.
- Offene Punkte aus dem Protokoll vom 28.11.2026 (Ludwig-Backlog №78, Status №64, M3, B3b, Claude-Doc-Titel) unverändert, in dieser Session nicht bearbeitet.

## 6. Fehler und Korrekturen dieser Session

- **Externe Übersicht 1:** falsche Versionsnummer, fehlerhafter `cd`-Pfad und Konfidenz-Fehler im Beispielcode (Abschnitt 2 Nr. 1); gegen PyPI bzw. Quellcode geprüft.
- **Externe Übersicht 2:** stellte die Repos nach Funktionsumfang dar, ohne Lizenz und zeitliche Informationsdisziplin; ihre Einordnung ging von einem unbekannten Projekt aus.
- **Gesamtstatus „keine Commits“:** in einer Zusammenfassung so formuliert; korrigiert auf genau einen Commit (`e1af744`) plus dieses Protokoll.
- **Eigene Skripte:** Befunde A und B betreffen bereits dokumentierte Ergebnisse (08_STRATEGY_COMPARISON) und wurden erst in dieser Session gefunden.

## 7. Verweise

- H19-Entwurf: `regime-test/docs/preregistration/H19_financial_dynamics_benchmark_ENTWURF.md` @ `e1af744` (Branch `h19-financial-dynamics-entwurf`)
- Vorlage für H19: `regime-test/docs/preregistration/H18_vol_skalierung_ENTWURF.md` (`main`)
- Selbstprüfung: `regime-test` @ `8477f04`: `rolling_hmm.py`, `rolling_hmm_enhanced.py` (Z. 87–94), `ensemble_3step.py`, `optimize_classify_regime.py`, `compare_approaches_final_v2.py`, `docs/08_STRATEGY_COMPARISON.md`, `docs/literatur/README.md` (K10, n_trials = 42)
- №75 Alpha-Discovery-Framework: `UIQ-Suite/SUITE.md`
- PyPI: https://pypi.org/project/financial-dynamics/ · https://pypi.org/project/volatility-trading/
- Vorheriges Protokoll: `UIQ-Suite/docs/UEBERGABE-2026-11-28.md`
