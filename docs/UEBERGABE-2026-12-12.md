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


# UIQ — Übergabeprotokoll 12.12.2026 → 13.12.2026

**Datum:** 12.12.2026 (Samstag)
**Status:** Eine Produktionsänderung: Browser v519.2 live (13:04 MEZ). ko-aggregator PR #7 (v5.50.0) im Delta abgenommen, Merge auf den 13.12. verschoben. Konzept für Schritt 3 (#110) abgenommen.
**Zweck:** Öffentliche Kurzfassung. Belege, Prüfaufträge und Reviews liegen im privaten Aufgaben-Repository.

> **Nachträglich rekonstruiert am 14.12.2026** aus Commits, Entscheidungsprotokollen und Chatverläufen, nicht am Sessionende geschrieben. Uhrzeiten nach Commit-Zeitstempeln (MEZ). Nicht belegbare Punkte sind weggelassen.

## 1. Stand der Repos

| Repository | Branch | Commit | Änderung an diesem Tag |
|---|---|---|---|
| axel-scanner | `main` | `26089b8` | PR #3 gemergt (v519.2), live per ZIP-Upload durch Axel |
| ko-aggregator | PR #7 | `eccb235` | Delta nach erstem CI-Lauf abgenommen, noch nicht gemergt |
| ko-modules | — | — | keine Änderung |
| UIQ-Suite | — | — | kein Protokoll am Sessionende (dieses Dokument ist die Rekonstruktion) |

## 2. Abgeschlossen

1. **v519.2 live (13:04 MEZ).** Die Live-Prüfung stimmte mit den abgenommenen Prüfsummen überein (#112).
2. **ko-aggregator PR #7 (v5.50.0), Delta abgenommen (14:15 MEZ).** Gegenstand: Abgleich mit `main`, Pflichtdateiliste, Testisolierung der CI-Laufkennungen. Grundlage: Prüfauftrag 06 und Review 06 („freigabefähig“). Merge bewusst erst am 13.12., nach der Watchdog-Kontrolle.
3. **Schritt 3 (#110), Konzept abgenommen (15:15 MEZ)** nach vier Konzeptfassungen, drei Reviews und zwei Analysen. Entscheidungen Axel:
   - Das Tearsheet zeigt die Strategieliste des Servers (Ampeln laut Server-Regelwerk).
   - Ohne gültigen Snapshot keine Ampeln, auch nicht im eigenen KI-Briefing; dieses ist gekennzeichnet.
   - Zeilen ohne Quelle im Server entfallen (eine wird durch eine eigene, anders bezeichnete Kennzahl ersetzt).
   - Abgestufter Datenvertrag: einzelne Blöcke ganz oder gar nicht, andere je Zeile mit Hinweis.
   - Reihenfolge: v5.50.0 → Schritt 3-S (Aggregator v5.51.0) → Schritt 3-C (Browser v520), jeweils in eigener Nacht.

## 3. Termine und offene Punkte (Stand Tagesende)

- **13.12.:** Merge ko-aggregator PR #7 nach Watchdog-Kontrolle.
- **Schritt 3-S und 3-C:** Umsetzung nach dem abgenommenen Konzept; jeder Merge und jedes Deployment nur nach Bestätigung durch Axel.
