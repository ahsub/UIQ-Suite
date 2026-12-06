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


# UIQ — Übergabeprotokoll 06.12.2026 → 07.12.2026

**Datum:** 06.12.2026 (Sonntag), Session bis ca. 19:15 Uhr MEZ
**Status:** Die Webanwendung läuft als **v519** (= `main` in axel-scanner, mit №80/№81 und der Korrektur uiq-public-auth); `main` und Live-Stand stimmen wieder überein. Der fehlschlagende Cloudflare-Build ist getrennt. Diagnose zu №85 dokumentiert, Review-Auftrag zur Auslöser-Entscheidung abgenommen (nur Planung).
**Zweck:** Öffentliche Kurzfassung. Belege, Prüfsummen und Betriebsdetails stehen in der privaten Detailfassung `UEBERGABE-2026-12-06-DETAIL.md` im Aufgaben-Repository.

## 1. Stand der Repos

| Repository | Branch | Commit | Änderung in dieser Session |
|---|---|---|---|
| axel-scanner | `main` | `3838ae8` | unverändert; seit 06.12. live (v519) |
| axel-scanner | `release-v516-public-auth` | `8084022` | nicht mehr benötigt, zum Löschen vorgemerkt |
| axel-scanner | `impl-82-eingabe-begriffe` | `33c9030` | unverändert; Versionskollision (§4 Nr. 1) |
| ko-modules | `main` | `6fabca4` | unverändert (ko-prompts 2.56.1), nur gelesen |
| ko-aggregator | `main` | `44dfde5` | unverändert, nur gelesen |
| UIQ-Suite | `main` | `e3657db` | nur dieses Protokoll |

Im privaten Aufgaben-Repository: Betriebsnachweis v519, Nachtrag zur Detailfassung vom 05.12., Aufgabe `uiq-ausloeser-85` mit fünf Review-Runden.

## 2. Abgeschlossen

1. **v519 live (№80/№81 und uiq-public-auth).** Entscheidung Axel nach Abstimmung mit dem Reviewer. Vorbedingungen erfüllt: Pin von `ko-prompts.js` liegt auf `main` von ko-modules; nach dem Upload Prüfsummen, Versions-Tag, geladener ko-prompts-Stand 2.56.1, alle Abrufe beim Sync-Worker erfolgreich. „Beste Chancen“ bleibt bis U-10a gesperrt und zeigt beim Aufruf den vorgesehenen Fehlerzustand. Webanwendung und nächtlicher Digest nutzen damit wieder dieselben Prompts.
2. **Ursache der Abweichung zwischen `main` und Live-Stand geklärt.** Das Projekt, das die Webseite ausliefert, ist nicht mit Git verbunden; live ist nur, was manuell hochgeladen wird. Der fehlschlagende Build gehörte zu einem ungenutzten Worker und ist jetzt von Git getrennt (Worker selbst erhalten). Die Angabe im Protokoll vom 02.12., v518 sei ausgeliefert worden, traf nicht zu.
3. **Diagnose zu №85 (Auslöser des Aggregator-Laufs).** Zwei Auslöser sind aktiv: der GitHub-Zeitplan und ein Watchdog-Worker, der einzige externe Auslöser per `workflow_dispatch`. Die bereitgestellten Watchdog-Zeitpläne weichen in den Uhrzeiten vom Repository ab. Die Plattform zählt Wochentage ab 1 = Sonntag, auch in der Repository-Konfiguration. Bereitgestellt sind zwei Watchdog-Zeitpläne: einer läuft Sonntag bis Donnerstag (gegenüber dem GitHub-Zeitplan Montag bis Freitag um einen Tag versetzt), der andere Sonntag bis Freitag (zusätzlich sonntags). Ein Kommentar in der Repository-Konfiguration („Mo-Fr“) ist falsch; der dortige Ausdruck bedeutet Sonntag bis Donnerstag. Der GitHub-Zeitplan startete in der letzten Woche 5–23 Stunden verspätet; die Session-Schranke aus №85 greift.
4. **Review-Auftrag `uiq-ausloeser-85`** in fünf Runden abgenommen, als Grundlage für eine rein lesende Nachweisphase (Phase 0). Keine Entscheidung zwischen den Optionen, keine Umsetzung.
5. **Vorprüfung №82/№84** (nur lesend): Eine Änderung der EIC-Prompts berührt die Auswertung von Runde 2 nach Code und Protokollen nicht (nicht durch Lauf getestet).

## 3. Auslieferung (gilt ab jetzt)

- Auslieferung der Webanwendung nur per manuellem ZIP-Upload (`index.html`, `help.html`) durch Axel, danach Live-Prüfung mit Prüfsummen und Prüfskript.
- Ein Merge nach `main` in axel-scanner ist **kein** Deployment.
- Die Regel „Live-Korrekturen auf `release-v516-public-auth`“ vom 05.12. entfällt; Korrekturen setzen wieder auf `main` auf.

## 4. Offene Punkte

1. **№82 bis live (nächste Aufgabe):** Branches in ko-modules (Fast-Forward möglich), UIQ-Suite und axel-scanner zusammenführen. Der axel-scanner-Branch bezeichnet sich als „v519“ und muss auf das aktuelle `main` gesetzt und als **v520** neu nummeriert werden; eigener Review, danach Upload und Live-Prüfung. In `ABNAHME-82-2026-12-02.md` ist der Satz „Merge von axel-scanner ist zugleich Deployment“ zu korrigieren.
2. **№84:** Belegregeln auch in den EIC-Zweigen. Gesperrt bis nach Runde 2; über eine Aufhebung entscheidet Axel nach №82, nach Gegenlesen durch den Reviewer.
3. **№85 Phase 0:** Nachweise N1–N6 (nur lesend) nach `uiq-ausloeser-85`; danach Entscheidung über den maßgeblichen Auslöser. Batch-Protokoll und Korrektur-Archiv folgen als eigene Aufgaben.
4. Falschen Wochentags-Kommentar in der Watchdog-Konfiguration korrigieren (eigener Punkt, sinnvoll mit Phase 1 von №85).
5. Review-Ablauf als allgemeiner Claude-Skill mit wählbarem Reviewer-Modell (Wunsch Axel).
6. Unverändert aus dem Protokoll vom 05.12.: Widersprüche in KI-Briefings; doppelter Speicherort für KI-Tracking; Track-Record-Abruf in ko-modules; Options-Funktionen in momentum-trader-de; toter Code für Markt-Snapshots; Branch-Bereinigung; weitere technische Folgepunkte (Detailfassung).

## 5. Fehler und Korrekturen

- Protokoll vom 02.12.: Auslieferung von v518 behauptet, tatsächlich nur gemergt (Ursache §2 Nr. 2).
- Diagnose №85 (Claude): Wochentagsverschiebung zunächst gegenüber dem Repository statt gegenüber dem GitHub-Zeitplan angegeben; korrigiert nach Review dieses Protokolls.
- Review-Auftrag №85 (Claude): ein Lauf zur Freitagssitzung irrtümlich als nicht gestartet geführt (falscher Wochentag); durch den Reviewer gefunden und in zwei Runden korrigiert. Tatsächlich ist im geprüften Zeitraum jeder fällige Zeitplan-Lauf gestartet, teils stark verspätet.
