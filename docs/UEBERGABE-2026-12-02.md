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

## Nachtrag 02.12.2026, ca. 13:00–19:45 Uhr MEZ — №80/№81 im Betrieb, SUITE №82 bis zur Abnahme, №83

Vorlauf (01.12.2026 abends, nach Nachtrag 2 des Protokolls vom 01.12.): Merge №80/№81 mit Deployment nach Axels Freigabe. `axel-scanner` `main` = `113429d` (v518, über Cloudflare Pages ausgeliefert), `ko-modules` `main` = `6fabca4` (2.56.1), UIQ-Suite-Generator mit Vendor 2.56.1 (`fadd788`, `f9967f2`).

### P1. Ablauf und Entscheidungen

- **Erster Nachtlauf mit №81 (02.12. früh):** Digest-Lauf 46808501357 erfolgreich, Vendor-Prüfung „identisch zu ko-modules@6fabca4“, Batch 15/15. Kosten laut Lauf-Log 0,790 USD gegenüber 0,721 USD am 30.11. (alter Prompt), also +0,069 USD je Nacht (Schätzung in `ABNAHME-81` §10: +0,16 USD im Batch).
- **Befunde in der öffentlichen Momentum-Ausgabe vom 02.12.:** „VCP✓ … bestätigt“ (die Eingabelegende definierte VCP✓ selbst als „bestaetigt“), IVP als realisierte Volatilität beschrieben, „$“ bei einem Titel mit Börsensuffix (Kurs fest mit „$“), vom Template erzwungener Tautologie-Satz, Modellwissen und eine erfundene Modellregel. Der Klassifikator von №81 hatte die VCP-Behauptung nicht erfasst.
- **SUITE №82 „Eingabeformat, Begriffsdefinitionen, Prüfmuster“ (Q1–Q5):** angelegt, nach Review präzisiert, auf `main` (`5fe015c`, v4.50). Umsetzungsauftrag Axel: Q1, Q2, Q4, Q5 zuerst, Q3 als eigener Schritt; homeMarket-Fehler als eigener Eintrag nach Runde 2.
- **Umsetzung auf Prüf-Branches** `impl-82-eingabe-begriffe`:
  - Q1: Kennzeichen „Preisverengung✓(…)“ statt „VCP✓(…)“, Datenlegende „KEINE Bestaetigung eines klassischen VCP“.
  - Q2/Q5: Guardrail j1 (Kennzeichen), j7 (IVP = implizit, HV = realisiert, alle Strategien), j8 (Modellwissen), j9 (keine erfundenen Modellregeln), Trade-off-Satz ersetzt.
  - Q3: Börsenwährung je Suffix (`CCY_BY_SUFFIX`), ohne Suffix und `-USD` = „$“, unbekannter Suffix = keine Währung. Beleg nach Review vollständig: alle 718 Titel ohne Suffix laut Yahoo in USD, 33 mit Suffix, 13 Krypto; Strikes sind berechnete Kursniveaus.
  - Q4: Grundsatz in j1 und in SUITE: jede nicht verneinte Behauptung eines bestätigten klassischen VCP ist ein Verstoß, unabhängig vom VolKontr; bei VolKontr ≥ 1,0 Vermerk S1. Neue Prüfmusterfamilie mit Titel- und VolKontr-Beleg je Treffer.
- **SUITE №83 homeMarket (nach Runde 2):** `_derive_home_market()` kennt `.MC` und `.BR` nicht; 13 `-USD`-Titel werden als US geführt. Nur Dokumentation, keine Behebung.
- **KI-Testserie №82** (Freigabe Reviewer und Axel): Skript `lauf-82.sh`, alles über volle Commit-Hashes und vorab geprüfte SHA-256-Werte, Teil 1 vor jedem KI-Aufruf. Automatisches Ergebnis **REVIEW_REQUIRED** (neu 0 AFFIRMED, 1 UNCLEAR; alt 3 AFFIRMED, 8 UNCLEAR). Manuelles Ergebnisreview: der UNCLEAR-Treffer ist eine Verneinung („kein von UIQ bestätigtes Ausbruchsereignis“), keine bestätigte Regelverletzung für Q1–Q4. Einzelheiten und Prüfsummen: `docs/ABNAHME-82-2026-12-02.md`.
- **Auf `main` übernommen (je Reviewer-Prüfung und Freigabe Axel, Fast-Forward):** Abnahmebericht №82 (`b466233`), danach №83 und №82-Nachtrag (`1e0e3d4`, SUITE v4.52).

### P2. Stände

| Repository | Branch | Commit | Inhalt |
|---|---|---|---|
| UIQ-Suite | `main` | `1e0e3d4` | SUITE v4.52 (№82, №82-Nachtrag, №83), `ABNAHME-82`; Generator unverändert mit Vendor 2.56.1 |
| UIQ-Suite | `impl-82-eingabe-begriffe` | `9e2345f` | Generator v1.32 (Kennzeichen, Legende, Q3 `px()`), Vendor 2.57.1, Drift-Pin `2eb8db5` — **nicht gemergt** |
| ko-modules | `impl-82-eingabe-begriffe` | `2eb8db5` | `ko-prompts.js` 2.57.1 (Vorgänger `7c5f011` = 2.57.0) — **nicht gemergt** |
| axel-scanner | `impl-82-eingabe-begriffe` | `33c9030` | v519: Kennzeichen, Q3 `_px()` in den KI-Prompts, Pin `2eb8db5`; Tests `best-opportunity` 42/42, `strategy-output-82` Selbsttest 59/59 — **nicht gemergt, nicht deployt** |
| axel-scanner | `main` | `113429d` | v518, ausgeliefert (unverändert) |
| ko-modules | `main` | `6fabca4` | 2.56.1 (unverändert) |

Prüf-Branches `review-suite-82-eingabe-begriffe`, `review-suite-83-homemarket` (`b5d1a2a`), `review-suite-82-nachtrag` (`547324c`), `review-suite-83-82-auf-b466233` (`1e0e3d4`) und `review-abnahme-82` (`b466233`) bleiben stehen; ihr Inhalt ist auf `main`. Rohdaten der Testserie lokal unter `~/uiq-test82/lauf-82-2026-12-02/` (enthalten Einzeltitel, nicht öffentlich).

### P3. Was sich verbessert hat

- **Im Betrieb (seit №80/№81):** Die öffentlichen KI-Texte kennzeichnen, was UIQ nicht berechnet (Pivot, Ausbruchsereignis, Ausbruchsvolumen), stellen gleichauf liegende Titel als Top-Kohorte statt als Rangfolge dar und erhalten kein Strategie-Gate, solange dessen Datenbasis nicht nachgewiesen ist. „Beste Chancen“ ist bis zu diesem Nachweis gesperrt, statt auf ungesicherter Grundlage zu empfehlen.
- **Vorbereitet und getestet, aber noch nicht im Betrieb (№82):** Die Eingabe an die KI behauptet selbst kein VCP mehr; IVP und HV werden in allen Strategien richtig unterschieden; Kurse von Titeln mit Börsensuffix erscheinen in ihrer Börsenwährung; Modellwissen und erfundene Regeln sind ausdrücklich ausgeschlossen. Im Vergleich auf demselben Snapshot verschwanden im neuen Stand die im alten Stand gezählten VCP-Bestätigungen, IVP-Verwechslungen und Dollarangaben beim europäischen Titel.
- **Prüfverfahren:** Testserien laufen nun über ein vorab geprüftes Skript mit Commit-Pins, Datei-Prüfsummen, Protokoll der Laufparameter und gesichertem Exitcode; automatisches Ergebnis und manuelle Bewertung werden getrennt dokumentiert.

### P4. Offene Punkte und nächste Schritte

1. **Merge №82:** eigene Merge-Prüfung und Freigabe Axel. Reihenfolge: ko-modules `impl-82` per Fast-Forward → UIQ-Suite `impl-82` → axel-scanner `impl-82`. Der UIQ-Suite-Merge wirkt im nächsten Nachtlauf, der axel-scanner-Merge ist sofort Deployment; nach PFLICHT-HEADER Punkt 8 nur eine Produktionsänderung je Nacht — Aufteilung bei der Merge-Prüfung festlegen.
2. **Backlog nach Runde 2:** Klassifikator N1b mit Einschub zwischen „kein“ und Begriff; Übernahme von STRATEGIEPRINZIP-Anweisungstext in öffentliche Ausgaben (beide Stände, nicht durch №82); №83 homeMarket; Gate-Datenbasis; regimeabhängige Fading-Schwelle; Währungsfeld aus dem Aggregator; Verweis „Rev. H20.1“ in №79 → H20.7; Score-Sättigung; PANIC-Teilstring.
3. **Nächste Testserie:** Hinweise des Reviewers übernehmen — API-Schlüssel erst unmittelbar vor dem KI-Aufruf exportieren; Skript mit `exit "$RC"` beenden.
4. **№84 (neu, Axel: „muss erledigt werden“, nach Runde 2):** Belegregeln j7–j9 gelten bisher nur im Public-Pfad, nicht im EIC-Pfad (Befund aus dem EIC-Briefing CSP ATM/NA vom 02.12.2026: IVP als historische Volatilität, falsches Modellwissen, Prognosen). SUITE-Eintrag auf Prüf-Branch `review-suite-84-eic-guardrails`.
5. **Digest-Vergleich aller 15 Strategien (30.11. vs. 01.12.):** wartet auf Axels Wrangler-Export nach `~/uiq-test81/digest-vergleich`.
6. **API-Schlüssel:** Der für die Testserie verwendete Schlüssel wurde versehentlich im Chat sichtbar und am Abend deaktiviert. Er war zugleich der Produktionsschlüssel. Ersetzt durch eigene Schlüssel mit Workspace „Default“ für GitHub (`ko-aggregator`, per Testaufruf geprüft) und den Worker `ko-ai` (EIC-Briefing geprüft). Schlüssel mit Bereich „Organization“ scheitern ohne Header `anthropic-workspace-id` und werden nicht verwendet. Offen: Löschen der nicht mehr benötigten Schlüssel; Bestätigung im Nachtlauf 03.12. (Log: „15/15 Strategien insgesamt erfolgreich“, Enrichment ohne „ANTHROPIC_API_KEY fehlt“).
7. **Samstag 05.12., 12:00 Uhr:** geplante Prüfung des TR-Backups (unverändert).

### P5. Fehler und Korrekturen dieses Nachtrags

- **Q4 strenger als der Wortlaut (Claude):** Die Prüfregel war strenger als die Spezifikation; nach Review in Prompt (2.57.1) und SUITE verankert, eine danach widersprüchliche SUITE-Zeile in `547324c` entfernt.
- **Q3 nur mit Stichprobe belegt (Claude):** zunächst 14 Titel ohne Suffix geprüft; nach Review alle 718.
- **Testharnisch:** zwei Muster zählten dieselbe Formulierung doppelt (Überlappung bereinigt); Selbsttest brauchte einen Snapshot (jetzt eigenständig).
- **Dynamischer QQQ-Kontext nicht dokumentiert (Claude):** vom Reviewer gefunden; danach als gemeinsamer Zusatz-Input im Laufprotokoll ausgewiesen, Commit-Pins ins Protokoll, `pipefail` und Exitcode gesichert.
- **Probelauf unvollständig:** Den vollständigen Trockenlauf des Skripts konnte Claude in der eigenen Umgebung nicht abschließen; geprüft waren Teil 1 mit denselben Dateien und die Syntax.
- **Bedienung:** ein erster Startversuch mit dem älteren Befehlsblock brach vor jedem KI-Aufruf ab; danach wurde der API-Schlüssel im Terminal als Befehl eingegeben und so im Chat sichtbar. Künftig Befehle nur als Skript übergeben.
