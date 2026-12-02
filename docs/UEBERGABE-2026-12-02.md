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

# UIQ — Übergabeprotokoll 02.12.2026 → 03.12.2026

**Datum:** 01.12.2026 (Dienstag) bis 02.12.2026 (Mittwoch), Session ca. 21:54–01:10 Uhr MEZ
**Status:** Keine Produktionsänderung. Neue Präregistrierung **H21** (regimegesteuerte Faktorrotation Total-Shareholder-Yield/Momentum) in `regime-test` auf dem Prüf-Branch `h21-faktorrotation-entwurf` bis Rev. H21.6, methodisches Review durch ChatGPT bestanden, **nicht eingefroren, nicht nach `main` gemergt**. Nachweisdokument zu Morningstar-Historie und GEX-Provenienz (Rev. 5), zwei externe Anfragen versandt, tägliche Überwachung auf Antworten eingerichtet. Keine Kurs- oder Renditedaten beschafft oder ausgewertet, keine Regime-Portfolios berechnet, keine Einsicht in Track-Record-Ergebnisse ab 09.11.2026.
**Zweck:** Festhalten von Entstehung, Review-Verlauf und Stand von H21, der Nachweislage zu den Freeze-Voraussetzungen (Morningstar §4.2, GEX §2.3), der versandten Anfragen und der offenen Punkte.

> Quellenhinweis: Repo-Stände aus dem Klon von `ahsub/regime-test` (Prüf-Branch, `git log`) am 02.12.2026, ca. 01:05 Uhr MEZ. Reviews durch ChatGPT, von Axel als Text übermittelt. Indexkennzahlen aus Factsheet/Indexseite Morningstar und MSCI-Factsheets (abgerufen 01./02.12.2026); explorative Rechnungen nur im Chat, nicht im Repo.

## 1. Stand der Repos und Dateien

| Repo | Stand `main` | Änderungen dieser Session |
|---|---|---|
| `ahsub/regime-test` | `2e060b0` (unverändert) | neuer Prüf-Branch `h21-faktorrotation-entwurf`, Stand `9fc21a5`, 11 Commits vor `main`, kein PR, kein Merge |
| `ahsub/UIQ-Suite` | — | nur dieses Protokoll |

Commits auf `h21-faktorrotation-entwurf` (Reihenfolge alt → neu): `f49bfa0` H21.1 · `56ba90e` H21.2 · `3cb18ef` H21.3 · `c29a0d8` H21.4 · `5debe94` H21.5 · `4d736b5` Nachweisstand · `84f9e10` Nachweisstand Rev. 2 · `1ae4e6d` H21.6 · `bc76d24` H21.6-Revisionseintrag, Nachweisstand Rev. 3 · `032a0ee` Rev. 4 (Versandnachweis) · `9fc21a5` Rev. 5.

| Datei | SHA-256 | Ablage |
|---|---|---|
| `H21_faktorrotation_regime_ENTWURF.md` (Rev. H21.6) | `b28a5b7426dba3d05c9afb6631d464440cce9b01335b0e1a2b5c2cbc6a522351` | `regime-test/docs/preregistration/` (`9fc21a5`) |
| `H21_NACHWEISE_STAND_2026-12-02.md` (Rev. 5) | `c24674c3b3cddc60a3fa996c599bab598b7f5998d7d373a7b3c589318139e815` | `regime-test/docs/preregistration/` (`9fc21a5`) |

H21.0 wurde nie committet; H21.1 ist der erste Commit.

## 2. Ergebnisse

1. **Anlass:** WELT-Artikel „31 Prozent statt 13 Prozent“ zum Morningstar US Dividend and Buyback Index (Total-Shareholder-Yield, TSY). Prüfung gegen Factsheet (Stand 31.10.2026): 2026 bis Oktober +36,71 % gegenüber +11,60 % (Morningstar US Market TR); im Live-Zeitraum 2018–2025 lag der Index dagegen zurück (+152,0 % gegenüber +181,1 %, aus Kalenderjahren gerechnet). Auflage 25.09.2017, Werte davor zurückgerechnet.
2. **Explorative Rechnungen im Chat (nur Jahreswerte, kein Repo):** Vergleich mit MSCI World, Mischungen, Dreier-Raster mit Schwellenländern, Faktorindizes (Momentum, Quality, Value, Min Vol). Ergebnis, das die Hypothese motivierte: niedrigste Korrelation der Jahresrenditen von TSY zu Momentum (0,68; MSCI ACWI Momentum als Ersatzreihe). Diese Vorauswahl ist in H21 §4.4 und §7 vollständig offengelegt (85 explorative Konfigurationen).
3. **H21 (Axels Entscheidung 01.12.):** TSY + Momentum als eigene Testregel, gewichtet über `classify_regime_v2()` statt fester Quoten; Small Caps und Schwellenländer als Zusatztests. Kern:
   - H21a (einziger Primärtest): Gewichte je Regime 75/50/25 % Momentum, monatlicher Takt, Stichtag letzter Handelstag des Vormonats, Umsetzung am ersten Handelstag zum jeweiligen Schlusskurs.
   - Vergleich gegen zielgewicht-gematchte statische Kontrolle B; Sensitivität B′ mit realisiert gematchtem Exposure (nie Primärkontrolle).
   - Inferenz: stationärer Bootstrap der realisierten Portfolio-Nettorenditen (L = 21), einseitig, ΔS ≥ 0,10 als Mindestfilter auf Indexebene.
   - H21b (Small Caps) und H21c (Schwellenländer) sekundär, Holm.
4. **Review-Verlauf (ChatGPT):** H21.1 → H21.6 in fünf Runden. Wesentliche Korrekturen: H21a einziger Primärtest; Kontrolle B mathematisch definiert und ehrlich als „zielgewicht-gematcht“ bezeichnet; Bootstrap-Variante A vollständig spezifiziert; Zeitachse EM ohne Look-ahead (Umschichtung je Baustein zum eigenen Schlusskurs; Ebene 1 mit R_(t−2)); Missing-Data-Klassen A/B/C; HAC auf unverkürzter Kalenderachse; NAV-Rekursion; DSR mit drei n_trials-Szenarien als unvollständige Selektionskorrektur; B′-Verfahren deterministisch mit Endpunktprüfung. Urteil zu H21.5: „methodisch bestanden“; H21.6 nur redaktionell (§2.3 Ersatzregel: VIX und VIX3M, q = VIX3M/VIX).
5. **Nachweisstand (Rev. 5):**
   - Morningstar §4.2: Nachweise 1–3 teilweise, 4 und 5 offen. Belegt: alte Methodik (Rulebook April 2020, 90 % Abdeckung, keine Sektorgrenzen genannt), Methodikwechsel Dezember 2022 (ohne Tagesdatum), weitere Änderung im Testfenster ab 22.12.2025 (Cap je Unternehmen statt je Wertpapier). Widersprüche: Performance-Beginn 16. vs. 19.06.2006; 5-%-Ausschluss nach Dividendenrendite (Ankündigung 2022) vs. nach TSY (Rulebook 2025). Nicht belegt: ob die offizielle Reihe 2017–2022 nach dem Wechsel neu berechnet oder verkettet wurde.
   - GEX §2.3: Prüfsummenvergleich Snapshot 30.08.2026 gegen Abruf 02.12.2026 → alle 3.855 Datenzeilen bis 28.08.2026 identisch (keine Revision in diesem Fenster; keine Werte ausgewertet). Veröffentlichung: eine Stichprobe, `Last-Modified` 01.12.2026 18:00:34 Uhr New York, rund zwei Stunden nach Handelsschluss. Historische Verfügbarkeit und Originalstände seit 2011 nicht belegt.
6. **Anfragen versandt (02.12.2026, ca. 00:52 Uhr MEZ, Axels Freigabe):** an Morningstar Indexes (`indexes@morningstar.com`, acht Fragen) und SqueezeMetrics (`support@sqzme.co`, drei Fragen; Adresse von deren Kontaktseite). Wortlaut und Versandabweichung im Nachweisdokument §3, §4, §6.
7. **Überwachung:** geplante Aufgabe „H21: Antworten Morningstar/SqueezeMetrics prüfen“ (`trig_01DqavFUFTrJ54euLmEUnTxh`), täglich 07:43 Uhr MEZ bis 30.12.2026, Push-Meldung; nur lesen und melden, keine Bewertung, kein Versand, keine Repo-Änderung.

## 3. Entscheidungslage

- **H21:** methodisch geprüft (Review bestanden), **nicht eingefroren**. Dokumentations-Commits nur auf dem Prüf-Branch; kein Merge nach `main` ohne gesonderte Freigabe.
- **Sperren:** keine Kurs- oder Renditedaten der Bausteine, keine GEX-Wertauswertung, keine Regime- oder Regime-Portfolio-Berechnung bis zur Freeze-Freigabe.
- **Freeze-Voraussetzungen:** Morningstar-Nachweise 1–5 (§4.2), GEX-Verfügbarkeit/Revisionen (§2.3), Abschluss und Auswertung von Runde 2 (wie H20), übrige Punkte der Checkliste §11. Reihenfolge gegenüber H5/H6, H18, Phase 4, H19, H20 legt Axel fest.
- **Bewertungsregel für Antworten:** Ausweichende oder unvollständige Antworten gelten nicht als Nachweis. Formaler Auslöser der GEX-Ersatzregel (Primärdefinition „Regime ohne GEX-Regel“ für alle Ebenen) ist allein fehlende Belegbarkeit der rechtzeitigen Verfügbarkeit oder nicht auszuschließende wesentliche Revisionen.
- **Ohne belastbare Morningstar-Antwort** wird H21a mit dieser Reihe nicht getestet (§9); Ersatz durch eine andere TSY-Reihe nur vor dem Freeze und ohne Renditeeinsicht.
- **Rollen** unverändert: Axel entscheidet, Claude ist Autor, ChatGPT ist der einzige Reviewer.

## 4. Nächste Schritte

1. Antworten von Morningstar und SqueezeMetrics abwarten (Meldung durch die geplante Aufgabe).
2. Eingehende Antworten als eigenen Nachtrag zum Nachweisdokument dokumentieren und an H21.6 §2.3 bzw. §4.2 bewerten; danach Review.
3. Erst danach über die Datenquellenpunkte der Freeze-Checkliste entscheiden. Freeze frühestens nach Abschluss von Runde 2 (primär h7/60 ≈ 19.02.2027).

## 5. Offene Punkte

- Morningstar-Nachweise 4 (Methodik je Abschnitt) und 5 (Kontinuität/Verkettung) offen; Widersprüche Performance-Beginn und 5-%-Kriterium offen.
- GEX: historische Veröffentlichungszeit und Originalstände seit 2011 offen. Optional: weitere GEX-Abzüge (z. B. monatlich) mit demselben Prüfsummenverfahren.
- Geplante Aufgabe hat technisch Zugriff auf alle Konnektoren des Kontos (u. a. Google Drive, Interactive Brokers); die Lesebeschränkung steht nur in der Anweisung. Eingrenzung in den Einstellungen der Aufgabe möglich (Axel).
- Für den Bezug der Indexreihen (Morningstar, MSCI) Bezugsweg und Nutzungsrechte vor dem Freeze klären (§4.2).
- Literaturbelege für die Vorannahmen der Gewichte (§3.1/§3.2) vor dem Freeze erbringen oder Streichregel anwenden.
- Offene Punkte aus dem Protokoll vom 01.12.2026 unverändert.

## 6. Fehler und Korrekturen dieser Session

- **H21.0 zu schnell geschrieben:** Die Erstfassung hatte Lücken (Kontrolle B, Bootstrap, Kalender), die erst die Review-Runden geschlossen haben. Für künftige Präregistrierungen: mehr Sorgfalt in der ersten Fassung.
- **EM-Look-ahead falsch eingeschätzt:** Vor dem Review von H21.2 hatte Claude einen Look-ahead bei Schwellenländern vermutet; nach dem Wortlaut (Umschichtung je Baustein zum eigenen Schlusskurs) lag keiner vor. Der Reviewer hat das richtiggestellt.
- **Falsche Datei im Review:** H21.1 und H21.2 trugen zunächst denselben Dateinamen; der Reviewer erhielt die alte Fassung. Danach eindeutige Dateinamen bzw. Commit-Links.
- **Datei zu groß für ChatGPT:** H21.3 (57 KB) wurde zunächst abgelehnt; Lösung: Push auf den Prüf-Branch und Rohtext-Links.
- **Quellenaussage überformuliert:** „keine Sektorgrenzen“ (Rulebook 2020) zu „keine genannt“ korrigiert; Quotientenrichtung in H21 §2.3 („VIX/VIX3M“) korrigiert.
- **Mailentwurf verfälscht:** Nach dem Eintragen des Empfängers enthielt der SqueezeMetrics-Entwurf eine Google-Weiterleitungsadresse; der Entwurf wurde gelöscht, versandt wurde eine neu erstellte Fassung mit Pfadangabe.
- **Chronologie im Nachweisdokument:** §5 nannte eine Reihenfolge, die für Rev. 4 nicht mehr stimmte; in Rev. 5 als ursprünglich geplanter Ablauf präzisiert.

## 7. Verweise

- `regime-test` Prüf-Branch `h21-faktorrotation-entwurf` (`9fc21a5`): `docs/preregistration/H21_faktorrotation_regime_ENTWURF.md` (H21.6), `docs/preregistration/H21_NACHWEISE_STAND_2026-12-02.md` (Rev. 5)
- Bezug für Regime- und Bootstrap-Regeln: H20 Rev. H20.7 (Branch `h20-optionsstudie-cboe-entwurf`), in H21 versionsfest übernommen
- Morningstar: Construction Rules April 2020 und August 2025, Recalculation Guidelines Oktober 2025, Ankündigung 17.11.2022 (Links im Nachweisdokument)
- Vorheriges Protokoll: `UIQ-Suite/docs/UEBERGABE-2026-12-01.md`

---
