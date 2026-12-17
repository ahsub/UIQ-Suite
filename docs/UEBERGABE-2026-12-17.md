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


# UIQ — Übergabeprotokoll 17.12.2026 → 18.12.2026

**Datum:** 17.12.2026 (Donnerstag), Nachtsession bis ca. 02:00 Uhr MEZ
**Status:** Reine Konzeptarbeit. Keine Produktionsänderung, kein Code, kein Pull Request. Stand vor dem ersten Nachtlauf mit Aggregator v5.51.0; dessen Ergebnis war bei Sessionende nicht bekannt.
**Zweck:** Öffentliche Kurzfassung. Belege, Commits und Entscheidungen im privaten Aufgaben-Repository (`docs/UEBERGABE-2026-12-17-DETAIL.md`).

## 1. Ereignisse im Morning Briefing (MB-EVENTS)

- **Konzept für v1 von Axel abgenommen** (01:48 MEZ) nach fünf Prüfrunden. Das ist keine Umsetzungsfreigabe.
- **Inhalt:** Anzeige der Wochentermine (Notenbanksitzungen der Fed, US-Inflation, US-Arbeitsmarkt) und der US-Handelstage, mit Status und Alter der letzten Quellenprüfung. Keine Wirkung auf Ampel, Scores, Empfehlungen oder KI-Texte.
- **Grundsätze:** eine einzige Terminquelle; Fehler und veraltete Daten werden angezeigt und nicht ersetzt; jeder Lauf speichert einen eigenen, unveränderlichen Block; über den Ablauf entscheidet die Serverzeit.
- **Offen gekennzeichnet:** Die letzte Korrektur (Ereignisse ohne Uhrzeit) ist umgesetzt, aber nicht unabhängig geprüft.
- **Später:** Der Zinsentscheid der EZB ist als erste Erweiterung nach v1 vorgemerkt.
- **Voraussetzungen der Umsetzung:** Schritt 3-C, Kalender für 2027, maschinenlesbare Prüfangaben im Kalender, geprüftes Code-Konzept, Freigabe je Schritt.

## 2. Forschung: Nachrichten-Stimmung als Bestätigungssignal

Als Kandidat **geparkt**, Wiedervorlage nach der Auswertung von Runde 2. Der produktive Code liefert derzeit kein eindeutiges Vergleichssignal; das Ergebnis lautet „nicht ausreichend prüfbar“. Keine Präregistrierung, keine Datenerhebung, keine Fallzählung.

## 3. Offene Punkte

1. 17.12., 05:40 MEZ: Prüfung des ersten Laufs mit v5.51.0 (geplante Aufgabe); Datenquellen-Befund zur unvollständigen Tageszeile. Bis 3-C gilt das Briefing im Client als nicht verifiziert.
2. 3-C (Client v520): eigene Nacht, nur nach Freigabe Axel.
3. Makro-Kalender 2027: Einspielen in eigener Nacht nach Freigabe.
4. Nachweis verspäteter Lauf neben kanonischem Stand weiterhin offen.
5. Drei Vorschläge zum Prüfprozess aus der Rundenanalyse: Entscheidung Axel.
6. Forschung, unverändert aus den Vortagen: Literatur-Pull-Request, Prüfauftrag Auswertung H20 mit Nachtrag, Entscheidungen H21, Zielbild-Warnschwelle und Prüfung der v0.2-Multiplikatoren.

---

## Teil 2 — Tagessession 17.12.2026 (ca. 06:30–19:45 MEZ)

**Datum:** 17.12.2026 (Donnerstag), Tagessession
**Status:** Eine Produktionsänderung: Client v520 (Schritt 3-C) ist live, die ausgelieferten Dateien sind per Prüfsumme bestätigt. Sonst nur Konzept- und Prozessarbeit. Der erste Nachtlauf mit v520 war bei Sessionende noch nicht gelaufen.
**Zweck:** Öffentliche Kurzfassung der Tagessession. Belege, Commits und Entscheidungen im privaten Aufgaben-Repository (`docs/UEBERGABE-2026-12-17-DETAIL.md`, Teil 2). Teil 1 oben ist unverändert; seine offenen Punkte gelten nur, soweit sie unten nicht erledigt sind.

### 1. Client v520 (Schritt 3-C) live

- Der Pull Request wurde nach Freigabe von Axel mit einem Merge-Commit gemergt; Axel hat ihn per ZIP hochgeladen. Prüfung am Abend: Die ausgelieferten Dateien `index.html` und `help.html` stimmen per SHA-256 mit dem abgenommenen Stand überein, die Versionskennung ist v520.
- Verhalten wie im Konzept: Ohne gültigen Server-Stand für den Referenztag zeigt das Morning Briefing „Kein verifizierter Marktstand“, kennzeichnet alle Werte als „Live (Client)“, zeigt keine Ampeln und ein eigenes KI-Briefing ohne Strategie-Abschnitte.
- Ein Server-Stand liegt derzeit nicht vor, weil der Server die Tagesstände seit dem 15.12. ablehnt (Befund zur unvollständigen Tageszeile, siehe 2). Drei der vier inhaltlichen Abnahmekriterien erscheinen nur mit Server-Stand und sind deshalb noch offen.
- Neue Befunde zum Client-Briefing im Live-Modus sind im Aufgaben-Repository festgehalten. Sie sind nicht durch v520 entstanden.
- **Versionsnummer:** „v520“ war doppelt vergeben. Eine frühere, nie gemergte Änderung an den Strategie-Ausgaben (SUITE №82, Phase B) kommt jetzt als **v521**, mit ihren bisherigen Bedingungen.

### 2. Datenstand des Aggregators: Schutzstufen-Konzept abgenommen

- Untersuchung zur unvollständigen letzten Tageszeile der Kursdaten: Ergänzungsbericht zu Kursdatenquellen und Konzept „Schutzstufen“ (Laufstatus, Schutz der Lese-Schlüssel, Watchdog über den Laufzustand der Workflows, erkennbare Vollständigkeit von Veröffentlichungen, Lücken in Historien).
- Das Konzept wurde nach zehn Prüfberichten und einer Eskalationsentscheidung nach dem Arbeitsmanifest von Axel **abgenommen. Das ist keine Umsetzungsfreigabe.**
- Voraussetzungen der Umsetzung: eine Bereinigung der Symbolliste (eigene Entscheidung), eine geprüfte Regel für Lücken in den Historien (eigene Aufgabe) und eine Bestandsaufnahme der Leser.
- Beschlossen sind ein zweiter abendlicher Watchdog-Start und begrenzte Wiederholungen bei Störungen der Workflow-Schnittstelle. Beides wird erst mit der Umsetzung wirksam.
- Ein externer Kursabgleich ist bis nach der Auswertung von Runde 2 zurückgestellt.

### 3. Prüfprozess

- **Arbeitsmanifest 1.3 in Kraft:** neuer allgemeiner Fehlerkatalog mit vier Einträgen. Er gilt für alle Projekte, zusätzlich zum jeweiligen Projektkatalog, ab Risikostufe Mittel.
- Eine Bestandsprüfung zu archivierten Tagesständen wurde abgenommen (Stufe 1). Stufe 2 bleibt bis nach Runde 2 gesperrt.

### 4. Offene Punkte

1. **Morgen früh:** erster Nachtlauf mit v520 prüfen. Wird der Tagesstand angenommen, die drei offenen Abnahmekriterien von v520 prüfen.
2. **Makro-Kalender 2027:** einspielen in einer eigenen Nacht, nach Freigabe.
3. **Schutzstufen:**
   - Bereinigung der Symbolliste (Entscheidung Axel);
   - Lücken-Regel der Historien;
   - fehlerhafte Zusammenführung der Fundamentaldaten über Wochen;
   - Reihenfolge der beiden Aufgaben (Entscheidung Axel).
4. **Nutzungsbedingungen einer Kursdatenquelle** prüfen (getrennte Aufgabe).
5. **Anfrage an einen Datenanbieter:** Versand durch Axel.
6. **Strategie-Ausgaben (№82) als v521:** auf den aktuellen Stand aufsetzen und erneut prüfen.
7. **Aus Teil 1 weiter offen:** Punkte 4 bis 6.
