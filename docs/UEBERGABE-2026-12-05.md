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


# UIQ — Übergabeprotokoll 05.12.2026 → 06.12.2026

**Datum:** 05.12.2026 (Samstag), Session bis ca. 21:50 Uhr MEZ
**Status:** Review-Ablauf (Stufe 0) abgenommen und mit drei Aufgaben erprobt; alle drei abgenommen, gemergt und in Betrieb. Sicherheitsmaßnahmen umgesetzt. Die Webanwendung läuft als **v516.1**; `main` in axel-scanner (v519) ist bewusst **nicht** live.
**Zweck:** Öffentliche Kurzfassung. Sicherheits- und Betriebsdetails, Belege und Prüfprotokolle stehen in der privaten Detailfassung `UEBERGABE-2026-12-05-DETAIL.md` im Aufgaben-Repository.

## 1. Stand der Repos

| Repository | Branch | Commit | Änderung in dieser Session |
|---|---|---|---|
| ko-aggregator | `main` | `1b1251a` | zwei Pull Requests (Sync-Worker) |
| axel-scanner | `main` | `3838ae8` | v519; nicht live (§3) |
| axel-scanner | `release-v516-public-auth` | `8084022` | v516.1 = Live-Stand; bewusst nicht nach `main` gemergt |
| momentum-trader-de | `main` | `43b5afd` | ein Pull Request (Finnhub ohne Mock-Daten) |
| ko-sync | `main` | `e5468f3` | als veraltet gekennzeichnet und archiviert |
| UIQ-Suite | `main` | `359c35c` | nur dieses Protokoll |
| ko-modules | — | nicht geprüft | in dieser Session nicht angebunden |

Das private Aufgaben-Repository enthält die Aufgabendokumente, Reviews und die Detailfassung.

## 2. Abgeschlossen

1. **Review-Ablauf (Stufe 0):** Ablaufregel in Fassung 1.9 abgenommen. Autor (Claude) und Reviewer (ChatGPT) tauschen sich über Branches und Review-Dateien im Repository aus; Axel gibt frei. In drei Aufgaben mit neun Review-Runden erprobt.
2. **finnhub-failclosed (momentum-trader-de):** Ohne gültige Datenquelle erscheint eine Fehlermeldung statt erfundener Werte. Konfigurationsdatei aus dem Repository entfernt.
3. **ko-sync-auth (Sync-Worker):** Cloud-Sync nur noch mit serverseitig freigegebenen Zugangsdaten.
4. **uiq-public-auth (axel-scanner, Sync-Worker):** Vier seit Monaten fehlschlagende Datenabrufe korrigiert: Sektor-Kachel auf der Startseite, Sektor-Stärke im Makro-Tab aus den Aggregator-Daten, Datenqualitäts-Hinweis angebunden, Zwischenspeicher für die Marktübersicht greift. Live geprüft.
5. **Sicherheit:** Zugangsschutz für Vorschau-Deployments, Datenschlüssel erneuert, Zugangsdaten für Cloud-Sync und Worker erneuert, veraltetes Worker-Repository von der automatischen Bereitstellung getrennt und archiviert.

## 3. Live-Stand und `main` (axel-scanner)

- Die Webanwendung wird manuell ausgeliefert. Live war bis 05.12. v516 (Stand 03.10.2026).
- `main` enthält seit 01.12. die Prüfstände v517 (SUITE №80) und v518 (SUITE №81), die noch nicht freigegeben sind.
- **Entscheidung Axel:** nur die abgenommene Korrektur live, aufgesetzt auf v516 → **v516.1**.
- Bis zur Freigabe von №80/№81 werden weitere Live-Korrekturen auf `release-v516-public-auth` aufgesetzt und in `main` nachgezogen. Mit der Freigabe geht `main` als Ganzes live.

## 4. Offene Punkte

1. Freigabe von №80/№81 für den Live-Betrieb (Entscheidung Axel); vorher Stand der zugehörigen Prüf-Branches in ko-modules klären.
2. Automatischer Cloudflare-Build für axel-scanner schlägt seit Monaten fehl und ist nicht der Auslieferungsweg: deaktivieren oder reparieren (Entscheidung Axel).
3. Härtung weiterer Worker-Endpunkte (Einzelheiten in der Detailfassung).
4. Widersprüche in KI-Briefings (Volatilitätskennzahlen, Ampelfarbe einer Options-Strategie, Vorzeichen der Kryptowährungen im Makro-Text).
5. Doppelter Speicherort für das KI-Tracking (heute bereinigt, Ursache im Code offen).
6. Track-Record-Abruf in ko-modules scheitert an der Schlüsselprüfung des Sync-Workers (bekannt, zurückgestellt).
7. momentum-trader-de: Mock-Rückfall und Schlüsselablage im Options-Pfad klären, **bevor** Options-Advisor oder komplexe Strategien eingebunden werden (der Code ist derzeit nicht eingebunden); kleinere Textkorrekturen.
8. Toter Code für Markt-Snapshots in axel-scanner entfernen.
9. Server-Proxy für Datenschlüssel (zurückgestellt, Entscheidung Axel).
10. Review-Ablauf als allgemeiner Claude-Skill mit wählbarem Reviewer-Modell (Wunsch Axel).
11. Aus dem Protokoll vom 04.12. unverändert offen: TR-Backup-Prüfung (#59), Merge №82 (#18), Prüfung des regulären Laufs vom 04.12., 43 ungeklärte Punkte, Milestone „Go/No-Go Dezember 2026“, GitHub-Rechte des Reviewers.

## 5. Fehler und Korrekturen

- Annahme „`main` = live“ (Claude) widerlegt; Ursache belegt und als §3 aufgenommen.
- Aussage zum Alpha-Vantage-Code (Claude) zweimal zu pauschal; präzisiert: vorhanden, derzeit nicht eingebunden (§4 Nr. 7).
- Entwurf 1 dieses Protokolls enthielt zu viele Sicherheitsdetails für ein öffentliches Repository; nach Review aufgeteilt in diese Kurzfassung und eine private Detailfassung.
