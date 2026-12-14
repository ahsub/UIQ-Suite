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


# UIQ — Übergabeprotokoll 13.12.2026 → 14.12.2026

**Datum:** 13.12.2026 (Sonntag)
**Status:** Eine Produktionsänderung: ko-aggregator v5.50.0 auf `main` (Merge 07:44 MEZ; erster regulärer Lauf am Di 15.12. zu prüfen). Schritt 3-S und 3-C abgenommen, nicht gemergt. Arbeitsmanifest 1.2 und Review-Briefkasten 1.15 in Kraft. Messungen zur Strategie-Abdeckung 01 und 02 abgenommen. Forschungsseitig: Präregistrierung H20 bis Rev. H20.11, Implementierungsplan der Auswertung abgenommen, Stufe 1 umgesetzt und im Review.
**Zweck:** Öffentliche Kurzfassung. Belege, Prüfaufträge und Reviews liegen im privaten Aufgaben-Repository.

> **Nachträglich rekonstruiert am 14.12.2026** aus Commits, Entscheidungsprotokollen und Chatverläufen, nicht am Sessionende geschrieben. Uhrzeiten nach Commit-Zeitstempeln (MEZ). Nicht belegbare Punkte sind weggelassen. Das Protokoll vom 14.12. setzt am Abend des 13.12. an; die H20-Arbeit des späten Abends steht hier.

## 1. Stand der Repos

| Repository | Branch | Commit | Änderung an diesem Tag |
|---|---|---|---|
| ko-aggregator | `main` | `fb8a521` | PR #7 gemergt (v5.50.0) |
| ko-aggregator | PR #9 | `1edf28b` | Schritt 3-S (v5.51.0) abgenommen, nicht gemergt |
| axel-scanner | PR #5 | `0338e563` | Schritt 3-C (v520) abgenommen, nicht gemergt |
| ko-modules | Branch zu 3-C | `ff0c243`, `b2b2a17` | Teil von 3-C, abgenommen |
| Forschungsrepository | Prüf-Branches H20 | — | H20.8 bis H20.11; Implementierungsplan; Auswertung Stufe 1 |
| UIQ-Suite | — | — | kein Protokoll am Sessionende (dieses Dokument ist die Rekonstruktion) |

## 2. Abgeschlossen

1. **v5.50.0 auf `main`** (ko-aggregator PR #7, Merge nach Watchdog-Kontrolle).
2. **Schritt 3-S abgenommen (11:41 MEZ):** Aggregator v5.51.0, PR #9, CI grün.
3. **Schritt 3-C abgenommen (13:42 MEZ):** Browserteil v520 mit zwei Moduländerungen, CI grün; eine Einschränkung beim Cache ist dokumentiert.
4. **Review-Prozess:** Arbeitsmanifest 1.1 und Review-Briefkasten 1.14 in Kraft (14:20 MEZ), u. a. mit Meldepflicht für Prozessbeobachtungen, Manifest im Wortlaut als Anlage und Skript für den Prüfauftragskopf. Am Nachmittag Fassung 1.2 / 1.15 mit Fehlerkatalog „Geltungsbereich einer Aussage gegen den Code prüfen“. Rundenanalyse 01 abgelegt.
5. **Strategie-Abdeckung (#123):**
   - Messplan 01 abgenommen (15:34 MEZ); Teil D bis nach Runde 2 zurückgestellt.
   - Messung 01 abgenommen (16:52 MEZ); angereicherte Gruppe nur explorativ.
   - Messplan 03 zurückgezogen (Überschneidung mit der geparkten Präregistrierung H20).
   - Messplan 02 an die Phasendefinition von H20 angeglichen; nach Eskalation (Weg a) Testdesign abgenommen (19:22 MEZ). Folge-Issues mit Sperre bis Runde 2.
   - Messung 02: Skript und Tests vor dem Lauf committet; zentrale Lese- und Schreibsperre, Datendateien an ihren Inhalt gebunden; abgenommen (21:54 MEZ).
6. **H20 (Forschung):**
   - Rev. H20.8 bis H20.10: Abweichungsvermerk zur Sichtung von Renditewerten vor dem Freeze, mit Vorbehalt und Schutzmaßnahmen; auditierbar gemacht.
   - Implementierungsplan der Auswertung in vier Fassungen geprüft; nach Eskalation Weg (b); Abnahme 23:08 MEZ, Implementierungsphase bedingt freigegeben.
   - Rev. H20.11 (Rechenvorschriften E1–E11, E13–E16; E12 zurückgestellt) geprüft und abgenommen (23:20 MEZ).
   - Auswertung Stufe 1 umgesetzt (Zugriffsschutz, Freeze-Tor, Vorprüfung, feste Berichtsteile, Tests) und zum Review gegeben. Die Auswertung selbst ist **nicht** freigegeben.

## 3. Regeln ab jetzt

- Arbeitsmanifest 1.2 und Review-Briefkasten 1.15 gelten.
- Issues mit Sperre `gesperrt:runde2` werden vor der Auswertung von Runde 2 nicht umgesetzt.
- Sichtungen von Renditewerten gesperrter Reihen werden als Abweichungsvermerk dokumentiert.

## 4. Termine und offene Punkte (Stand Tagesende)

- **Di 15.12.:** erster regulärer Lauf v5.50.0 prüfen (#112); danach v5.51.0 (3-S) und in einer eigenen Nacht v520 (3-C). Jeder Merge und jedes Deployment nur nach Bestätigung durch Axel.
- **H20-Auswertung:** Review von Stufe 1 offen; E12 noch zu regeln.
