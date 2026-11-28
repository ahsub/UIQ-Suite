# UIQ — Fortschrittsbericht 03.10.–28.11.2026

**Datum:** 28.11.2026
**Status:** Stand 28.11.2026, Autor Claude, Angaben zu Regulatorik und Öffentlichkeit von Axel
**Zweck:** Rückblick auf acht Wochen UIQ-Optimierung: Fortschritte, neue Schwierigkeiten, Kostenhebel, Strategiebedarf, nächste Punkte
**Arbeitsfassung:** Claude Doc https://claude.ai/artifact/TqJuwKBigVFmb6EDeeSEXS

## Kurzfazit

Die acht Wochen waren eine Phase der Diagnose, Messung und Absicherung, nicht der Funktionserweiterung; der Freeze galt fast durchgehend. UIQ ist heute deutlich besser vermessen und günstiger im Betrieb, aber die Belege für einen Nutzen der Empfehlungen fehlen: Go-Kriterium 2 ist seit 26.09. nicht bestanden, Go-Kriterium 5 laut Track-Record-Audit vom 24.11. nicht erfüllt.

Axels Einschätzung (28.11.): Die Performance von UIQ ist derzeit noch nicht gut genug, um damit an die Öffentlichkeit zu gehen. Für die Go/No-Go-Entscheidung im Dezember sprechen die Belege für „kein Go“ bzw. eine Verlängerung der Entwicklungs- und Messphase.

## Was besser geworden ist

Am wichtigsten: Fehlerquellen sind jetzt gemessen statt vermutet, und die nächste Erfolgsmessung ist vorab festgelegt.

| Bereich | Stand | Beleg |
| --- | --- | --- |
| Datenintegrität (D26) | Ursache belegt: Yahoo liefert vor Tagesschluss eine Zeile mit Volumen, aber ohne Kurs. Seit Aggregator v5.48.0 meldet jeder Lauf das in `meta.data_integrity`. | Übergabe 06.10., 07.10. |
| Zeitpunkt der US-Schlusskurse | gemessen: mindestens 46 von 47 Messtickern vollständig bis ca. 01:40 UTC | `DATENREIFE-UND-QUELLENVERGLEICH.md` |
| Earnings-Status | unbekannter Termin ≠ „keine Earnings“ (`earnings_state`, Generator v1.30 / Aggregator v5.47.0) | Übergabe 02.10. |
| Ranglisten | Gleichstände als Spitzengruppe statt künstlicher Top 3 (`tie_group`) | Übergabe 02.10. |
| Kosten | Normalbetrieb ca. 41 USD/Monat (Sept. ca. 86 USD); Public Digest seit 24.11. über Batch-API, ca. −50 % je Lauf | Kostenanalyse 16.11., Lauf 397 |
| Track-Record-Audit | Stress-Audit vom 24.11. unabhängig reviewed (durch ChatGPT als Reviewer), mit Nachtrag vom 25.11. | `AUDIT-TRACKRECORD-STRESS-2026-11-24.md` |
| Erfolgsmessung Runde 2 | Präregistrierung (Fassung 8), Auswertungsskript v1.1.4 und Evaluationsprotokoll v1.0 eingefroren | `regime-test` `d9c382d`, `8477f04`; `uiq-devtools` `2cd642d` |
| Survivorship | Go-Kriterium 2 nicht betroffen; keine Neuberechnung nötig | `AUDIT-GO-K2-SURVIVORSHIP-2026-11-23.md` |
| Quellenregeln | Eckert und Ludwig als prüfbare Hypothesen (H-DIV-1–4, H-FIN-1–13) statt Bauchregeln | Backlog-Dokumente in `UIQ-Suite/docs` |

Präregistrierung und eingefrorenes Skript verhindern eine nachträgliche Methodenanpassung nicht technisch, sie machen sie aber als Abweichung erkennbar und dokumentationspflichtig.

## Neue Schwierigkeiten

Der schwerste Befund: Die Datenbasis war in einem Teil der Nachtläufe falsch, und die Gates zeigen bisher keinen Nutzen.

- **D26/D27 nicht repariert:** Nachtläufe trugen teils Vortagskurse unter dem Datum des Folgetags; betroffen waren 12 von 50 Track-Record-Tagen, und ein Public Digest (Label 02.10.) beruhte auf diesen Werten. Reparatur (Variante C) und Zeit-Gate sind vorgemerkt, nicht umgesetzt.
- **Spät erkannter Stress:** erstes POST_PANIC am 16.10., erstes STRESS am 05.11., 22 Handelstage nach dem Hoch vom 06.10.; einen PANIC-Zustand gibt es nicht, MCM-HMM ist inaktiv (`hmm_state` leer in 233 von 233 Snapshots).
- **Gates ohne belegten Nutzen:** „nur grün“ lag vor und nach dem 26.10. unter „alle“ (h7: −0,19 bzw. −0,37 Pp); nur beschreibender Selektionsvergleich, keine Wirkungsanalyse.
- **Gates nicht rekonstruierbar (B1):** Die tatsächlich angewandten Gates werden nirgends gespeichert; jeder Tag ohne Protokoll ist verloren.
- **Optionen ohne echte P&L (B4):** Der Options-Track-Record misst nur den Basiswert; Weekly, Collar und CSP sind dieselbe Liste (B3a).
- **Runde 2 strukturell gefährdet:** In `STRESS_UNSTABLE` gibt es keine freigegebene Long-Strategie; Stress-Tage sind im Primärtest nicht randomisierbar. Hält der Stress an, lautet das Ergebnis „nicht entscheidbar“.
- **Weitere offene Punkte:** Herkunft der Regime-Schwellen (0,98 / 1,05 / VIX 25) undokumentiert; UIQ-„PCR“ ist ein VIX-Proxy; `homeMarket` ordnet `.MC`/`.BR` als US ein; alte Git-Historie mit `ki_eic` öffentlich (№73); Blindheit der Runde 2 ist nur Selbstbindung, weil das Backup öffentlich liegt.

## Kosten

Die Anthropic-API-Kosten sanken von ca. 86 USD (September, Entwicklungsphase) auf ca. 41 USD im Normalbetrieb; mit dem Batch-Digest sind rechnerisch ca. 25–28 USD im Monat zu erwarten. Infrastruktur (GitHub Actions, Cloudflare Free, Gratis-Datenquellen) kostet nichts.

**Batch-API für den Public Digest — belegt:**

- Offline-Test 18.11.: 15 von 15 Strategien erfolgreich, berechnet 0,74 USD.
- Erster Produktivlauf 24.11. (Lauf 397): 14 von 14 korrekt zugeordnet, 2:31 Minuten, ca. 0,68 statt 1,36 USD (−50 %).
- Offen: Fünf-Nächte-Bilanz und Abgleich mit der Anthropic-Console. Die Differenz von 0,30 USD wird plausibel als Enrichment-Lauf (ca. 0,31 USD) erklärt; eine Buchungsbestätigung fehlt.

**Offene Hebel:**

| Hebel | Wirkung (Rechnung, keine Messung) | Status |
| --- | --- | --- |
| Haiku 5.5 für das Aggregator-Enrichment | ca. −8 bis −9 USD/Monat | beschlossen; Archiv-Vorprüfung erledigt, Schattentest nicht ausgeführt |
| So/Mo-Läufe ohne KI | ca. −3 USD/Monat | zurückgestellt; diese Läufe liefern die einzigen vollständigen US- und Non-US-Snapshots |
| Sonnet 5.5 statt 4.6 im Digest | ca. −5 USD/Monat | lohnt kaum; bräuchte eine Neuprüfung aller Guardrails |
| Batch für das Enrichment | nach Haiku nur noch Cent-Beträge | nicht verfolgt |

Zielgröße nach Haiku: ca. 16–17 USD im Monat. Später kommen Datenkosten hinzu (z. B. ein Sharadar-Testmonat für Einzeltitel-Backtests mit Delisting-Renditen); Lizenzprüfung erst nach dem Go/No-Go.

## Strategien mit Optimierungsbedarf

Die Trendstrategien und die Gate-Auswahl sind die größten Baustellen; jede Änderung läuft erst über eine Präregistrierung.

| Bereich | Befund | Nächster Prüfschritt |
| --- | --- | --- |
| Trendstrategien in ruhigen Märkten | Minervini, Swing, KO-Long in BULL_QUIET über 30 Tage ca. −1,7 bis −1,9 Pp hinter dem gleichgewichteten Index; Mean Reversion, Fading Short, CSP (Basiswert) vorn | Hypothese B8, erst nach Runde 2 |
| Gate-Tabelle | keine Long-Freigabe in STRESS; „grün“ schlägt „alle“ bisher nicht | Runde 2: Auswahl besser als Zufall? |
| ATM/NA-Optionen | Score weicht vom Buch ab: RSI-Niveau statt Richtung, kein MACD, Qualität (UAQ) nicht eingebunden, Bonus für hohe historische Volatilität, Gewinnmitnahme 50 statt 70 % in der ersten Laufzeithälfte | H-FIN-7, H-FIN-9, H-FIN-10 |
| Collar | nutzt denselben Score wie CSP | offene Fachfrage B3b |
| Options-Ranglisten | gesättigt, viele Gleichstände bei Score 100 | Kalibrierung erst nach Messregeln (M1–M6) |
| Regime | Frühwarnung zu langsam | Phase 4 (Prognose statt Timing, Benchmark VIX); geparkt H5, H6, H18 |
| Neue Quellen | Börsenampel/Konsens (Ludwig), Dividendenregeln (Eckert) | nur über Präregistrierung |

## Regulatorik und Öffentlichkeit

Seit der Antwort von Herrn Röder (Deutsche Bundesbank) vom 06.10.2026 hat es keine weiteren Kontakte mit der Bundesbank gegeben; einen neuen Stand der BaFin-Voranfrage gibt es nicht.

Eine Beta- oder öffentliche Freigabe steht derzeit nicht an: Nach Axels Einschätzung ist die Performance von UIQ noch nicht gut genug für die Öffentlichkeit. Das deckt sich mit dem Stand der Go-Kriterien.

## Wichtigste nächste Punkte

Vorrang haben Datenintegrität, belastbare Erfolgsmessung und eine ehrliche Go/No-Go-Entscheidung, nicht neue Strategien.

1. **Go/No-Go im Dezember 2026 vorbereiten:** Entscheidungsvorlage mit dem Stand der Go-Kriterien (K2 nicht bestanden, K5 nicht erfüllt) und Axels Einschätzung zur Öffentlichkeit; voraussichtlich „kein Go“ bzw. Verlängerung.
2. **Datenintegrität reparieren**, sobald der Freeze es erlaubt: D26 (Variante C) plus Zeit-Gate; B1/B2 spezifizieren (angewandte Gates inkl. MCM-Faktoren und Datenstand je Ticker speichern).
3. **Kosten:** Fünf-Nächte-Bilanz des Batch-Digests mit Console-Abgleich abschließen, danach Haiku-Schattentest für das Enrichment.
4. **Runde 2 laufen lassen:** ca. 06.01.2027 Backup einfrieren und Blindlauf; Renditen erst nach Stichprobenende (frühestens Ende Februar bis Mitte März 2027).
5. **Danach Strategieforschung**, jeweils präregistriert: Trendstrategien in BULL_QUIET, Optionshypothesen, Regime-Phase 4.

## Quellen

- Übergabeprotokolle `UIQ-Suite/docs/UEBERGABE-2026-10-01` bis `-10-07`, `-10-17`, `-11-23`, `-11-25`, `-11-28` ([Repo](https://github.com/ahsub/UIQ-Suite/tree/main/docs))
- `SUITE.md` Fortschreibungshistorie 4.38–4.46
- `KOSTENANALYSE-API-2026-11-16.md`; Chat „UIQ-C2 Kostenanalyse“ (Batch-Test 18.11., Lauf 397 am 24.11.)
- `AUDIT-TRACKRECORD-STRESS-2026-11-24.md` und Nachtrag vom 25.11.; `AUDIT-GO-K2-SURVIVORSHIP-2026-11-23.md`
- `DATENREIFE-UND-QUELLENVERGLEICH.md`
- Präregistrierung und Evaluationsprotokoll Runde 2: [regime-test/docs/preregistration](https://github.com/ahsub/regime-test/tree/main/docs/preregistration); Auswertungsskript: [uiq-devtools/trackrecord-runde2](https://github.com/ahsub/uiq-devtools/tree/main/trackrecord-runde2)
- Angaben Axel vom 28.11.2026 (keine weiteren Bundesbank-Kontakte; Einschätzung zur Öffentlichkeit)
