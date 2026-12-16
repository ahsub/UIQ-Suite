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


# UIQ — Übergabeprotokoll 16.12.2026 → 17.12.2026

**Datum:** 16.12.2026 (Mittwoch), Session ca. 05:45 bis 19:35 Uhr MEZ
**Status:** Eine Produktionsänderung: Aggregator v5.51.0 (Morning Briefing Schritt 3-S) um 19:00 MEZ eingespielt; erster Lauf in der Nacht. Client unverändert (v519.2).
**Zweck:** Öffentliche Kurzfassung. Belege, Kommentare und Entscheidungen im privaten Aufgaben-Repository (`docs/UEBERGABE-2026-12-16-DETAIL.md`).

## 1. Morning Briefing

1. **Abgelehnter Tagesstand:** Der Watchdog-Lauf (05:15 MEZ) und der verspätete planmäßige Lauf (10:43 MEZ) haben den Briefing-Stand für den 15.12. jeweils abgelehnt, weil die letzte Tageszeile der Referenzreihe unvollständig war. Die Ablehnung wirkt wie vorgesehen: eigener Schlüssel, Lese-Schlüssel bleibt auf dem geprüften Stand vom 14.12. Dass die Zeile rund 16 Stunden nach Handelsschluss noch unvollständig war, ist als Datenquellen-Befund zu prüfen.
2. **Lücke im Client:** Der Client zeigte trotzdem ein Briefing mit den ungeprüften Werten des 15.12. ohne Warnhinweis, weil er seine Marktwerte nicht aus dem geprüften Tagesstand liest. Diese Lücke schließt erst Schritt 3 (Server 3-S, Client 3-C).
3. **Entscheidung Axel:** Die Sperre für 3-S wird aufgehoben; der offene Nachweis eines verspäteten Laufs neben einem kanonischen Stand bleibt offen und wird beim nächsten passenden Lauf geprüft. Vor dem Einspielen wurde die Rückwärtskompatibilität geprüft (nur ein zusätzliches Feld; Schreib- und Auswahllogik unverändert; Tests grün; Übergang alter/neuer Stand eigens getestet).
4. **Eingespielt:** Aggregator v5.51.0 (3-S) um 19:00 MEZ. Der Client folgt als 3-C in einer eigenen Nacht nach gesonderter Freigabe. Bis dahin gilt das Briefing im Client als nicht verifiziert.
5. Neue Aufgabe: Widerspruch beim Marktindikator im Briefing (Kopf gegen KI-Text) und Datum ohne Handelstag.

## 2. Makro-Kalender

- Der Kalender für die Ampel-Faktoren endete mit dem 10.12.2026; ohne Termin setzt das System kein Signal. Entwurf für 2027 aus den offiziellen Quellen erstellt (Fed-Terminplan in der revidierten Fassung vom 12.11.2026, Veröffentlichungskalender des BLS), mit Quellen, Abrufdaten, Sollanzahlen und Kennzeichnung angenommener Uhrzeiten. Unabhängig geprüft und von Axel als Datenstand abgenommen; Einspielen in einer eigenen Nacht nach gesonderter Freigabe.
- Neue wöchentliche Quellenprüfung (nur vergleichen und berichten). Erster Lauf technisch ohne Schreibwirkung, fachlich eingeschränkt (zwischengespeicherte Quellen); Prüfauftrag verschärft: Status je Typ nur bei frischer Primärquelle, Pflichttabelle für die nächsten 60 Tage.
- Folgeaufgaben: Statuslogik „Kalender nicht aktuell“ und Prüfmetadaten im Code; abweichende Fensterdauer zwischen Client und Server; automatischer Quellenvergleich (nur Meldung).

## 3. Neues Vorhaben: Ereignisse im Morning Briefing (MB-EVENTS)

Vorschlag Axel: Wochenvorschau marktrelevanter Ereignisse und tägliche Fortschreibung. Festgelegt: v1 nur Kalender und Ereignisanzeige (Typ, Datum, Uhrzeit, Status, Quellenstand), ohne Marktreaktion und ohne KI-Bewertung; v2 Ergebnis mit gemessener Marktreaktion; v3 Einordnung im Marktzustand; danach Forschungsstufe und erst nach eigener Validierung eine mögliche Wirkung auf Entscheidungen. Konzept nach 3-C.

## 4. Offene Punkte

1. 17.12., 05:40 MEZ: Prüfung des ersten Laufs mit v5.51.0; Datenquellen-Befund zur unvollständigen Tageszeile.
2. 3-C (Client v520): eigene Nacht, nur nach Freigabe Axel.
3. Makro-Kalender 2027: Einspielen in eigener Nacht nach Freigabe.
4. Nachweis verspäteter Lauf neben kanonischem Stand weiterhin offen.
5. Forschung: Literatur-Pull-Request nach Zustimmung; Prüfauftrag Auswertung H20 mit Nachtrag; Entscheidungen H21 vor dem Einfrieren; Zielbild-Warnschwelle und Prüfung der v0.2-Multiplikatoren.
