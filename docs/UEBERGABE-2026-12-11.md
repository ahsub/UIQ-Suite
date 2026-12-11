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


# UIQ — Übergabeprotokoll 11.12.2026 → 12.12.2026

**Datum:** 11.12.2026 (Freitag), Session bis ca. 23:00 Uhr MEZ
**Status:** Aggregator **v5.49.0** (Schritt 1 Morning Briefing) ist auf `main`; der erste Produktionslauf mit dieser Version steht noch aus (letzter Lauf des Aggregator-Workflows 11.12., 11:26 UTC, vor dem Merge um 18:42 UTC). Schritt 2 (#112) ist abgenommen und wartet als PR auf die Bereitstellung (Browser zuerst, Aggregator danach). Das **Arbeitsmanifest 1.0** gilt seit heute. Die Tests laufen in ko-aggregator und axel-scanner bei jedem Pull Request nach `main`; im axel-scanner ist ein grüner Lauf für den Merge Pflicht, Administratoren ausgenommen.
**Zweck:** Öffentliche Kurzfassung. Belege, Prüfaufträge und Reviews liegen im privaten Aufgaben-Repository.

## 1. Stand der Repos

| Repository | Branch | Commit | Änderung in dieser Session |
|---|---|---|---|
| ko-aggregator | `main` | `873e4f0` | v5.49.0 (PR #6, Merge `ce49ba9`), Test-Workflow (PR #8, Merge `20d0fb4`); `873e4f0` ist ein automatischer Log-Commit |
| ko-aggregator | `fix-112-briefing-kanonisch` | `ac5eb23` | v5.50.0, PR #7 offen, erst nach Browser v519.2 |
| axel-scanner | `main` | `e2ef9aa` | Test-Workflow (PR #4); Live-Stand laut letzter Live-Prüfung v519.1, in dieser Session kein Upload |
| axel-scanner | `fix-112-briefing-cache` | `55cb4e0` | v519.2, PR #3 offen |
| UIQ-Suite | `main` | — | nur dieses Protokoll |

Im privaten Aufgaben-Repository: PRs #115, #116 und #118 (Arbeitsmanifest) gemergt, #117 (Review-Unterlagen Schritt 2) offen; neue Aufgaben #109–#114 und #119.

## 2. Abgeschlossen

1. **Morning-Briefing-Debugging (Muse, Tag 3):** Zwischenbilanz von Muse unverändert abgelegt und von Claude gegen Code und sechs Archiv-Snapshots vom 08. bis 11.12. geprüft (Prüfbericht im Aufgaben-Repository). Ergebnis je Befund: bestätigt, teilweise geprüft oder nicht geprüft; keine Aussage widerlegt; eine Zahlenabweichung, von Muse eingeräumt. Daraus die Aufgaben #109–#114; #111 und #113 sind bis nach Runde 2 gesperrt.
2. **Schritt 1, v5.49.0** (#109, #114, #88): Bezeichnungen und Einheiten der Faktoren im Briefing-Prompt; relative Komponente beim HY-Spread (`signal_relative`, das bisherige Signal bleibt unverändert); DIX-Proxy nur noch aus der FINRA-Datei mit Vollständigkeits- und Frischeprüfung; der veraltete Rückfallpfad ist entfernt. Fünf Review-Runden, Abnahme durch Axel, gemergt.
3. **Schritt 2 vorbereitet** (#112, „Variante A“): Der kanonische Tagesstand wird einmal geschrieben; spätere oder ungültige Läufe gehen in getrennte Schlüssel. Im Browser gilt ein Cache nur noch für denselben Referenztag. Fünf Review-Runden, Abnahme für Aggregator `ac5eb23` und Browser `55cb4e0`. Regel für Tage ohne kanonischen Stand (Entscheidung Axel): kein Server-Briefing, dafür ein Hinweis in der Oberfläche.
4. **Arbeitsmanifest 1.0** (uiq-tracker `docs/ARBEITSMANIFEST.md`): verbindlich für alle beteiligten KI-Anwendungen und alle Projekte. Entwurf Claude; vier Review-Runden ChatGPT, zwei Analysen Muse; Abnahme Axel für Fassung 0.6. Der Status der bei der Abnahme offenen Befunde steht in `reviews/arbeitsmanifest/ABNAHME.md`.
5. **Tests bei jedem Pull Request nach `main`** in ko-aggregator und axel-scanner (Manifest §6). Der Prüfumfang wird erzwungen, je Repository verschieden:
   - **ko-aggregator:** feste Liste der Testdateien, mindestens 100 bestandene Tests, Skips nur für benannte Tests.
   - **axel-scanner:** Pflichtliste der Testdateien; alle übrigen vorhandenen laufen mit; eine Datei, die nur lokal läuft, muss vorhanden sein. Keine Mindestzahl.
   - **Erster echter Lauf im ko-aggregator rot** (Lauf `48878779818`): Im CI fehlte das Paket `pyyaml`, das lokal installiert war. Nach der Korrektur grün (`48879059578`, laut Laufprotokoll 166 bestandene Tests).
   - **axel-scanner:** grün (`48878783698`).
   - **Pflicht für den Merge:** Im axel-scanner seit heute eingestellt (Axel, Pflicht-Check `tests`; gilt laut GitHub nicht für Administratoren). Im ko-aggregator bis zur Klärung der Produktionsabläufe zurückgestellt (#119).
6. **Rückfrage an den Indexanbieter** (#67): Antwort ausgewertet, Rückfrage mit Freigabe Axels gesendet, im Issue dokumentiert.

## 3. Regeln ab jetzt

- Es gilt das **Arbeitsmanifest 1.0**. Die Ablaufregel `docs/REVIEW-BRIEFKASTEN.md` (Fassung 1.13) bleibt Projektregel (Manifest Anhang A).
- **Patches von Muse** werden nicht unverändert übernommen: Vorschlag, dann Aufgabe, dann Umsetzung durch den Autor, dann Review (bestätigt durch Axel am 11.12.).
- **Vor jedem Prüfauftrag** prüft der Autor den Fehlerkatalog in Anhang A des Manifests.
- **Ein grüner Testlauf ist notwendig, aber nicht hinreichend.** Review und Abnahme Axels bleiben eigene Bedingungen. Ein älterer grüner Lauf gilt nicht für einen später geänderten Stand.

## 4. Termine

- **Sa 12.12.:** Ersten Produktionslauf von v5.49.0 kontrollieren; wenn in Ordnung, #109, #114 und #88 schließen.
- **So 13.12.:** Watchdog-Kontrolle.
- **Mo 14.12.:** axel-scanner #3 auf das aktuelle `main` bringen, grünen Pflicht-Check abwarten; Merge durch Axel, ZIP-Upload v519.2, Live-Prüfung.
- **Di 15.12.:** Nur wenn v519.2 live ist: ko-aggregator #7 auf das aktuelle `main` bringen, `test_briefing_schritt2.py` in die feste Testliste eintragen, grünen Lauf abwarten, Merge durch Axel. Danach den ersten Lauf kontrollieren.

## 5. Offen

1. **#110 (Schritt 3):** Morning-Tearsheet mit nur einem Datenstand; Quellkennung und Wortlaut im Frontend.
2. **#111, #113:** gesperrt bis nach Runde 2.
3. **#107:** Auswertung der Herkunftskennung des Handelstags (Watchdog).
4. **#119:** Optionen für einen Pflicht-Testlauf im ko-aggregator prüfen; danach Entscheidung Axels, Umsetzung als eigene Produktionsänderung.
5. **#117:** Review-Unterlagen Schritt 2 mergen.
6. Den alten Endpunkt im Sync-Worker aufräumen, den Aggregator ab v5.50.0 nicht mehr beschreibt.
7. Feiertagsliste im Client vor Ende 2027 ergänzen (#91).
8. **Messung nach Manifest §9:** Zwischenbilanz nach zehn Änderungen, Entscheidung ab etwa zwanzig.

## 6. Fehler und Korrekturen

- **Arbeitsmanifest §0 Nr. 4 (Claude):** In den Fassungen 0.2 bis 0.4 war der Vorrang grammatisch verdreht („übersteuern sie nicht“). Von Muse gefunden, in Fassung 0.5 berichtigt. Seitdem gehen Gesetz, Plattformregeln und Sicherheitsgrundsätze auch Entscheidungen Axels vor.
- **Prüfauftrag 04 Schritt 2 (Claude):** Er war als „aktualisiert“ versandt, obwohl er unverändert war. Danach berichtigt und erneut versandt.
- **Prüfauftrag 04 Manifest (Claude):** Die Vergleichsbasis war zuerst falsch (Fassung 0.3 statt 0.4); vor der Prüfung korrigiert.
- **Prüfskript ko-aggregator (Claude):** Eine Gegenprobe lief zunächst ins Leere, weil das geprüfte Modul auf dem Branch nicht existiert. Sie wurde mit einem vorhandenen Modul wiederholt und schlug wie erwartet fehl.
- **Lokale Tests als Nachweis:** Der erste echte CI-Lauf war rot (fehlendes Paket), obwohl die lokalen Läufe grün waren. Genau diesen Fall soll Manifest §6 abfangen.
- **Empfehlung zum Pflicht-Testlauf:** Zuerst für beide Repositories empfohlen. Eine Wechselwirkung mit Produktionsabläufen im ko-aggregator fand Claude erst beim Durchsehen der Workflows; deshalb dort zurückgestellt (#119).
- **Dieses Protokoll, Fassung `c75f2d3`:** Nach Review korrigiert. Die Reichweite der Tests war zu weit gefasst, die Prüfumfänge waren für beide Repositories gleich dargestellt, die Ausnahme für Administratoren fehlte, eine Zeitangabe war ungenau, und ein Detail zu den Produktionsabläufen gehört nicht in die öffentliche Fassung.

## 7. Aus dem Entwurf von Muse übernommen, aber nicht geprüft

Muse hat einen Entwurf dieses Protokolls geliefert; Autor bleibt Claude. Übernommen sind nur Punkte, die Claude belegen kann. Folgende Angaben stehen im Entwurf, sind aber **nicht geprüft**:
- Makro-Analyse als eigene Untersuchung in der nächsten Woche (Entscheidung Axels vom 09.12.).
- Muse als vierte Rolle, Ablageort der UIQ-Dokumentation, Umzug in private Repositories (vgl. #90): jeweils offen.
- B7 (Ticker-Bewertung) und Wirksamkeitsnachweis der Korrekturen: offen.

Berichtigt gegenüber dem Entwurf: Die Korrektur von §0 Nr. 4 steht nicht mehr aus, sie ist seit Fassung 0.5 erledigt.
