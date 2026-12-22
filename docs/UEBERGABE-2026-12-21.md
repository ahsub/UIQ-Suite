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


# UIQ — Übergabeprotokoll 21.12.2026 → 22.12.2026

**Datum:** 21.12.2026, 00:41 MEZ, bis 22.12.2026, ca. 08:00 MEZ (mit Pausen); thematische Session zum Optionsmodul, parallel zur Session „Yahoo-Rohabruf“ (`UEBERGABE-2026-12-19.md`, Fortsetzung).
**Status:** **Keine Produktionsänderung, kein Code.** Nur Dokumentation und Tracker-Einträge im privaten Aufgaben-Repository. Das Optionsmodul bleibt im FREEZE; alle neuen Vorgänge sind zurückgestellt bzw. bis nach Runde 2 gesperrt.
**Zweck:** Öffentliche Kurzfassung. Belege, Commits, Pull Requests und Entscheidungen im privaten Aufgaben-Repository (`docs/UEBERGABE-2026-12-21-DETAIL.md`).

## 1. Options-Doktor (Management offener Optionspositionen)

- Konzeptentwurf der Analyse-Quelle abgelegt und geprüft (Prüfnotiz 01). Grundhaltung tragfähig: Kampagne statt Kontrakt, Rollen als neue Position, „Schließen“ immer als Referenz, Diagnose zuerst.
- Offene Widersprüche im Entwurf: definiertes Risiko führt eine nicht freigegebene Strategie (Vertical Spread) ein; „Halten“ unter Regime-Verbot ungeregelt; Ereignis führt automatisch zu Rot; Strategiespezifik fehlt.
- Rangfolge der Alternativen hatte keine Rechenvorschrift. Nachtrag 01 schlägt eine vor (gemeinsamer Horizont, 10-%-Quantil des Kampagnen-P&L, Kapitaltage), mit Literaturbelegen; als Konstruktion des Autors gekennzeichnet, nicht entschieden.
- Regulatorisch: Auch eine reine Diagnose verarbeitet Depotdaten und bleibt deshalb im Owner-Modus, nicht in einer Beta.

## 2. Datenquellen und Referenzarchitektur

- Externer Anbieter für Optionsdaten als Referenzarchitektur und mögliche Datenquelle bewertet. Prüfung einer öffentlichen Beispieldatei (ein Handelstag): rohe Geld-/Briefkurse vorhanden, breite Abdeckung; offen sind ein fehlender Zeitstempel je Quote und Puts im Geld unter innerem Wert (5,35 %). Kaufentscheidung bei Axel.
- Cboe-Strategieindizes (PUT, CNDR, CLL, CLLZ) als günstige Vorprüfung eines Regime-Gates vorgemerkt; Methodikdateien geprüft (Preisansatz je Index verschieden, CNDR-Konto verdünnt, rückgerechnete Frühhistorie).

## 3. Hypothesen und Literatur

- Hedge-Hypothese „Volatilität antizyklisch kaufen“ (VIX-ETN-Optionen) aus einem externen Artikel vorgemerkt; Modellzahlen ohne Kostenannahmen, Ergebnis auf wenige Episoden konzentriert.
- Literaturkarte der Analyse-Quelle abgelegt; sieben Korrekturen verbindlich festgehalten (u. a. fehlender Koautor, falsche Zeitschrift, Zuordnung einer UIQ-Regel an die Literatur).
- Belege für Testdesigns festgehalten (Trial-Log, Deflated Sharpe Ratio, Purging/Embargo, Ertragskonzentration).
- Literaturbefund: Schutzput und Collar schneiden in den untersuchten Studien schlechter ab als eine gesenkte Aktienquote. Folge: Pflichtvergleich gegen „Aktienquote senken“ in jedem künftigen Testdesign. Fortführung bis in die Gegenwart wird in der Regime-Gate-Vorprüfung mitgerechnet, kein eigenes Projekt.

## 4. Prozess

- Neue Regel (Entscheidung Axel 22.12.2026): Die Analyse-Quelle arbeitet unter denselben Vorgaben wie der Reviewer (Kopf mit Halluzinationsverbot und Gründlichkeit, Belege mit DOI/RePEc, Prüfnotizen im Auftrag). Bis zur Aufnahme in die Ablaufregel wendet der Autor sie an.
- Literaturdateien werden nur lokal gelesen; ins Repository kommen ausschließlich eigene Notizen mit Fundstellen.

## 5. Offen (Entscheidungen Axel)

1. Gilt die Entscheidung vom 24.08.2026 („Options-Modul außerhalb UIQ“) weiter? Davon hängt alles Weitere ab.
2. Offene Entscheidungen zum Options-Doktor: nur Diagnose als erste Fassung; Roll-Stufe 3 verbieten; nackte Short Calls ausschließen; Ausgangswerte der harten Grenzen.
3. Kauf historischer Optionsdaten.

Erst danach: Fassung 2 des Konzepts und Review durch den Reviewer.
