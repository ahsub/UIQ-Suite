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


# UIQ — Übergabeprotokoll 24.12.2026 → 25.12.2026

**Datum:** 24.12.2026, 06:59 bis 14:30 MEZ (Vormittagssitzung; die Nachmittagssitzung beginnt in einem neuen Chat).
**Status:** Eine Produktionsänderung: Erweiterung des beobachtenden Schattenjobs in `ko-aggregator` (Merge-Commit `9dcd12d`, Abnahme Axel 07:57). `market_aggregator.py` und der Job `aggregate` sind unverändert. Arbeitsmanifest 1.5 in Kraft seit 09:05, globale Fassung G1.2 seit 09:53.
**Zweck:** Öffentliche Kurzfassung. Belege, Commits und offene Entscheidungen im privaten Aufgaben-Repository (`docs/UEBERGABE-2026-12-24-DETAIL.md`).

## 1. D26 (kritischer Pfad)

- **Erste Schattennacht (Referenztag 23.12.):** In der Stichprobe von 21 Titeln fehlten in der letzten Tageszeile bei allen sowohl der unbereinigte als auch der bereinigte Schlusskurs (Fall B). Die bisher geplante Reparatur (Übernahme des Schlusskurses) würde in dieser Lage nicht helfen. Der Snapshot des Nachtlaufs wurde verworfen.
- **Schatten erweitert:** Gezählt werden zusätzlich der letzte Marktpreis aus den Metadaten derselben Antwort, das Volumen der letzten Zeile und der Vergleich mit einer zweiten Quelle. Dazu kommt eine Tagesmessung nach Zeitplan (06:07 und 13:07 UTC). Ausgabe weiterhin nur als Zählwerte.
- **Tagesmessung:** Um 13:25 UTC war noch kein Lauf erfolgt. Ursache nicht geprüft; Zeitplan-Läufe starten bei GitHub häufig verspätet.
- **Reparatur C2:** nicht freigegeben. Neue Fassung erst nach den Messungen.

## 2. Arbeitsmanifest

- **1.5 in Kraft:** Prioritätscheck, Auszeit und Audit, eigenständige Prüfung und Selbstprüfung des Reviewers, Umfangsbudget. Kürzer als 1.4.
- **Globale Fassung G1.2 in Kraft:** projektunabhängiger Initial-Prompt, mit oder ohne Reviewer, auch für nichttechnische Arbeiten.

## 3. Offen

1. Auswertung der Tagesmessung und des Nachtschattens (Referenztag 24.12.).
2. Danach Entscheidungsvorlage C2, Fassung 7.
3. Öffentliche Datenhaltung (#166): nach D26; Kostenmessung am 31.12.
4. Review-Briefkasten an Manifest 1.5 angleichen.
