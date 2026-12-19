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


# UIQ — Übergabeprotokoll 19.12.2026 → 19.12.2026

**Datum:** 19.12.2026 (Samstag); Fortsetzung der Session vom 18.12., ca. 18:00 bis 01:50 MEZ
**Status:** **Eine Produktionsänderung in dieser Nacht:** ko-aggregator v5.52.0 (Abruf-Diagnose, rein beobachtend), gemergt um 01:48 MEZ nach Freigabe von Axel. Der erste Lauf mit v5.52.0 war bei Sessionende noch nicht gestartet. Ein Yahoo-Rohabruf ist **nicht** freigegeben, und es wurde keiner ausgeführt.
**Zweck:** Öffentliche Kurzfassung. Belege, Commits und Entscheidungen im privaten Aufgaben-Repository (`docs/UEBERGABE-2026-12-19-DETAIL.md`).

## 1. Vorbereitung des einzelnen Yahoo-Rohabrufs

- **Ziel:** Ein einziger, eng begrenzter Abruf soll klären, welche Form der Yahoo-Antwort hinter der unvollständigen letzten Tageszeile steckt (Untersuchung A, offene Mechanismen).
- **Entscheidungsvorlage:** Entwürfe 2 bis 4 mit zwei Prüfrunden. Beide Prüfberichte lauteten „nicht bestanden“. Ergebnis der Runden:
  - Vergleichbar ist ein Abruf nur mit den **tatsächlichen** Abfrageparametern eines Nachtlaufs, nicht mit dessen Startzeit.
  - Die Netzwerkkontrolle muss jede tatsächliche HTTP-Übertragung erfassen. Dazu gehören Wiederholungen innerhalb von yfinance und der Netzwerkbibliothek, Weiterleitungen und ein gleichzeitiger Doppelstart.
  - Entscheidend war ein Befund: Aus den Protokollen ließ sich nicht feststellen, welcher der drei Abrufversuche des Aggregators die SPY-Daten geliefert hat. Ein Ersatzversuch nach einer zu kurzen Antwort hinterließ keine Spur.
- **Entscheidung Axel nach §4 Nr. 6a: Weg (a), vollständig weiter prüfen.** Grundsatz, wörtlich: „Wir wollen nicht lediglich einen Yahoo-Rohabruf ermöglichen, sondern einen Abruf, dessen tatsächlicher Ablauf anschließend belastbar belegt werden kann.“
- **Entwurf 4** der Vorlage liegt vor und **ruht**, bis die Diagnose aus Abschnitt 2 am echten Lauf bestätigt ist.

## 2. Produktionsschritt v5.52.0: Abruf-Diagnose

- **Inhalt:** zwei neue Protokollzeilen, sonst nichts:
  - das tatsächlich gebildete Abfragefenster je Abrufblock;
  - für das Referenzsymbol SPY genau eine Audit-Zeile. Sie enthält jeden ausgeführten Versuch (Zeilenzahl, Ergebnis, bei Ausnahme nur die Fehlerart), den ausgewählten Versuch und den Status.
- **Unverändert:**
  - Abrufparameter, Versuchsfolge, Schwelle, Rückgabe;
  - Daten, Scores, Gates, Snapshot, Track Record;
  - keine zusätzlichen Netzwerkzugriffe.
- **Prüfung:** eigene Vorlage, zwei Prüfrunden. Die erste ergab einen Blocker: Die Zeilenzahl ging bei einer Ausnahme nach gelieferter Tabelle verloren. Die zweite ergab „freigabefähig mit Hinweisen“.
- **Nachweise:**
  - 18 neue Tests, darunter Grenzfälle;
  - eine Mutationsprobe mit acht absichtlich falschen Fassungen, alle erkannt;
  - ein direkter Vergleich mit dem bisherigen Code: Rückgabe und Abrufaufrufe identisch, mit Negativkontrolle;
  - die Verträglichkeit mit den Auszugswerkzeugen aus Untersuchung A.
- **CI unter Python 3.11.18:** 203 bestanden, 3 übersprungen, 0 fehlgeschlagen; Versions-Lint grün.
- **Ablauf der Freigaben durch Axel:**
  1. Abnahme der Vorlage;
  2. Nachtrag zur Rückweg-Regel;
  3. Pull Request (ko-aggregator #10);
  4. Merge als Merge-Commit, „jetzt sofort“.
- **Rückweg:** Revert nur mit Axels Ja. Scheitert allein die Lesbarkeit für das Untersuchungswerkzeug, gibt es keinen Revert; dann ruht nur der Yahoo-Pfad.

## 3. Lehren

- Eine Mutationsprobe deckte eine echte Testlücke auf: Eine geänderte Schwelle wäre unbemerkt geblieben. Grenzwerte gehören immer in die Tests.
- Ein Vergleich gegen eine Nachbildung des alten Codes ist schwächer als ein Vergleich gegen den echten alten Code. Beides wird jetzt gemacht.
- Diagnosecode im Abrufpfad muss eigene Fehler abfangen. Sonst kann er den Abruf selbst verändern.
- Ein Vorschlag des Reviewers (Variable über `locals()` prüfen) hätte die Daten eines früheren Versuchs übernommen. Er wurde begründet nicht übernommen, und der Reviewer hat dem zugestimmt.

## 4. Nächste Schritte und offene Punkte

1. **19.12., ca. 11:00 MEZ:** Erinnerung gesetzt. Dann wird der erste Lauf mit v5.52.0 nach den sechs Erfolgskriterien ausgewertet, mit eigenem Prüfauftrag. Es wird kein Lauf manuell ausgelöst.
2. **Danach:** Entwurf 4 der Yahoo-Vorlage zur Prüfung. Anschließend das Abrufskript mit eigenem Prüfauftrag. Erst dann folgt die gesonderte Entscheidung Axels über den Abruf.
3. **Kleiner Folgeschritt:** die neue Testdatei in die feste Pflichtliste der CI aufnehmen. Das ist bewusst nicht im abgenommenen Diff enthalten.
4. **Unverändert offen aus den Vortagen:**
   - Auftrag B (Watchdog);
   - Produktionsschritt C (gesperrt);
   - Client v520 (drei Abnahmekriterien);
   - Makro-Kalender 2027;
   - Voraussetzungen der Schutzstufen;
   - Strategie-Ausgaben als v521;
   - Anfrage an einen Datenanbieter (Versand durch Axel);
   - Forschungspunkte.

---

# UIQ — Übergabeprotokoll 19.12.2026 → 22.12.2026 (Fortsetzung)

**Datum:** 19.12.2026, 16:05 MEZ · **Status:** Arbeit unterbrochen (Nutzungskontingent), Fortsetzung frühestens Dienstag 22.12.2026 · **Zweck:** Stand Yahoo-Rohabruf (#144) und Replay-Gegenprobe

Alle Unterlagen liegen in `ahsub/uiq-tracker`, Branch `entwurf-yahoo-rohabruf` (letzter Stand `d6ce1ea`). Ordner:
- `docs/untersuchungen/`;
- `reviews/yahoo-rohabruf/` (Prüfaufträge und Prüfberichte 04 bis 13, Abnahmen).

## Erledigt am 19.12.

1. **Abrufskript Yahoo-Rohabruf, Version 1.5:** Hinweise aus den Prüfberichten 05 bis 09 umgesetzt. Ergebnis:
   - 221 Tests bestanden, Mutationsprobe 39 von 39 mit vorab festgelegten Tests.
   - Testreihe auf Axels Mac unter Python 3.13.1: 221 von 221.
2. **Abnahme und Abruffreigabe:** Hauptvorlage Entwurf 6.4, Entscheidung Axel 13:42. Ein einziger Abruf für Lauf #433 auf Axels Mac:
   - Erster Start ohne Netzwerkzugriff, Abbruch an der Freigabe.
   - Zweiter Start um 12:48 UTC mit genau einem Chart-Request, bestätigt von Axel um 13:51.
3. **Ergebnis „unauffällig“:** Die Antwort von 12:48 UTC enthielt eine vollständige Zeile für R = 18.12., und yfinance behielt den Schlusskurs unter Python 3.13.1. Die Untersuchungsfrage zum Zustand um 01:04 UTC ist **nicht** beantwortet. Belege:
   - Auswertung Fassung 2, Prüfbericht 10 „bestätigt mit Hinweisen“;
   - Strukturauszug in `yahoo-rohabruf-ergebnis/`.
4. **Hauptvorlage Entwurf 6.5:** neue Restannahme R-9 (`get` oder `cache_get` je nach Uhrzeit; beim Abruf kein Cache-Treffer).
5. **Replay-Gegenprobe unter Python 3.11.18:** Vorlage Entwurf 2 von Axel abgenommen (15:29), Nachtrag 2.1 laut Prüfbericht 13 tragfähig.
   - Werkzeug `rohantwort-replay/replay_rohantwort.py` 1.0 gebaut: 26 Tests, Mutationsprobe 18/18, Probelauf synthetisch.
   - **Prüfbericht 13: „nicht freigabefähig“**, Blocker PB13-1.

## Offen für Dienstag

1. **PB13-1 umsetzen, blockierend:**
   - Die Folge A/B erzwingen: A nur mit Pflichtvergleich gegen den echten Strukturauszug (SHA-256 `ffa86873…`), B nur gebunden an eine gültige, bestandene Ergebnisdatei von A (Eingabe-SHA, A-Auszug-SHA).
   - Getrennte Status für die Gültigkeit eines Laufs und für die Gegenprobe; Negativtests.
2. **Hinweise PB13-2 bis PB13-5:**
   - genau ein Aufruf von `data.py` Z. 217;
   - Test zur Nutzung der Ersatzobjekte für Datum und Uhrzeit;
   - leere Felder statt `null`;
   - Mutationen für fehlende Umleitung auf den lokalen Rechner und falsche Freigabe; Freigabe im Werkzeug ausdrücklich nur technisch.
3. Danach **Prüfauftrag 14**.
4. Nach Freigabefähigkeit eine **gesonderte Entscheidung Axels** für die zwei Läufe auf dem Mac:
   - offline, mit `sudo`;
   - vorher Python 3.11.18 installieren (Homebrew oder pyenv).

## Weiterhin gültig

- Kein weiterer Yahoo-Abruf freigegeben.
- Rohdaten bleiben lokal unter `/Users/Axel/UIQ-Evidence/D26-A2/`.
- Keine Produktionsänderung aus diesen Ergebnissen.
- Auftrag B ist separat, Produktionsschritt C bleibt gesperrt.
- Alle übrigen Sperren laut Pflicht-Header.
