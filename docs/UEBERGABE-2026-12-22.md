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


# UIQ — Übergabeprotokoll 22.12.2026 → 23.12.2026

**Datum:** 22.12.2026, 18:05 bis 22:32 MEZ. Fortsetzung der Session „Yahoo-Rohabruf / D26“ (`UEBERGABE-2026-12-19.md`, Fortsetzung).
**Status:** **Keine Produktionsänderung.** Nichts im Aggregator aktiviert. Alle drei Arbeitsstränge des Tages sind zurückgestellt: Replay, Weg 2 und Tageskontrolle. Arbeiten nur im privaten Aufgaben-Repository.
**Zweck:** Öffentliche Kurzfassung. Belege, Commits, Prüfberichte und Entscheidungen im privaten Aufgaben-Repository (`docs/UEBERGABE-2026-12-22-DETAIL.md`).

## 1. D26: Beobachtung

- **Muster:** D26 trat genau für die Handelstage 15. bis 18.12.2026 auf, in jedem Lauf dazu. Die Abrufzeit spielte keine Rolle, die Umgebung des Runners war unverändert. Der nächtliche Lauf für R = 21.12. ist wieder unauffällig. Das passt zu einer vorübergehenden Ursache beim Datenanbieter, ist aber **nicht belegt**.
- **Offen:** Fehlte der Schlusskurs schon in der Antwort an den Aggregator, oder ging er bei der Verarbeitung verloren? Die Frage ist unbeantwortet.

## 2. D26: Tageskontrolle (Weg 1)

- **Werkzeug:** Es ist rein lesend und hat die Risikostufe Hoch. Es gibt „D26“ oder „kein D26“ nur aus, wenn der maßgebliche Lauf eindeutig feststeht und erfolgreich abgeschlossen ist. In jedem anderen Fall lautet das Ergebnis „nicht verifiziert“.
- **Prüfungen:** Es gab vier Prüfrunden mit den Fassungen 1.0 bis 1.3. Die letzte Fassung hat 138 Tests, eine Mutationsprobe mit 28 Fehlfassungen und CI im privaten Repository.
- **Zurückgestellt:** Prüfbericht 19 ist wieder nicht positiv. Ein Lauf, der sehr lange in der Warteschlange steht, wird nicht sicher erfasst. Deshalb greift die vorher von Axel gesetzte Abbruchregel.
- **Geplante Aufgabe:** pausiert, nie gelaufen.
- **Ersatz:** Prüfung von Hand bei Bedarf. Das Ergebnis wird als „nicht unabhängig geprüft“ gekennzeichnet.

## 3. D26: Rohantwort festhalten (Weg 2)

- **Vorlage und Konzept:** nicht abnahmefähig beziehungsweise nicht tragfähig.
  - Der zuerst vorgesehene Ablageort war nicht geschützt.
  - Ein privater Speicher mit nachweisbarer Löschung nach 14 Tagen und reinem Schreibzugriff ist mit den geprüften Diensten nicht ohne Weiteres zu haben.
- **Zurückgestellt bis:** D26 erneut auftritt oder Runde 2 abgeschlossen ist. Die Machbarkeitsprobe bleibt als Grundlage erhalten.

## 4. Replay-Werkzeug

Zurückgestellt (Entscheidung Axel, 19:46), nach zwei nicht positiven Prüfberichten.

## 5. Öffentliche Datenhaltung

- Ein lesender Befund zu öffentlich sichtbaren Inhalten liegt im privaten Aufgaben-Repository als offene Abweichung.
- Keine Produktionsänderung.
- Gelöst werden soll das in der geplanten Bereinigung der öffentlichen Datenhaltung vor jeder Testphase.

## 6. Prozess

- **Zwei ungeprüfte Annahmen des Autors** zu Sichtbarkeit und Zugriffsrechten hat der Reviewer jeweils aufgedeckt. Konsequenz: Eigenschaften eines Systems wie Sichtbarkeit, Rechte oder Löschbarkeit werden vor jeder Architekturentscheidung an Primärquelle oder API belegt.
- **Eine falsche Begründung des Reviewers** hat der Autor richtiggestellt: Die Shell des Aggregator-Schritts verschluckt keinen Fehlercode. Der Reviewer hat die Richtigstellung bestätigt.
- **Ein Arbeitsfehler des Autors:** Durch einen versehentlichen `git checkout` war ein nicht gesicherter Stand überschrieben. Er wurde vollständig wiederhergestellt. Konsequenz: Arbeitsstände vor Prüfläufen committen.

## 7. Offen (Entscheidungen Axel)

1. Wiederaufnahme der Tageskontrolle erst nach Behebung des offenen Befunds, erneuter Prüfung, einem kontrollierten Lauf der Aufgabe und einem gekennzeichneten Push-Test. Lauf und Push-Test brauchen eine gesonderte Freigabe.
2. Weg 2 und Replay: Wiederaufnahme nach den oben genannten Bedingungen.
3. Öffentliche Datenhaltung: Behandlung in der geplanten Bereinigung.
