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


# UIQ — Übergabeprotokoll 18.12.2026 → 19.12.2026

**Datum:** 18.12.2026 (Freitag), Tagessession ca. 05:15–18:00 MEZ
**Status:** Keine Produktionsänderung. Untersuchung A zur unvollständigen letzten Tageszeile ist abgeschlossen und abgenommen („freigabefähig mit Hinweisen“), der Pull Request im privaten Aufgaben-Repository ist nach Freigabe von Axel gemergt. Der nächste Nachtlauf war bei Sessionende noch nicht ausgewertet.
**Zweck:** Öffentliche Kurzfassung. Belege, Commits und Entscheidungen im privaten Aufgaben-Repository (`docs/UEBERGABE-2026-12-18-DETAIL.md`).

## 1. Ausgangslage am Morgen

- Auch der Nachtlauf für den Handelstag 17.12. wurde vom Server abgelehnt. Seit dem 15.12. sind es damit vier abgelehnte Läufe an drei Handelstagen. Das Register der Datenqualität ist nachgetragen.
- Entscheidung Axel: Die Beobachtung zum Watchdog bleibt **unbelegt**. Es gibt zwei getrennte Untersuchungsaufträge: **A** (Ursachen der unvollständigen Tageszeile, erteilt) und **B** (Watchdog, nur Entwurf). Keine Änderung an Produktionscode oder Schutzregeln allein wegen dieser Beobachtung.

## 2. Untersuchung A: Ergebnis

- **Belegbasis:**
  - alle 87 Aggregator-Läufe vom 06.10. bis 18.12.;
  - die Rohbelege, unverändert und mit Prüfsummen, lokal bei Axel außerhalb jedes Repositorys;
  - im Repository nur ein streng begrenzter Auszug ohne Symbolnamen (außer SPY) und ohne Marktwerte.
- **Unser Code und die Laufumgebung** waren zwischen dem letzten sauberen und dem ersten betroffenen Lauf unverändert: gleicher Code, gleiche yfinance-Version, gleiches Runner-Image. Der einzige Paketwechsel (urllib3) liegt nicht im Abrufweg der Kurse.
- **Die Uhrzeit allein erklärt den Befund nicht.** Seit dem 15.12. sind auch Läufe Stunden nach Börsenschluss betroffen. Zuvor waren Läufe zur selben Uhrzeit sauber.
- **Mögliche Mechanismen in yfinance:** Es gibt mindestens vier Wege, auf denen yfinance aus bestimmten Formen der Yahoo-Antwort genau das Fehlerbild erzeugt: eine letzte Tageszeile mit Datum, aber ohne Schlusskurs. Darunter sind Fälle, in denen ein vorhandener Schlusskurs bei der Aufbereitung verworfen wird. Am echten Code von yfinance 1.5.2 ist das mit erfundenen Daten bestätigt. **Welcher Weg in den betroffenen Läufen wirkte, ist nicht nachgewiesen.** Dazu müsste eine Yahoo-Rohantwort angesehen werden, und dieser Weg ist gesperrt.
- **Nebenbefund:** In Läufen mit diesem Befund trägt die Datumsangabe der Webseite den neuen Tag, die Kurse stammen aber vom Vortag. Das ist eine Folgerung aus dem Code; ein beobachteter Fall liegt nicht vor.
- **Abnahme durch Axel** am 18.12. nach acht Prüfrunden. Vier Vorbehalte zur Nachweisgüte bleiben offen. Sie betreffen die unabhängige Reproduktion durch den Reviewer, nicht die technische Erfüllung. Die Abnahme ist **keine** Freigabe gesperrter Prüfwege und **keine** Implementierungs- oder Produktionsfreigabe.

## 3. Prüfprozess

- Die Eskalationsregel des Arbeitsmanifests (§4 Nr. 6a) wurde mehrfach erreicht. Axel hat jeweils den Weg „weiter prüfen, eng begrenzt“ gewählt.
- Die meisten Runden betrafen nicht das Ergebnis, sondern die Absicherung der Auszugswerkzeuge.
- Lehre für künftige Untersuchungen: Erkennungsregeln aus dem Code ableiten, nicht aus beobachteten Daten; jede Erkennung auf die ganze Zeile beziehen; bei Unsicherheit streng entscheiden („fail-closed“).
- Testläufe liegen jetzt als Ausgabedateien mit Exit-Code vor. Der Reviewer kann Skripte nicht selbst ausführen.

## 4. Offene Punkte

1. **Einzelner Yahoo-Rohabruf** zur Unterscheidung der Mechanismen: **keine Freigabe.** Als nächster Entscheidungspunkt wird ein eng begrenzter Prüfauftrag vorbereitet. Er legt Frage, zulässigen Abruf, gespeicherte Daten, Ausschlüsse und Unterscheidungskriterien fest. Daraus folgt keine Freigabe weiterer Abfragen.
2. **Auftrag B (Watchdog):** eigener Prüfauftrag, eigene Belegkette, eigenes Abnahmeurteil.
3. **Produktionsschritt C:** gesperrt, bis Umfang, Rückfallweg, erwartete Wirkung und unabhängige Erfolgskriterien vorliegen und Axel ausdrücklich freigibt.
4. **Client v520:** Drei Abnahmekriterien sind weiter offen, solange der Server keinen gültigen Tagesstand annimmt.
5. **Aus den Vortagen weiter offen:**
   - Makro-Kalender 2027;
   - Voraussetzungen der Schutzstufen;
   - Strategie-Ausgaben als v521;
   - Anfrage an einen Datenanbieter (Versand durch Axel);
   - Forschungspunkte.
