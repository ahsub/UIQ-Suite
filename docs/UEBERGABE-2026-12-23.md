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

## Namenskonvention

* **Dateiname:** `UEBERGABE-JJJJ-MM-TT.md` — Großschreibung mit
  Bindestrichen, Datum am Ende im ISO-Format (Datum der Session, an deren
  Ende das Protokoll geschrieben wird — nicht des Folgetags, für den es
  gilt). Beispiel: `UEBERGABE-2026-09-24.md`. Kurzform bewusst gewählt
  (Axel, 24.09.2026: übersichtlicher in der Dateiliste). Die Vorlage selbst
  heißt `UEBERGABE-HEADER-TEMPLATE.md`.
* **Ablageort:** `UIQ-Suite/docs/`, neben den anderen Konzept-/Status-
  Dokumenten (`EARNINGS-INVEST-*.md`, `TICKER-MASTER-MIGRATION-*.md`) —
  gleiches Muster, gleiche Groß-mit-Bindestrich-Schreibweise.
* **Überschrift im Dokument selbst:** `# UIQ — Übergabeprotokoll TT.MM.JJJJ →
  TT.MM.JJJJ` (Session-Enddatum → Folgedatum, mit Bindestrich-Pfeil).
* **Kopf-Metadaten direkt darunter:** `**Datum:**`, `**Status:**`,
  `**Zweck:**` — jeweils als eigene Zeile, passend zum Header-Stil der
  übrigen `docs/`-Dokumente dieser Session.
* Dieser PFLICHT-HEADER-Block (inkl. der Punkte 6–8) wird **unverändert** an
  den Anfang jedes neuen Übergabeprotokolls kopiert, vor den eigentlichen
  Session-Inhalt (Stand/Roadmap) — er ist die feste Vorlage, nicht Teil des
  tagesspezifischen Inhalts. Neue Punkte kommen nur hinzu, wenn Axel sie
  freigibt.


# UIQ — Übergabeprotokoll 23.12.2026 → 24.12.2026

**Datum:** 23.12.2026, 07:25 bis 18:20 MEZ.
**Status:** **Eine Produktionsänderung:** neuer, rein beobachtender Job `d26-schatten` im Aggregator-Workflow (ko-aggregator, Merge-Commit `0e173de`, Abnahme Axel 17:56). `market_aggregator.py` und der Job `aggregate` sind unverändert. Arbeitsmanifest 1.4 in Kraft seit 07:57.
**Zweck:** Öffentliche Kurzfassung. Belege, Commits, Prüfberichte und Entscheidungen im privaten Aufgaben-Repository (`docs/UEBERGABE-2026-12-23-DETAIL.md`).

## 1. Arbeitsmanifest

- **Fassung 1.4 in Kraft** (07:57). Grundlage: Rundenanalyse der Prüfrunden bis 22.12. mit Präventionsregeln P1–P8.
- **Entwurf 1.5** (nicht in Kraft): Rolle Gemini, Zweck des Reviews (blockierend nur bei realistischer Wirkung, Ordnung nach Wirkung), sofortige Korrektur offensichtlicher Schwächen, kritischer Pfad vor jeder Konzeptrunde und **§4 Nr. 0 Prioritätscheck** (Axel 18:17). Prüfauftrag noch nicht gestellt.
- **Leitsatz Axel (16:23):** Fehler in Konzeption und Code beseitigen, keinen Beweis durch endlose Review-Schleifen führen; Fortschritt sichtbar machen.

## 2. D26 (kritischer Pfad)

- **Mechanismus belegt:** yfinance bereinigt mit dem Faktor `Adj Close / Close`. Fehlt der bereinigte Schlusskurs in der letzten Zeile, wird die ganze Kurszeile leer, obwohl Datum und Volumen vorhanden sind. Für den jüngsten Handelstag ist der bereinigte Kurs gleich dem unbereinigten.
- **Offene Kernfrage:** Steht in den D26-Zeilen ein unbereinigter Schlusskurs (Fall A) oder nicht (Fall B)?
- **C1, Schattenstufe:** eigener Job nach dem Aggregator-Job, harte Grenze 5 Minuten, nur Leserechte, keine Zugangsdaten. Er lädt für das Referenzsymbol und 20 feste Stichproben-Titel je einmal unbereinigte Daten und zählt nur, wie oft Fall A und Fall B auftreten. Ausgabe nur als Zählwerte, ohne Titelnamen und ohne Kurse. Sechs Prüfrunden (Konzept 1–4, Umsetzung 5–6); Ergebnis freigabefähig mit Hinweisen.
- **Erste Schattennacht:** Nachtlauf 23./24.12. (Referenztag 23.12.). Auswertung am 24.12. vormittags.
- **C2, Reparatur:** Entscheidungsvorlage Fassung 6, **nicht freigegeben**. Kern: Übernahme des Schlusskurses für die letzte Zeile nur unter strengen Bedingungen (jüngste NYSE-Sitzung, auswertbare Angaben zu Dividenden, Aufteilungen und Kapitalgewinn-Ausschüttungen, plausible Kurse), Kennzeichnung im Snapshot und Abgleich im Folgelauf. Der Snapshot des Vortages wird nicht überschrieben. Prüfauftrag erst nach Auswertung von C1.

## 3. Öffentliche Datenhaltung (#166)

- Konzept A1 (ko-aggregator privat) in Fassung 6 abgenommen (16:01). Messtest-Workflow im Aufgaben-Repository auf Pushes nach `main` begrenzt (U-c, gemergt 16:13).
- Abrechnung: Zahlungsart hinterlegt, Budget für Actions ohne Stopp. Erste Kostenmessung 31.12.
- Neu erkannt: Fehlermeldungen von yfinance können Titelnamen in öffentliche Protokolle schreiben. Im Schattenjob abgestellt; für den Aggregator-Job Teil von #166.
- Ruht, bis D26 vorankommt.

## 4. Prozess

- **Prioritätsfehler des Autors:** Der Vormittag ging in #166, obwohl D26 der kritische Pfad war. Konsequenz: Prioritätscheck (Entwurf 1.5, §4 Nr. 0).
- **C1 und C2 zu lange gemeinsam vorgelegt:** Die Prüfrunden drehten sich um C2, während C1 fast fertig war. Nach der Trennung folgten Umsetzung, zwei Prüfrunden und Merge in rund 30 Minuten.
- **Befunde des Reviewers überwiegend echte Fehler:** unter anderem Titelnamen aus Bibliotheksmeldungen, fehlende Aktualitätsregel, fehlende Kapitalgewinn-Ausschüttungen bei ETF.
- **Widerspruch des Autors** zur Wirkung späterer Kapitalmaßnahmen wurde vom Reviewer unter einer Voraussetzung bestätigt, die jetzt Bedingung in C2 ist.

## 5. Offen (Entscheidungen Axel)

1. Auswertung der ersten Schattennacht (24.12.); danach Prüfauftrag C2.
2. Prüfauftrag für Manifest 1.5.
3. Überlegung Axel (18:17): ein Verfahren zur kontinuierlichen Verbesserung nach Art eines Audits, mit Kriterien für den Abbruch von Prüfschleifen („konstruktive Auszeit“).
4. #166: V2 und V4 (Axel), V3 (gesonderte Freigabe), U-a, U-b; Kostenmessung 31.12.
