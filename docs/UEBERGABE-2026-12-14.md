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


# UIQ — Übergabeprotokoll 14.12.2026 → 15.12.2026

**Datum:** 14.12.2026 (Montag), Session vom Abend des 13.12. bis ca. 15:30 Uhr MEZ
**Status:** Keine Produktionsänderung in dieser Session. Forschungsseitig: Auswertungsskript H20 Ergänzung E12 abgenommen; Präregistrierung H20 in den Revisionen H20.13 und H20.14 verbindlich; Forschungsrepository auf privat umgestellt, Rohdaten von Datenanbietern nicht mehr in Git. Nutzungsanfragen an zwei Indexanbieter gesendet, Antworten ausstehend. Zugangsschutz der Webapp verbessert (Einzelheiten nur im privaten Aufgaben-Repository).
**Zweck:** Öffentliche Kurzfassung. Belege, Prüfaufträge, Reviews und Sicherheitsdetails liegen im privaten Aufgaben-Repository.

## 1. Stand der Repos

| Repository | Branch | Commit | Änderung in dieser Session |
|---|---|---|---|
| Forschungsrepository (privat seit 14.12.) | `main` | `70bf2b4` | Rohdaten aus Git entfernt, nur Prüfsummen und Provenienz (zwei Pull Requests, gemergt) |
| Forschungsrepository | Prüf-Branch H20-Auswertung | `a8caae1` | E12 implementiert und abgenommen (`e67ab78`); Nachtrag zu Prüfbericht 14 noch im nächsten Prüfauftrag zu prüfen |
| Forschungsrepository | Prüf-Branch H20-Präregistrierung | `d9e7f5e` | H20.13 (E12) und H20.14 (Vergleichsreihe aus zwei Quellen) verbindlich |
| Forschungsrepository | Prüf-Branch H21 | `0272a49` | Nachweisstand Rev. 6: Anbieterantworten, Restunsicherheit, Snapshot-Verfahren |
| Forschungsrepository | Literatur-Branch | `59c4ed0` | geprüftes Literaturverzeichnis, Pull Request offen |
| ko-aggregator, axel-scanner | — | — | keine Änderung |
| UIQ-Suite | `main` | — | nur dieses Protokoll |

## 2. Abgeschlossen

1. **H20, Ergänzung E12:** studentisierte, an Ledoit/Wolf (2008) angelehnte Sensitivitätsanalyse als Rechenvorschrift (H20.13) und im Auswertungsskript umgesetzt; Handrechnung als Referenztest; Gegenproben vollständig grün; Abnahme durch Axel. Die Auswertung selbst ist **nicht** freigegeben.
2. **H20.14:** Vergleichsreihe S&P 500 Total Return aus zwei Quellen mit maschineller Nahtprüfung; Nutzungsbedingungen für die ganze Reihe nicht belegt und als offene Abweichung geführt.
3. **Datenhaltung:** Forschungsrepository privat; Rohdaten nur lokal, im Repository nur Prüfsummen und Provenienz. Lokale Sicherung und Wiederherstellung geprüft (Prüfsummen vollständig übereinstimmend).
4. **Nutzungsanfragen** an zwei Indexanbieter versandt (Freigabe Axel); begleitende Projektbeschreibungen (englisch) liegen versandfähig bereit und werden nur auf Rückfrage geschickt.
5. **Zugangsschutz der Webapp:** öffentliche Erreichbarkeit geprüft und eingeschränkt; Nutzung durch Axel auf allen Geräten bestätigt.
6. **Diskussionspapier** zur Marktzustandsanalyse für eine externe fachliche Einschätzung (Entwurf 5, drei Review-Runden); Literatur vollständig bibliografisch geprüft.
7. **H21-Nachweise:** Antworten der Anbieter dokumentiert und bewertet; Restunsicherheit festgehalten, keine weitere Nachfrage (Entscheidung Axel); Snapshot-Verfahren eingerichtet. Befund: Die verfügbare Indexhistorie beginnt erst mit der Auflage 2017.

## 3. Regeln ab jetzt

- Rohdaten von Datenanbietern kommen nicht mehr in Git; im Repository nur Prüfsummen und Provenienz.
- Indexstände und daraus abgeleitete Zahlen von gesperrten Reihen werden auch in Nachrichten nicht genannt; Zeilenzahl, Daten und Prüfsumme genügen. Sichtungen werden als Vermerk dokumentiert.
- Unverändert: Arbeitsmanifest 1.2, Review-Briefkasten 1.15, Blindheit für Runde 2, Freeze-Sperren H20.

## 4. Termine und offene Punkte

- **15.12.2026, 13:30 Uhr:** Prüfung v5.50.0 (#112); dabei Pipeline-Läufe nach der Änderung des Zugangsschutzes kontrollieren; danach wie geplant ko-aggregator #9 / v5.51.0.
- **Nächster Prüfauftrag H20-Auswertung:** muss den Nachtrag `a8caae1` enthalten.
- **H20-Freeze:** nicht vor der Auswertung von Runde 2 (primär h7/60, frühestens um den 19.02.2027).
- **H21 vor dem Freeze:** Auswertungsfenster (ab 2017 oder Ersatzreihe), fehlende Handelstage, GEX-Ersatzregel.
- **Literatur-Pull-Request** im Forschungsrepository: Merge nur nach Freigabe Axel.
- **Weitere Nutzungsanfrage** für die übrigen Volatilitätsreihen der Phase 3 vor jeder Veröffentlichung dazu.
