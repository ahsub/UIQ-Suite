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


# UIQ — Übergabeprotokoll 15.12.2026 → 16.12.2026

**Datum:** 15.12.2026 (Dienstag), Session ca. 07:00 bis 20:15 Uhr MEZ
**Status:** Keine Produktionsänderung. Erster Produktionslauf mit Aggregator v5.50.0 (Schritt 2 Morning Briefing) erfolgreich; der zweite Prüfteil (Verhalten eines verspäteten Laufs) ist noch nicht beobachtbar gewesen und bleibt offen. Schritt 3 (Server und Client) ist deshalb zurückgestellt.
**Zweck:** Öffentliche Kurzfassung. Belege, Kommentare und Entscheidungen liegen im privaten Aufgaben-Repository (`docs/UEBERGABE-2026-12-15-DETAIL.md`).

## 1. Morning Briefing, Schritt 2 (Aggregator v5.50.0)

1. **Teil 1 im Betrieb belegt:** Der Watchdog-Lauf um 05:15 MEZ lief mit v5.50.0, ermittelte den letzten Handelstag (14.12.) über die vorgesehene Quelle und schrieb den kanonischen Tagesstand samt Lese-Schlüssel. Der Track-Record-Tagesstand wurde geschrieben. Kein Programmabbruch; Fehlermeldungen im Log nur aus Datenabrufen einzelner Symbole.
2. **Teil 2 offen:** Der planmäßige Lauf vom Vorabend kam erst um 16:56 MEZ und wurde von der Sperre während der US-Handelszeit korrekt übersprungen. Ein verspäteter Lauf für denselben Handelstag, der den getrennten Schlüssel für verspätete Läufe nutzen müsste, war damit nicht beobachtbar. Beobachtbar ist das nur bei einem verspäteten Lauf nach dem Watchdog-Lauf und vor 14:00 MEZ.
3. **Entscheidungen Axel:** Das Issue bleibt offen, keine Abnahme mit Vorbehalt (16:58). Teil 2 bleibt Blocker für Schritt 3-S (Aggregator v5.51.0), weil 3-S den Inhalt des kanonischen Tagesstands um ein Feld erweitert; damit wartet auch Schritt 3-C (Client v520), der dieses Feld liest (17:00). Kein Lauf wird manuell ausgelöst.
4. Prüfungen auf den nächsten Lauf sind bis 16.12., 05:00 MEZ, im Dreistundentakt eingeplant.

## 2. Prüfvermerk zum Morning Briefing vom 15.12.

Eine externe Analyse des Briefings bestätigt die Korrekturen aus Schritt 2 (Datenstand, Termstruktur, Einordnung des Kreditrisikos). Die übrigen Befunde (Ampeln gegen statische Gesamteinschätzung, Ersatzwert beim Anleihestress, gleiche Bezeichnungen mit verschiedenen Werten, statischer Untertitel, Komponenten des Marktindikators) sind bekannt und werden mit Schritt 3 abgelöst. Neu: Der KI-Text endet im PDF mitten im Satz; Ursache offen, eigene Aufgabe angelegt. Vier zusätzliche Abnahmekriterien für Schritt 3-C sind im Pull Request des Clients vermerkt.

## 3. Weiteres

- Tägliche Überwachung der Antworten zweier Datenanbieter (Forschung H21) deaktiviert: Beide ausstehenden Antworten liegen vor; keine weitere Nachfrage (Entscheidung vom 14.12.).

## 4. Offene Punkte

1. Teil 2 Morning Briefing Schritt 2 beim nächsten verspäteten Lauf vor 14:00 MEZ prüfen; danach Schritt 3-S und 3-C, je in eigener Nacht und nur nach Bestätigung durch Axel.
2. Ursache des abgebrochenen KI-Texts klären.
3. Forschung: Merge Literatur-Pull-Request nach Axels Zustimmung; nächster Prüfauftrag zur Auswertung H20 mit Nachtrag; Entscheidungen H21 vor dem Einfrieren.
4. Zielbild Renditefenster: Warnschwelle der WATCH-Regel vor der Umsetzung; Prüfung, ob die v0.2-Multiplikatoren noch produktiv wirken.
5. Optional: Kasten zur aktuellen Marktlage im Artikel nach den Notenbankterminen ab 17.12. aktualisieren.
