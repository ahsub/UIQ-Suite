# Investment-Suite — Dachdokument


**Version:** 4.55
**Stand:** 03.12.2026
**Ablage:** `ahsub/UIQ-Suite/SUITE.md` (Single Source; Kopie in ko-aggregator/docs ist Verweis-Stub)
**Geltung:** Verbindlich für alle Suite-Module. Bei Widerspruch zwischen diesem Dokument und einer Modul-STRATEGIE gilt: Grundgesetze und Konsistenz-Standards aus SUITE.md schlagen Modul-Regeln; fachliche Modul-Spezifika bleiben Sache der Module.
**Fortschreibung:** Claude, versioniert, analog den Modul-Strategiedokumenten.

> **✅ CODEFREEZE UIQ AUFGEHOBEN (Axel, 28.09.2026; bestätigt 29.09.2026).** Der folgende Text ist der historische Wortlaut (Freeze 26.09.–28.09.2026);
> ~~**AKTIVER CODEFREEZE UIQ (seit 26.09.2026, Axel-Entscheidung) — bis Abschluss Audit №72 A1.**~~
> Eingefroren: jede verhaltensändernde Änderung am **Scoring-, Prompt- und Output-Pfad** (Strategie-Scores im Aggregator, `ko-prompts.js`, Public-Ausgaben in `index.html`, KI-Worker, Digest-Generierung) — u. a. STRATEGIEPRINZIP-Fix, B1, B2, B2b aus `UEBERGABE-2026-09-26.md` — sowie der Baubeginn von №69 und №71.
> Ausgenommen (Axel, 26.09.2026): reine Infrastruktur ohne Bezug zur Scoring-Frage — FIN-Shard/Merge-Entkopplung, Runner-Pin `ubuntu-24.04` (Frist vor 19.10.2026), Watchdog-/cron-trigger-Zeitsteuerung. Dafür gelten weiter „eine Produktionsänderung pro Nacht“ und der separate Freeze bis nach dem Telefonat am 28.09.
> Erlaubt: rein lesende Audit-/Diagnose-Skripte ohne Wirkung auf Produktivpfade (Grundgesetz #9), Dokumentation, Recherche; kritische Produktionsbugs nur als dokumentierte Ausnahme.
> Unberührt: die täglichen Aggregator-Läufe und der Digest laufen weiter (Track-Record-Kontinuität).
> Aufhebung: durch Axel, sobald das Abnahmekriterium von №72 A1 erfüllt ist (Invarianten-Prüfer mit erster Regel `SEPA_TEMPLATE_52W` läuft, ARM-Ursache klassifiziert, Fixture eingefroren).


## 0. UIQ-Leitprinzip (verbindlich, schlägt alle anderen Abschnitte)

### Die Mission

> **UIQ unterstützt Investoren dabei, in jeder Marktphase die zu ihrer persönlichen Situation passende Investmentstrategie zu finden und vermeidbare Fehler zu reduzieren – nicht indem es Entscheidungen ersetzt, sondern indem es den Entscheidungsprozess verbessert.**

UIQ ist kein Aktien-Finder, kein Rendite-Maximierer, kein Signal-Generator. UIQ ist ein **Fehler-Reduzierer**. Zuerst die großen, vermeidbaren Fehler reduzieren — dann erst nach zusätzlicher Rendite suchen.

> *"Regel 1: Verliere kein Geld. Regel 2: Vergiss Regel 1 nicht."* — Warren Buffett

### Das diagnostische Entscheidungssystem

> UIQ ist ein diagnostisches Entscheidungssystem, das Marktzustand, Anlegerprofil und Handelsstrategien miteinander verbindet, um Investoren dabei zu helfen, bessere und risikoärmere Entscheidungen zu treffen.

UIQ entscheidet über drei Dinge — in dieser Reihenfolge:

```
1. OB gehandelt werden sollte.
2. WIE gehandelt werden sollte.
3. WAS gehandelt werden sollte.
```

**Die Reihenfolge ist Architektur, nicht Konvention.** Gate 1 (Ob) ist ein echter Filter: wenn der Marktkontext gegen aktives Handeln spricht, werden Gate 2 und 3 nicht geöffnet. Die stärkste Aussage, die UIQ machen kann, ist manchmal eine leere Liste.

### Interne vs. öffentliche Beschreibung (ergänzt 29.08.2026, externe Rechtsberatung — Regulatory/Architecture Review SUITE.md 4.24)

Die OB/WIE/WAS-Formulierung oben ist als **interne Architekturphilosophie unverändert gültig** — sie beschreibt korrekt, wie die Decision Pyramid funktioniert, und wird intern (Code-Kommentare, Entwicklungsdokumente, Claude-Sessions) so verwendet. Für die **öffentliche Beschreibung von UIQ** (Marketing, Onboarding, Legal Briefing) gilt jedoch eine bewusst andere, regulatorisch sauberere Formulierung derselben Architektur:

> **UIQ strukturiert die Entscheidungsfindung des Nutzers, indem es Marktkontext, Strategiekriterien und Wertpapiermerkmale systematisch zusammenführt. Die Entscheidung über eine konkrete Transaktion verbleibt vollständig beim Nutzer.**

Das ist keine inhaltliche Verwässerung — es beschreibt präziser, was UIQ tatsächlich tut, ohne die Sprache eines Investment-Decision-Systems zu verwenden, die ein Jurist bei einem BaFin/ESMA-Review aufmerksam liest. **Design-Prinzip, ab sofort verbindlich für jede Public-Formulierung:** UIQ analysiert, gewichtet, vergleicht und begründet — es soll nie den Eindruck erzeugen, es habe für den Nutzer entschieden. "UIQ hat für dich entschieden" ist in keinem Public-Kontext eine zulässige Selbstbeschreibung, auch nicht sinngemäß.

### Die Design-Regel (fast heilig)

Jede neue Funktion muss genau eine dieser drei Fragen beantworten:

1. Hilft sie, **den Markt besser zu verstehen?**
2. Hilft sie, **die richtige Strategie auszuwählen?**
3. Hilft sie, **Fehler zu vermeiden?**

Wenn keine dieser drei Fragen mit Ja beantwortet werden kann — kommt die Idee nicht ins Produkt, oder muss heraus.

### Die UIQ Decision Pyramid

UIQ ist ein vollständiger Investmentprozess in sieben Ebenen — kein Scanner, kein Chart-Tool:

```
Ebene 1 · MARKT        → Ist der Markt heute gesund?
Ebene 2 · STRATEGIE    → Welche Strategien passen heute?
Ebene 3 · INVESTOR     → Welche Strategie passt zu mir?
Ebene 4 · UNDERLYING   → Welche Titel erfüllen die Bedingungen?
Ebene 5 · TRADE        → Wie steige ich ein?
Ebene 6 · MANAGEMENT   → Wie verhalte ich mich, wenn sich der Markt ändert?
Ebene 7 · LERNEN       → War die Entscheidung richtig?
```

Fehler auf Ebene 1 propagieren durch alle sechs weiteren Ebenen. Oben ist wichtiger als unten.

### Der Erfolgsmaßstab

> *„UIQ hat mich nicht reich gemacht. Aber es hat mich mehrfach davor bewahrt, in den falschen Markt mit der falschen Strategie einzusteigen."*

Das ist ein Schutz-Versprechen, kein Rendite-Versprechen.

---

## 1. Zielbild: Der geschlossene Anlegerzyklus (3 + 2)

Die Suite bildet den vollständigen Lebenszyklus eines selbstentscheidenden Privatanlegers ab — jedes Modul besetzt genau eine Phase, kein Modul überlappt:

| Phase | Modul | Repo | Status |
|---|---|---|---|
| **Entscheiden** | UnderlyingIQ — Regime → Strategie → Underlying → Instrument | `ko-aggregator` (App: `axel-scanner`) | Produktiv (underlyingiq.com) |
| **Bewirtschaften** | Premium Options — steuerbewusster Options-Doktor | `premium-options` | Sanierung (P1) vor Publikation |
| **Abrechnen** | Refundex — Anlage KAP + Quellensteuer-Rückholung | `refundex` | Öffentliche Beta |
| **Bilanzieren** | DepotIQ *(Arbeitstitel)* — Strategie-Bilanz netto EUR nach Steuer, Risiko-Cockpit; die Rückkopplung, die den Zyklus schließt | — | Zukunftsprojekt, hohe Prio |
| **Vorsorgen** | Ruhestandsmodul — Entnahmeplanung | — | Zukunftsprojekt, hohe Prio; StBerG-sensibelstes Modul der Suite, eigenes Gate zwingend |

**Der Kreislauf-Gedanke:** Bilanzieren füttert Entscheiden — die ehrliche Netto-EUR-Bilanz je Strategie ist der Input für die nächste Strategie-Router-Entscheidung. Erst mit DepotIQ wird aus der Werkzeugkiste ein lernendes System.

**Architektur-Visualisierung (10.08.2026):**

![UIQ-Suite Gesamtarchitektur](docs/images/uiq_suite_gesamtarchitektur.svg)

Die fünf Module als Pipeline über einer gemeinsamen Datenbasis — Farbe/Rahmen zeigen den aktuellen Status (aktiv/Wartung/pausiert/gefroren) gemäß der Prioritäten-Wirbelsäule (Abschnitt 4). Detailansichten der beiden aktiven Kern-Repos, jeweils als V2-Zielbild (Entwurf, kein Bau begonnen — Details in `docs/OPTIONSMODUL-ARCHITEKTUR.md` §9 bzw. `refundex/docs/ROADMAP.md` 2.18):

![UIQ V2 Architektur](docs/images/uiq_v2_architektur.svg)

![Refundex V2 Architektur](docs/images/refundex_v2_architektur.svg)

**Funnel-Strategie (Axel + Claude, 16.07.2026 — strategische Klarstellung, hohe Architektur-Relevanz):** UIQ und die tieferen Suite-Module verfolgen bewusst unterschiedliche Zielgruppen-Logiken, die nicht vermischt werden dürfen:

- **UIQ = breiter, broker-unabhängiger Einstiegspunkt.** Muss für jeden Nutzer funktionieren, unabhängig vom Broker — das ist der Kern seines eigenständigen Werts als "Tipp-Geber für gute Trades", auch für Nutzer, die keine IBKR/CapTrader/Lynx-Kunden sind.
- **Refundex/Premium Options = IBKR-spezifischer Mehrwert-Hebel.** Durch Flex-Query-Integration (IBKR/CapTrader/Lynx-Broker-Export, enthält alle steuerlich relevanten Transaktionsdaten vollständig und autoritativ vom Broker) entsteht ein Anreiz, überhaupt diese Broker-Plattformen zu nutzen oder dorthin zu wechseln — nicht weil UIQ das verlangt, sondern weil die *anderen* Module dann zusätzlichen, spürbaren Mehrwert liefern. Im Kern eine Funnel-Logik: UIQ zieht breit an, die Tiefe der Suite wird zum Bindungs-/Wechselargument für eine bestimmte Broker-Wahl.
- **Datenfluss-Konsequenz:** Flex Query ist die autoritative externe Datenquelle für alles Trade-/Steuerbezogene — kein UIQ→Refundex- oder UIQ→Premium-Options-Datenexport nötig oder gewünscht. Jedes Modul, das Trade-Daten braucht, liest direkt aus Flex Query, nicht über ein anderes Suite-Modul vermittelt.
- **Architektur-Regel (verbindlich, ergänzt Grundgesetz #1):** UIQ darf niemals eine harte Abhängigkeit von Flex Query oder anderen IBKR-spezifischen Datenquellen für seine Kernfunktionen bekommen — das würde die "funktioniert für jeden, unabhängig vom Broker"-Eigenschaft zerstören, die den strategischen Wert als breiter Einstiegspunkt ausmacht. Jede IBKR-spezifische Tiefe (echtes Positions-Tracking, Flex-Query-Anbindung, Broker-Transaktionshistorie) gehört ausschließlich in Refundex/Premium Options, niemals in UIQ. Konkret für die Phasengrenze Entscheiden/Bewirtschaften: UIQs Options Desk bleibt bei broker-agnostischen Strategie-Vorschlägen (Kandidatenfindung, KI-Einschätzung) — Premium Options ist der Ort für den realen, broker-spezifischen Positions-Lebenszyklus (Rollen, Steueroptimierung über die Haltedauer, Flex-Query-basiertes Tracking). Claude-Pflicht: aktiv warnen, falls künftige UIQ-Erweiterungen (z.B. weiterer Ausbau des Options Desk) in Richtung echter Positionsführung/Broker-Anbindung driften.

---

## 2. Suite-Grundgesetze (konsolidiert, für alle Module verbindlich)

1. **Streng-modularer Aufbau.** Kein Modul kennt Interna eines anderen; Austausch nur über definierte Kontrakte (JSON-Schemata, ko-* Suite-Module). Fachlogik, die zwei Module brauchen, lebt in genau **einem** Suite-Modul.
2. **ES6-Zielarchitektur.** Neuer Code ausschließlich ES6-konform (const/let, Arrow Functions, zentrale String-Objekte, keine Inline-Handler, JSDoc). Monolithen werden schrittweise migriert, nie big-bang.
3. **80/20-Vorbehalt.** Jedes Feature nur, wenn ≤ 20 % Aufwand ≥ 80 % Nutzerwert liefern. Randfälle werden dokumentierte Grenzen, keine Features.
4. **No-Hallucination auf allen Ebenen.** Zahlen entstehen deterministisch aus Daten + belegten Konstanten (GZ, Norm, Preisliste mit Standdatum). KI erklärt und formuliert — sie rechnet, schätzt und zitiert nie ohne Quelle. Näherungen sind sichtbar markiert (~). Gilt auch fürs Marketing („verifiziert" nur nach echtem Lauf). **Ergänzt 29.08.2026:** Gilt auch für Validierungssprache — "wissenschaftlich validiert" oder ein Backtest-Ergebnis als "Beweis" der Systemqualität sind nur zulässig, wenn tatsächlich eine externe wissenschaftliche Validierung stattgefunden hat. Bis dahin: "wissenschaftlich dokumentierte Methode", "empirisch getestetes Modell" oder "historisches Testergebnis unter definierten Modellannahmen" — nie "Beweis" oder "validiert" ohne diesen Beleg.
5. **Compliance by Design im Public-Bereich.** Je Modul die einschlägige Schranke: WpHG/BaFin (UIQ, PO — Public/EIC-Split, „Statistische Kontext-Analyse"), StBerG (Refundex, PO, künftig Ruhestand — Rechenwerk mit Szenarien nebeneinander, nie Ratschlag). Empfehlungssprache existiert ausschließlich hinter dem EIC-PIN.
6. **Datensouveränität.** Browser-first; Depot- und Steuerdaten verlassen den Rechner des Nutzers nicht. Kein Suite-Server hält Nutzerdaten.
7. **Belegkette.** Jeder ausgewiesene Wert ist rückführbar auf Datenzeile, Modul und Rechts-/Datenquelle.
8. **Governance-Muster.** Jedes Modul führt `docs/STRATEGIE.md` + `docs/ROADMAP.md` (versioniert, Fortschreibung Claude), Entscheidungen laufen durch den Vier-Fragen-Filter (Belegkette / 80-20 / ES6-Modularität / Compliance). Deploy nach Zwei-Vorgänge-Prinzip: GitHub = Quellcode, Cloudflare-Pages-Zip = Publikation.
9. **Debug-Protokoll ("Never guess, always correctly diagnose").** Bei jedem
   unerwarteten Verhalten — Laufzeit-Bug, Validierungs-/Compliance-Fehlschlag,
   KI-Output-Abweichung — gilt zwingend: **IMMER zuerst die tatsächliche
   Ursache sichtbar machen (Log, Diagnostic, Rohdaten-Vergleich), dann Code
   anfassen. Kein Fix ohne bewiesene Root Cause.** Weder Claude noch Axel
   tippen Code-Änderungen ins Blaue — ein fachlich begründeter, aber
   unbelegter Fix ist eine Hypothese, keine Lösung, und wird auch so benannt.
   Schlägt ein begründeter Fix beim Live-Test fehl, ist die nächste Aktion
   **Instrumentierung**, nicht ein zweiter Blindschuss. Herleitungen: (1)
   Strategie-Ampel-Farb-Diskrepanz (v354–v364, 4 Fehlversuche) — die korrekte
   Root-Cause (`ko:regimeChanged` nicht dispatched nach `calcStrategyGates()`)
   war erst nach explizitem Console-Diagnostic sichtbar. (2) `ko-prompts.js`
   top3-ticker-konsistenz-Validierung (22.09.2026, drei Fehlversuche in Folge)
   — v2.54.1 (Fettdruck-Anweisung für Ticker) war fachlich begründet, schlug
   aber live fehl; erst reines Diagnose-Logging
   (`generate_public_recommendations.js` v1.17, keine Verhaltensänderung)
   deckte die tatsächliche Ursache auf — fett geschriebene Markdown-
   Überschriften brachen die Ticker-Extraktions-Regex (v2.54.2) — danach
   griff der gezielte Fix nachweislich.
10. **Sync- und Versionierungs-Pflicht (Mehrfach-Session-Schutz).** Vor jeder Code-Änderung an einer bereits versionierten Datei: **zuerst `git fetch`/`git log origin/main` gegen den lokalen Stand prüfen**, nie blind auf einem möglicherweise veralteten lokalen/Kontext-Stand weiterarbeiten. Jede geänderte Datei bekommt zwingend im selben Schritt: (a) einen neuen Versions-Header/Meta-Tag, (b) einen Changelog-Eintrag nach bestehendem Muster, (c) bei CDN-Hash-gepinnten `ko-modules`-Dateien die sofortige Aktualisierung des Pins in `index.html` — **nicht** als separater, später nachzuholender Schritt. Herleitung: 27./28.08.2026 — gleich zweifach in derselben Sitzung durch versäumten Pin-Sync (`ko-market-state.js`, `ko-prompts.js`) live 401er bzw. reaktivierte Sicherheitslücken ausgelöst; zusätzlich eine Versionsnummern-Kollision (v482 zweifach vergeben), weil frühere Änderungen derselben langen Sitzung außerhalb des sichtbaren Kontexts lagen und nicht gegen `origin/main` geprüft wurden, bevor weitergearbeitet wurde.
11. **Analyse/Execution-Trennung (ergänzt 29.08.2026, externe Rechtsberatung).** Verbindlich für jedes Modul mit Optionsbezug (UIQ Options Desk, Premium Options): UIQ liefert ausschließlich die linke Spalte, niemals die rechte — die Trennung ist Architektur, nicht Textkosmetik:

    | UIQ | Broker |
    |---|---|
    | Strategie-Fit | konkrete Option |
    | DTE-Bereich | exaktes Expiry |
    | qualitative Strike-Nähe | konkreter Strike |
    | geschätztes Prämienniveau (nur qualitativ, s. UIQ-REGULATORY-LANGUAGE-SPEC.md §1.6) | Bid/Ask |
    | regelbasierte Roll-Logik (nur EIC) | tatsächlicher Roll |
    | Underlying-Analyse | Delta |
    | Underlying-Risikoanalyse | PoP |
    | Markt-/Regimeanalyse | Break-even |
    | Kandidatenranking | Order |
    | Risikohinweise | Assignment Risk |

    Diese Tabelle ist die verbindliche Prüfmatrix für jedes neue Options-Feature (analog zum Vier-Fragen-Filter aus Grundgesetz #8) — ein Feature, das eine rechte-Spalten-Größe produziert oder in Aussicht stellt, kommt nicht ins Public-Produkt. Details und Sprachregeln: `docs/UIQ-REGULATORY-LANGUAGE-SPEC.md`.

---

## 3. Konsistenz-Standards — „wie aus einem Guss"

Konsistenz ist Governance, nicht Geschmack: Divergenz entsteht, wo es keine verbindliche Quelle gibt. Deshalb gilt für vier Ebenen das **Single-Source-Prinzip** — je Ebene existiert genau eine Quelle, alle Apps konsumieren sie.

### 3.1 Terminologie-Standard (eine Sprache)

Ein zentrales, versioniertes **Suite-Glossar** definiert jeden fachlichen Begriff genau einmal — Bezeichnung, Definition, ggf. verbotene Alt-Bezeichnung:

| Begriff (verbindlich) | Definition | Verboten/Altlast |
|---|---|---|
| atmna-Systematik | Stillhalter-Regelwerk (Checkliste, 3-Stufen-Roll) | „Ludwig" (Namensrecht; UIQ bereinigt, PO offen → P1.1) |
| Statistische Kontext-Analyse | Public-Output aller Analyse-Features | „Handlungsempfehlung", „Empfehlung" (nur EIC) |
| EIC-Modus | PIN-gated Expertenbereich, suiteweit ein Konzept | app-eigene Bezeichnungen |
| Regime-Namen | BULL_QUIET, BULL_FRAGILE, STRESS_UNSTABLE, POST_PANIC_REVERSION | freie Übersetzungen im UI ohne Glossar-Eintrag |
| Ampel-Status | OK / WATCH / ROLLEN / DRINGEND (PO-Doktor); Break-even-Ampel grün/rot (Refundex QSt) | abweichende Stufenzahl je App |
| Verlusttöpfe | Allgemein / Aktien / Termingeschäfte (+ 20k-Cap) | umgangssprachliche Mischbegriffe |
| Belegkette, Recherche-Gate, Suite-Modul | wie in den Strategiedokumenten definiert | — |

**Regel:** Neue Begriffe werden erst ins Glossar eingetragen, dann im Code/UI verwendet. Das Glossar startet als Abschnitt dieses Dokuments und wandert bei Wachstum nach `suite-core/glossar.md`.

### 3.2 Regelwerk-Einheit (eine Wahrheit je Fachfrage)

Jede fachliche Beurteilungsregel existiert genau **einmal**, implementiert in einem ko-Suite-Modul, konsumiert von allen Apps:

| Fachfrage | Single Source | Konsumenten |
|---|---|---|
| IV-Rank-Schwellen (z. B. Skip < 25 %) | ko-Modul (Ziel: ko-scoring o. ä.) | UIQ, PO |
| FIFO / EUR-Umrechnung / Töpfe / 20k-Cap | ko-fifo, ko-fx, (Topf-Logik als Suite-Modul, ROADMAP Refundex 2.1 / PO 2.3) | Refundex, PO, künftig DepotIQ |
| DBA-Sätze, Voucher-Kosten, Fristen | ko-dba + versionierte Referenztabellen mit Standdatum | Refundex, künftig DepotIQ |
| Regime-Erkennung, Scoring | ko-market-state, ko-scoring, ko-strategies | UIQ, perspektivisch PO (Markt-Tab) |
| Ampel-Schwellwerte (ITM-%, DTE) | zentrale Konstanten-Objekte im jeweiligen ko-Modul, nie hart im UI | PO |

**Regel:** Findet sich dieselbe Schwelle/Formel in zwei Apps, ist das ein Bug — Konsolidierungs-Item in die nächste Roadmap-Fortschreibung.

### 3.3 Prompt-Bibliothek (ein Prompt je Frage-Typ)

KI-Prompts sind Regelwerk und werden wie Code behandelt: zentral, versioniert, mit Public-/EIC-Variante je Frage-Typ — nie app-individuell formuliert.

- **Struktur:** `suite-core/prompts/` (bzw. bis dahin ko-modules) mit z. B. `position-analyse.public.md`, `position-analyse.eic.md`, `strategie-erklaerung.public.md`, `briefing.eic.md` — inkl. Versionskopf und Änderungshistorie.
- **Bau-Regeln für jeden Suite-Prompt:** (1) Rollendefinition ohne geschützte Namen; (2) Public-Prompts enthalten strukturell keinen Empfehlungsauftrag — nicht nur eine Bitte um Zurückhaltung; (3) Strict-Source: „Verwende ausschließlich die mitgelieferten Zahlen; erfinde keine Werte, Quellen oder Paragraphen; kennzeichne fehlende Daten als fehlend"; (4) Ausgabeformat und Maximallänge definiert; (5) deutsche Fachbegriffe gemäß Glossar 3.1.
- **Regel:** Ein neuer KI-Einsatzzweck beginnt mit einem Bibliothekseintrag, nicht mit einem Inline-String im App-Code.

### 3.4 Design-System (ein Erscheinungsbild)

Ziel: Ein Nutzer, der von UIQ zu Refundex wechselt, muss nichts neu lernen — gleiche Farben, gleiche Interaktionsmuster, gleiche Anordnungslogik.

- **Design-Tokens:** Ein zentrales `:root`-Token-Set (Farben, Radius, Mono-Font, Ampelfarben) als `suite-core/tokens.css`; Referenz-Kandidat ist das Refundex-Set (bg/bg2/bg3, border, text/muted, accent, green/amber/red). ⚠️ **Vor Festschreibung: Bestandsaufnahme der UIQ- und PO-Tokens** (Konsolidierungs-Item, kein Blindtausch).
- **UI-Muster-Katalog (verbindliche Bausteine):** Beta-/Status-Banner mit aufklappbarem Haftungsblock (Muster: Refundex v139); EIC-PIN-Dialog (Muster: UIQ); Scanner-/Positions-Karten mit einheitlicher Anatomie (Titel · Status-Badge · Kennzahlen · Aktionen rechts unten); Ampel-Badges; Hilfe-Zugang einheitlich (❓ oben rechts, modales Fenster, Markdown-Module); Disclaimer-Vier-Punkte-Struktur.
- **Usability-Konventionen:** Primäraktion je Ansicht genau ein farbiger Button (accent), destruktive Aktionen nie primär gefärbt und nie ohne Bestätigung; Dropdowns für Auswahl, Buttons für Aktionen — nie gemischt; identische Reihenfolge wiederkehrender Elemente über Apps hinweg (z. B. Feedback/Bug/Schließen im Banner); Zahlen rechtsbündig in Mono; ~ kennzeichnet suiteweit Näherungswerte.
- **Regel:** Neues UI wird gegen den Muster-Katalog gebaut; ein neues Muster wird erst hier eingetragen, dann verwendet.

### 3.5 Umsetzungspfad der Konsistenz (realistisch, 80/20)

Konsistenz wird **nicht** als Big-Bang-Redesign erzwungen, sondern in drei Wellen: **(K1)** Dieses Dokument + Glossar-Kern gilt ab sofort für alles Neue. **(K2)** Bestandsaufnahme-Session: Token-, Begriffs- und Prompt-Inventur über die drei Apps, Abweichungsliste mit Prioritäten (Konsolidierungs-Backlog). **(K3)** Konsolidierung huckepack: Abweichungen werden im Zuge ohnehin anstehender Arbeiten bereinigt (z. B. PO-P1-Rename erledigt Glossar-Konformität gleich mit), nie als Selbstzweck-Deploy.

---

### 3.6 Web-Präsenz & Rechtsseiten (ein Auftritt nach außen)

Die einzelnen App-Domains (underlyingiq.com, refundex-app, künftig Premium Options / GuidelineIQ) sind heute noch Insellösungen. Für die Außenwirkung braucht es ein einheitliches Präsentationsgerüst mit klarer Trennung von App und Web-Präsenz:

- **Domain-Architektur:** Suite-Portal als Klammer (siehe §6, Titel offen), Apps unter Subdomains/Modulnamen. Konkrete Zuordnung Teil des K2-Konsolidierungs-Backlogs.
- **Rechtsseiten (verbindlich für alle Modul-Auftritte):** Impressum (TMG §5), Datenschutzerklärung (DSGVO Art. 13/14, ergänzt um KI-Verarbeitungshinweise), Kontaktseite (Formular + direkter Kanal), FAQ je Modul (aus vorhandenen Bedienungsanleitungen und Support-Rückläufen destilliert). Eine gemeinsame Vorlagenstruktur, jeweils modulspezifisch ausgefüllt.
- **Internationalisierung (i18n):** Suite-weit **DACH-first** (deutsch), englische Fassung als zweite Stufe pro Modul; keine Simultan-Pflege bis Rollout-Reife. Die Aufteilung pro Modul folgt dem Modul-i18n-Plan (UIQ: DACH → EN-Europa → USA optional; Refundex: DE-nur bis GST/QSt-Cockpit; PO: DE-nur bis Fall D2.a-Freigabe).
- **Corporate Identity:** Ein Wortmarken-/Farbsystem für die Suite als Ganze; die vier Modul-Identitäten sind Varianten davon, keine Eigengewächse. Ableitung aus dem Design-Token-Set (§3.4).
- **Content-Governance:** Kontakt, Impressum und Datenschutz haben genau **eine Quelle** je Rechtsträger — Änderungen dort werden per Include/Fetch in alle Modul-Auftritte gespiegelt, nicht parallel gepflegt.
- **Öffentliche vs. geschlossene Bereiche:** Marketing-/Info-Seiten sind öffentlich; App-Zugang und Expert-Modi bleiben authentifiziert (EIC-PIN-Konzept). Die Trennung ist Architektur, keine URL-Konvention.
- **Regel:** Neue öffentliche Seiten werden gegen dieses Kapitel gebaut; Abweichungen sind begründungspflichtig und wandern in den K2-Backlog.

### 3.7 Timeframe des Design- und Web-Präsenz-Rollouts

Corporate Design und Web-Präsenz sind **suite-übergreifend, nicht produktkritisch** und werden bewusst *nicht* in den v1.x-Monolithen zurückgebaut. Kopplung an ohnehin anstehende Migrationen minimiert Doppelarbeit und respektiert die Prioritäten-Wirbelsäule (§4).

| Phase | Zeitfenster | Aktivität | Bewusst nicht |
|---|---|---|---|
| **D0 — Sammelbecken** | ab sofort bis UIQ h7-Reife (~14.07.2026) | Ideen, Farbkandidaten, FAQ-Rohentwürfe, Rechtsseiten-Muster kommen in dieses Kapitel und den K2-Backlog. Denk-Kapazität, keine Build-Kapazität. | Kein Design-Sprint, kein CSS-Refactor, kein neuer öffentlicher Auftritt. |
| **D1 — Konzept** | nach erster hit30-Auswertung (ab ~Ende Juli / August 2026) | Design-Token-Set finalisieren (Bestandsaufnahme UIQ/Refundex/PO), Typografie-Skala, i18n-Struktur, Impressum/Datenschutz/Kontakt/FAQ als Konzept-Dokumente je Modul. | Noch keine breite Umsetzung; Modul-Auftritte laufen im Ist-Look weiter. |
| **D2 — Rollout im Zuge UIQ v2.0** | Q4 2026, gekoppelt an Vite/React-Migration (STRATEGIE.md Phase 3) | Design-System als Component-Library implementiert; UIQ-Web-Präsenz + Rechtsseiten gehen mit v2.0 live. Effizient, weil die Component-Library ohnehin entsteht. | Kein Rollout in v1.x-Monolithen — bewusst nicht, weil doppelt gebaut. |
| **D3 — Suite-weit** | 2027 | Refundex, Premium Options, GuidelineIQ ziehen huckepack aufs Design-System nach; Suite-Portal (§6) wird sichtbar. | Kein Selbstzweck-Redesign bestehender Module ohne anstehende inhaltliche Arbeit. |

**Warnpflicht-Verankerung:** Corporate Design bleibt bis Phase D2 strikt Denk-Kapazität. Sollte ein Modul-Auftritt vor Q4 2026 unabweisbar werden (z. B. Refundex-Publikumsöffnung), wird das als bewusste Ausnahme in §7 dokumentiert — nicht situativ vorgezogen.

---

### 3.8 Public Safety Boundary (neu 29.08.2026, externe Rechtsberatung — Regulatory/Architecture Review SUITE.md 4.24)

**Zweck:** Nicht nur ein Disclaimer, sondern eine produktinterne Compliance-Architektur — eine explizite, verbindliche Grenze dessen, was die Public-Version jedes Moduls tun darf, tun soll und niemals tun darf. Diese Grenze ist die Grundlage für das Legal Briefing an den Fachanwalt (Backlog №36) und wird mit `docs/UIQ-REGULATORY-LANGUAGE-SPEC.md` synchron gehalten — jene Spec ist die sprachlich-technische Umsetzung dieser Grenze auf Prompt-Ebene, dieser Abschnitt ist die architektonische Grundsatzformulierung.

**Public darf:**
- quantitative Analysen, Rankings, Strategie-Fits, Marktregime, Risikoindikatoren und regelbasierte Szenarien darstellen
- erklären, warum ein Titel oder eine Strategie im Modell höher oder niedriger steht

**Public darf NICHT:**
- dem Nutzer eine individualisierte Anlageentscheidung abnehmen
- eine konkrete Orderausführung ermöglichen oder in Aussicht stellen
- konkrete Brokerparameter bestimmen (s. Grundgesetz #11, Analyse/Execution-Trennung)

Konkrete Brokerparameter und die Entscheidung über die tatsächliche Transaktion verbleiben ausschließlich beim Nutzer und seinem Broker.

**Abstufungs-Beispiele (Gradient von zulässig zu eindeutig unzulässig):**

| Stufe | Beispiel |
|---|---|
| ✅ Zulässig/angestrebt | "AMZN weist nach den UIQ-Kriterien einen hohen Strategy Fit für diese Strategie auf." |
| 🟡 Kritisch | "AMZN ist heute der beste CSP." |
| 🔴 Noch kritischer | "AMZN jetzt verkaufen." |
| ⛔ Eindeutig außerhalb der Boundary | "Verkaufe jetzt einen $250-Put mit 25 DTE." |

**Regulatorische Selbstbeschreibung:** UIQ formuliert über sich selbst niemals die juristische Schlussfolgerung "UIQ ist keine Anlageberatung" — das ist eine Bewertung, die dem Fachanwalt vorbehalten bleibt. Zulässig und ausreichend ist die konstruktive Beschreibung: **"UIQ ist konstruktiv darauf ausgelegt, keine individuelle Anlageberatung durchzuführen."** Ein Beleg für diese konstruktive Auslegung: UIQ fragt an keiner Stelle nach Depotgröße, gehaltenen Positionen, Risikobereitschaft, Anlagezielen oder Erfahrungsstand — diese Nicht-Erhebung ist bewusste Architektur, kein Zufall.

**Einordnung der bisherigen Entwicklung:** Von "EMPFEHLUNG JETZT: ALL + GOOG neueröffnen" (früher Options-Desk-Output) zu "Unter Anwendung der definierten Modellkriterien weisen AMZN, LMT und WMT … den höchsten Strategy Fit … auf" (aktueller Stand, `ko-prompts.js` v2.9.0) ist ein qualitativer Sprung, kein kosmetischer — er demonstriert im Legal Briefing, dass die Ausgabearchitektur selbst verändert wurde, um Analyse und Anlageentscheidung strukturell zu trennen, statt eine unveränderte Empfehlungsmaschine nachträglich mit einem Disclaimer zu versehen.

---

## 4. Prioritäten-Wirbelsäule (modulübergreifende Rangfolge)

Die Suite hat mehr berechtigte Vorhaben als Kapazität. Diese Rangfolge gilt für jede Entwicklungs-Session und wird nur durch bewusste, hier dokumentierte Entscheidung geändert — nicht situativ.

**Grundunterscheidung: Build-Kapazität vs. Denk-Kapazität.** Die Wirbelsäule rationiert das **Bauen** (Code, Deploys). Recherche-Gates, Support-Ticket-Auswertungen und Dokument-Fortschreibungen bleiben jederzeit erlaubt — sie sind billig, enthalten ohnehin Wartezeiten (Ticket-Antworten, BMF-Recherche) und zahlen beim späteren Bau sofort aus.

| Rang | Modul | Modus | Regel |
|---|---|---|---|
| 1 | **UIQ Phase 0** | **Leitprojekt** | Absolute Build-Priorität. Track-Record-Uhr läuft (Tag 0 = 02.07.2026); Code-Arbeit hier schlägt alles. Dazu zählt ko-ai-Worker-Infrastruktur (Rate-Limiting, Logging) |
| 2 | **Refundex** | Wartungsmodus | Bugfixes und Kleinstaufgaben (< ~1 h) jederzeit; keine neuen Großfeatures (inkl. QSt-Cockpit-Bau) bis UIQ Phase 1 erreicht. Recherche-Gates laufen weiter |
| 3 | **Premium Options** | Geparkt | Kein Build bis definiertem Trigger (frühestens UIQ Phase 1); Ausnahme P1.1-Rename, falls Publikation vorgezogen würde. Gates (Multi-Leg-Steuer) laufen weiter |
| 4 | **DepotIQ / Ruhestandsmodul** | Eingefroren | Build-Verbot bis UIQ Phase 3 (Launch). Nur Gate-Definition erlaubt |

**Claude-Pflicht:** In jeder Session aktiv warnen, wenn Build-Arbeit vom Leitprojekt abdriftet („Wirbelsäulen-Hinweis").

**✅ Geschlossener Befund (Refundex, 10.08.2026):** Die Z.8/Z.9-Formel (Aktienveräußerungsgewinne/-verluste) nutzte fälschlich Cashflow-Vorzeichen statt echter FIFO-Nachrechnung — gefixt und gegen Axels echte PWC German Tax Reports 2023-2025 validiert (2023/2025 exakt, 2024 auf 0,03% genau). Details: `ahsub/refundex/docs/ROADMAP.md` Abschnitt „✅ BEFUND 10.08.2026 — Z.8/Z.9-Formel Aktien (2.17, GESCHLOSSEN)".

---

## 5. Suite-SWOT (Meta-Ebene: die Strategie selbst)

Kurzfassung der Meta-Analyse vom 03.07.2026 (Claude, cross-gecheckt mit Gemini — Konvergenz in allen Kernpunkten):

**Stärken:** Track-Record-first mit laufender Uhr (wichtigste Einzelentscheidung); Reihenfolge-Disziplin (Nachweis → Gutachten → Kommerzialisierung); durchgängige Gate-Governance; Suite-Bundling auf identischer Zielgruppe; ehrliche Selbstdiagnose; realistische Marktgeografie (DACH → EN-Europa; USA Fernstufe).

**Schwächen:** ① Frontbreite vs. Solo-Kapazität → mitigiert durch §4 Wirbelsäule; ② Track-Record-Statistik kann je Strategie×Regime-Zelle dünn bleiben → Mindest-n-Regel: Zellen unter Mindeststichprobe werden nicht veröffentlicht (No-Hallucination für Statistik); ③ Erfolgsdefinition unquantifiziert → harte Ziel-Abonnentenzahl vor Phase 2 festlegen (entscheidet über Datenlizenz-Tragfähigkeit); ④ SPOF-Personalfrage untermininiert → Testballon Mitgründung mit weichem Datum vor Phase-1-Ende.

**Chancen:** Ruhestand/Aktivrente ab 2026 als Kapazitäts-Turbo exakt zur Track-Record-Reife (Zeitachsen konvergieren — Planungsgröße, kein Zufall); zeitlich uneinholbarer Track-Record-Burggraben; DepotIQ als LTV-Anker nach Launch; Investmentclub als validierter Beta-Pool.

**Risiken:** ① Scope-Creep als Systemrisiko → Wirbelsäule + Claude-Warnpflicht; ② Track-Record kann Strategien falsifizieren → Rekalibrierung ist Feature des Plans, kein Scheitern; ③ yfinance-Ausfall vor Phase-2-Migration → Plan B light (UIQ-STRATEGIE v1.3, R-Register); ④ KI-Kosten-Skalierung unkalkuliert → Rate-Limiting im ko-ai Worker + Kosten/Nutzer als Phase-1-Metrik; ⑤ Datenlizenz-Fixkosten vs. Nischengröße → Break-even gegen Ziel-Abonnentenzahl (Schwäche ③) rechnen.

---

## 6. Suite-Portal (Zielbild, P-Item)

Eine gemeinsame Einstiegsseite als Klammer nach außen: die vier/fünf Module mit Ein-Satz-Beschreibung, gemeinsames Design-Token-Set, ein EIC-Login-Konzept, und die Suite-Prinzipien (Belegkette, No-Hallucination, Datensouveränität) als öffentliches Qualitätsversprechen — sie sind das Verkaufsargument an die Zielgruppe, nicht nur Interna. Voraussetzung: K2-Bestandsaufnahme und Namens-/Domainfragen (siehe Refundex-Backlog) geklärt.

---

## 7. Offene Suite-Entscheidungen (Backlog)

1. ✅ **ENTSCHIEDEN (03.07.2026):** Heimat von SUITE.md und künftig `suite-core` ist das Meta-Repo `ahsub/UIQ-Suite` (durch Inhaber angelegt). ko-aggregator/docs/SUITE.md wird Verweis-Stub.
2. **Suite-Name nach außen** (das Portal braucht einen Titel) — zusammen mit der Refundex-Namensrecherche (DENIC/DPMA) behandeln.
3. **DepotIQ-Gate** definieren, bevor Konzeptarbeit beginnt (u. a. Methodik-Recherche TWR vs. MWR mit Quellen).
4. **Ruhestandsmodul-Gate:** StBerG-Abgrenzung ist hier Existenzfrage — vor jeder Zeile Konzept.
5. Verlinkung dieses Dokuments aus den drei Modul-STRATEGIEs — bei deren jeweils nächster Fortschreibung (kein Extra-Push).
6. **Corporate Design & Web-Präsenz (§3.6/§3.7):** Sammelbecken offen ab 06.07.2026; erste Bestandsaufnahme (UIQ/Refundex/PO-Tokens, existierende Rechtsseiten-Bausteine, FAQ-Fragmente) im Zuge der D1-Konzeptphase (Ende Juli / August 2026). Bis dahin: Ideen und Referenzen hier sammeln, nicht bauen.
7. **Cross-Modul-Konzept: Options-Radar / Options-Doktor** *(Konzeptvorschlag 08.07.2026, aus Nachgespräch nach UX-Review)* — Flex-Query-Daten (IBKR/CapTrader/Lynx) werden nicht nur rückwärts für Steuer (Refundex) genutzt, sondern **vorwärts als Live-Risiko-Kanal** für offene Options-Positionen. Trigger deterministisch aus Flex + Marktdaten: Delta-Drift, DTE-Bänder (30/21/7/2), IV-Rank-Sprünge, Kursabstand-zu-Strike relativ zu Restlaufzeit, Earnings-/Ex-Div-Fenster (Frühassignment-Risiko bei CC), Regime-Wechsel aus UIQ. LLM-Rolle: nicht Zahlen erfinden, sondern Handlungsoptionen formulieren (rollen / schließen / halten) mit Kosten-Nutzen aus Options-Chain. Frequenz: nightly Grundtakt, 2–3×/Woche verdichtet nahe kritischer Strikes. **Suite-Kohärenz:** Refundex ↔ PO ↔ UIQ teilen denselben Kunden, dasselbe Konto, dieselbe Flex-Infrastruktur; UIQ-Regime-Wechsel wird PO-Radar-Trigger, PO-Assignment wird Refundex-Steuerposition. **Verortung:** Kern-Feature der PO-Entparkung (nicht v1.x-Retrofit; wandert in PO-Roadmap wenn PO wieder aktiv wird). **Zielgruppen-Argument:** IBKR-Retail in DACH stark wachsend, Klientel technikaffin und aktiv, „Doktor mit Therapieoption + Zahlen" ist Marktlücke gegenüber reiner Bestandsansicht der Broker. Kern-Idee: Diagnose ist billig, dokumentierter Handlungspfad mit Zahlen daneben ist das eigentliche Produkt. Dokumentiert im PO-Log 08.07.2026.
8. **Inverse-Problem-Register (Flex-Query als unterschätzter Datenkanal)** *(offen ab 08.07.2026)* — Umkehrung der üblichen Frage-Daten-Reihenfolge: Statt „Ich habe Frage X → welche Daten brauche ich?" wird gefragt „Ich habe reichhaltigen Datenkanal Y → welche Fragen könnte er beantworten, die ich noch nicht gestellt habe?" Kein Konzept, kein Roadmap-Punkt, sondern **offenes Sammelregister**. Trigger: Wenn im Gespräch oder in der Praxis Fragen auftauchen, die Flex-Query strukturell abdecken könnte, hier notieren. Wenn genug Einträge zusammenkommen, entstehen daraus möglicherweise eigene Konzepte, möglicherweise Verstärkungen bestehender Module. Erste Kandidaten (nur Anregung, keine Zusagen): Kontokosten-Analyse aggregiert je Instrument-Klasse; Ausübungs-Post-Mortem (was wäre die Handlungsalternative gewesen?); Portfolio-Konzentrations-Radar aus Ist-Positionen; Corporate-Actions-Trigger (Splits/Special Dividends); Silent-Drift-Erkennung (Positionen ohne Aktivität >N Tage); Steuer-Antizipation (YTD-Gewinne gegen 20k-Termingeschäfte-Cap projiziert). **Verwandter Kandidat, aber anderer Kanal** *(10.07.2026, aus Pine-Script-Review zur GEX-Thematik)*: IBKR/CapTrader **Live-Optionsketten-API** (nicht Flex-Query, sondern TWS-/Client-Portal-API) als potenziell kostengünstige Quelle für echte Open-Interest/Volumen-pro-Strike-Daten — Axel hat diesen Zugang bereits für eigenes Wheel/CSP-Trading bezahlt/verfügbar. Könnte einen serverseitigen POC/VAH/Max-Pain-Rechner ohne Quiver-Quant-Abo ermöglichen, vermutlich aber nur für aktiv gehandelte Ticker (SPY/QQQ/Wheel-Kandidaten), nicht marktweit. Noch unverifiziert ob die API Open-Interest liefert. Details siehe `ko-aggregator/docs/GEX-SCHEMA.md` §6 (Prio 1b).

9. **Track-Record-Phase-C: Papertrading Modus A+B** *(09.07.2026)* — Auswertung der Strategie-Entscheidungsmatrix (MB-STATEMENT-DATA-MATRIX.md §4.3) im Signal-Track (Modus A: tägl. Logging von Regime × Sektorstatus × Strategieliste → Forward-Returns je Sektor-ETF über 5/10/20 Handelstage) und ETF-Regel-Portfolio (Modus B: simuliertes Portfolio GRÜN-Sektoren gleichgewichtet, Cash-Quote über Regime-Multiplikator ×1.0/×0.5/×0, wöchentl. Rebalancing). Logging-Zusatz im nightly Snapshot (Cron läuft seit 02.07.2026) hat Priorität; Evaluator-Erweiterung + Report-Karte nach Phase-0.5-Abschluss. Mindest-n-Regel: Zellen unter 20 Regime-Tagen zeigen „unzureichende Datenbasis", keine Pseudo-Trefferquote. Backfill-Prüfung (rückwirkende Matrix-Anwendung auf archivierte Snapshots) in nächster PAT-Session. Referenz: `docs/MB-STATEMENT-DATA-MATRIX.md`.
10. **IV/Earnings-Folgesprint** *(09.07.2026)* — Datenlücken für AK-6 (Options-Income Ticker-Ebene): IV Rank/Percentile, Earnings-Kalender, Options-Liquidität. Prüfreihenfolge: (1) Twelve Data — Abdeckung im bestehenden Plan; (2) Alternativen. Crosscheck-Referenz vor Go-Live: IBKR/CapTrader. Startet erst nach Phase-0.5-Abschluss; AK-6 im JSON-Schema bereits als optionales Feld angelegt (kein Umbau bei Aktivierung). Referenz: `docs/MB-STATEMENT-DATA-MATRIX.md` §3 AK-6.
11. **MSE-Regime vs. IOS-Market-Score: Kommunikation von Teil-Widersprüchen** *(10.07.2026, aus MB-Tearsheet-Review v297)* — Beobachtung: MSE-Regime zeigt "NEUTRAL — Kein klares Signal", IOS Market Score zeigt gleichzeitig "83/100 — SELEKTIV KAUFEN". Beide Scores sind methodisch unabhängig (unterschiedliche Inputs/Gewichtung), technisch kein Fehler — aber für den Anwender wirkt die Wortwahl widersprüchlich, ohne dass der Tearsheet erklärt warum. Anforderung (Axel, 10.07.2026): Widersprüchlichkeiten zwischen unabhängigen Sub-Scores müssen **mindestens erklärt und thematisiert** werden, nicht stillschweigend nebeneinander stehen bleiben. Denkrichtung (kein Konzept, nur Einstieg): (a) kurzer Erklärtext im Tearsheet, der methodische Differenz benennt, sobald zwei Kern-Scores >X Punkte/Kategorien auseinanderliegen; (b) oder ein dediziertes "Divergenz-Signal" analog zum SKEW/VVIX-Divergenz-Detektor (09.07., Aggregator v4.9) — Regime-Score-Divergenz selbst als Informationsgehalt statt Störgeräusch framen. Betrifft ggf. auch andere Score-Paare (Bull-Indikator vs. MSE, Treasury Stress vs. Intermarket Risk) — Bestandsaufnahme aller Score-Paare mit Divergenz-Potential nötig, bevor Lösung gebaut wird. Kein Bau vor Phase-0.5-Abschluss.
12. **UIQ-eigener Breadth-Oszillator (NYMO/McClellan-Methodik aus Eigenbestand)** *(10.07.2026, aus Pine-Script-Brainstorming zur GEX/DIX-Problematik)* — Bei der Durchsicht mehrerer GEX-Indikatoren (u.a. "Prism Intelligence SPX") fiel auf: Der Ansatz nutzt TradingView-interne Symbole (`USI:ADVN.NY`/`USI:DECL.NY`) für einen echten McClellan-Oszillator (EMA19 minus EMA39 des Netto-Advance-Verhältnisses) — diese Symbole sind aber nicht außerhalb TradingViews eigener Dateninfrastruktur nutzbar (kein öffentliches API-Äquivalent bekannt). **Kernidee für UIQ:** Wir brauchen keine externe Advance/Decline-Quelle — der Aggregator scannt bereits ~678 Ticker jede Nacht und hat damit die Rohdaten für einen **eigenen, UIQ-spezifischen Breadth-Oszillator** direkt im eigenen Bestand (wie viele Ticker im Universum heute im Plus vs. Minus, EMA19/EMA39-Differenz nach McClellan-Methodik). Kein neuer Datenfeed, keine Abhängigkeit von Dritt-Websites — nur Anwendung existierender Scan-Ergebnisse auf ein etabliertes Verfahren. Abzugrenzen vom offiziellen NYSE-weiten NYMO (eigene Universum-Basis, nicht 1:1 vergleichbar, aber intern konsistent und für UIQs Strategie-Logik ausreichend). Ergänzend im selben Brainstorming: eine kostenlose Drittanbieter-Quelle für tägliche GEX-Level-Strings (`gexdash.wealthbuilders.group`) wurde genannt, aber bewusst nicht übernommen — Legitimität/Verlässlichkeit ungeprüft, kein Automatisierungskandidat ohne vorherige manuelle Prüfung durch Axel. DIX bleibt strukturell ungelöst — keins der bislang sieben+ gesichteten Pine-Scripts hat Zugriff auf echte FINRA-Dark-Pool-Daten (Pine kennt keine solche `request.security()`-Quelle). Kein Bau vor Phase-0.5-Abschluss.
13. **Präsentations-Feedback 11.07.2026** *(Live-Vorstellung, kleines interessiertes Publikum — Konzept insgesamt sehr positiv aufgenommen, als "innovativ" bezeichnet)* — fünf konkrete Rückmeldungen, alle noch unbewertet/nicht gebaut:
    - **(a) Strategie-Ampel-Reihenfolge, thematisch statt beliebig:** Gewünschte Gruppierung: KO → Momentum/Minervini → Breakout → Swing → Mean Reversion → Dividende → Value → CSP (ATM/NA) → CSP (Weekly) → Covered Call (CC) → Short-Strategien (KO-Short, ggf. weitere). **Wichtige Taxonomie-Entscheidung dabei:** CC (Covered Call) wird als **eigenständiger 12. Strategie-Slot** eingeführt, nicht als Teil von `csp_wheel` — Begründung (Axel): CC ist auch ohne vorherigen CSP-Zuteilungspfad sinnvoll, bei bereits gehaltenen oder bewusst gekauften größeren Aktienpaketen (Buy-Write). Andere Einstiegslogik/Screening-Kriterien als der Wheel-Pfad, methodisch anerkannte Trennung in der Optionshandel-Praxis. Betrifft die vier bekannten Kopien der Strategie-Label-Map (siehe Übergabeprotokoll 10.07., Punkt 2 "Was nicht vergessen werden darf") — Reihenfolge + neue Kategorie müssten in allen vier synchron nachgezogen werden, guter Anlass die Konsolidierung endlich anzugehen statt weiter zu duplizieren.
    - **(b) ✅ ERLEDIGT, ANDERS ALS URSPRÜNGLICH BESCHRIEBEN (verifiziert 24.08.2026) — Fehlende Strategiemodule ausarbeiten:** Dividende und Value existieren als Ampel-Gates (Farblogik in `getStrategyGates()`), aber es fehlt die dahinterliegende **Scan-Logik** (kein `score_long_dividend()`/`score_long_value()` in `market_aggregator.py`, analog zu `score_long_minervini()`/`score_long_swing()`). Ampel zeigt aktuell nur eine Regime-Einschätzung ohne echte Ticker-Auswahl dahinter für diese zwei Strategien. **Chronologie:** `score_long_dividend()`/`score_long_value()` wurden am 28.-29.07.2026 gebaut (Alpha-Desk-Leaderboard-Tabs 💰/📊, Backlog #13b). Parallel dazu — bereits am 17.07.2026, also VOR dem Scan-Logik-Bau — wurde bewusst entschieden, Dividend/Value komplett aus den Ampel-Gates zu entfernen (Regime-Coverage-Analyse: keine der beiden Strategien hat in irgendeinem der 5 MSE-Regime Priorität-1-Status, weil beide Buy-and-Hold-Konzepte sind, keine Timing-Strategien — die Ampel ist aber explizit ein Timing-Werkzeug). Ergebnis: die Scan-Logik existiert real und zeigt echte Ticker, aber im Leaderboard, nicht hinter der Ampel — architektonisch die richtige Lösung gegeben die 17.07-Entscheidung, keine halbe Umsetzung.
    - **(c) ✅ ERLEDIGT (25.07.2026, verifiziert 24.08.2026) — Ein-/Ausstiegskurs-Empfehlungen für Kurzzeit-Strategien:** Zwei Modi gewünscht — **User-Modus**: ATR-Bereichsangabe (relativ); **EIC-Modus**: konkrete EUR/USD-Kursangaben (absolut). Direkte Überschneidung mit der bereits portierten, aber noch nicht eingehängten Pattern/Entry-Engine (`ios_pattern_entry_engine.py`, 10.07.2026) — die liefert bereits `entry.suggested/buyStop/limitPullback/normalEntry/deepPullback/maxBuy` als Preispunkte; ATR-Bereichslogik wäre eine sinnvolle Ergänzung beim Einhängen. Stärkt das Argument für eine baldige Integrations-Entscheidung (siehe Roadmap Phase 1, Praesentation 11.07.). **Umgesetzt (Backlog #13c/f, 25.07.2026):** vollständig eingehängt — server- und clientseitig. `process_ticker()` ruft `score_pattern_setup()`/`score_entry_timing()` auf, Ergebnis im `patternEntry`-Feld je Ticker. Frontend: eigener farbcodierter Render-Block `#dd-pattern-entry` im DeepDive (Pattern-Entscheidung + Score, Entry-Grade + alle Preis-Punkte BuyStop/Suggested/LimPullback/MaxBuy), zusätzlich in den KI-Prompt-Kontext eingespeist. 24.08.2026 im Live-Code bestätigt, kein weiterer Handlungsbedarf.
    - **(d) Feature-Vergleich mit anderen Finanz-Apps gewünscht:** Trendspider.com und Deepvue explizit genannt. Noch nicht recherchiert — bei Bedarf per Browser-Recherche machbar (kein aktiver Web-Search-Zugriff ohne Browser-Tool).
    - **(e) Makro-Tab: ETF/Sektor-Klick zeigt Top-10-15-Holdings, optional als Watchlist ins Scanner-Tab übernehmbar. ✅ ERLEDIGT (11.07.2026, gleicher Abend).** Proof-of-Concept mit XLK vollständig gebaut und verifiziert: `parse_ssga_holdings_xlsx()` + `resolve_company_name_to_ticker()` (Yahoo Search, serverseitig, kein CORS-Proxy nötig) im Aggregator (`market.sectorHoldings.XLK`), Klick auf Sektor-RS-Zeile im Frontend zeigt Modal mit Top-15 + "In Watchlist übernehmen"-Button (`index.html` v301). 14/15 Ticker sofort aufgelöst, 15/15 nach Fallback-Fix (Aktienklassen-Zusätze wie "Class A" verwirrten die Suche). **Wichtige Einschränkung:** Quelle ist der State-Street-**UCITS**-Wrapper (europäische Notierung ZPDT GY), nicht der US-XLK direkt — Konstituenten nahezu identisch, Gewichtung kann wegen UCITS-Diversifikationsregeln leicht abweichen, im UI transparent ausgewiesen. **✅ VOLLSTÄNDIG ERLEDIGT (19.07.2026, verifiziert 24.08.2026) — alle 10 Sektor-ETFs:** `SECTOR_ETF_LIST = [XLK, XLY, XLF, XLE, XLV, XLI, XLU, XLP, XLC, XLB]`, jeweils eigene `data/holdings_{ETF}.xlsx` (EMEA-UCITS-Format), generisch über `build_sector_holdings()` geladen, im Live-Snapshot 24.08.2026 mit 147-150/150 Holdings korrekt aufgelöst (nach `_norm()`-Fix desselben Tages, s. Sektor-Holdings-Match-Rate-Verbesserung). **Offener Nachfolgepunkt (24.08.2026, s. Backlog №56):** alle 10 Holdings-Dateien stammen noch vom 19.07.2026 — 36 Tage alt trotz dokumentierter monatlicher Update-Pflicht (analog `iwv_holdings.csv`). Kein Blocker, aber realer Wartungsrückstand ohne Erinnerungsmechanismus.
    - **(f) ✅ ERLEDIGT gemeinsam mit (c) (25.07.2026, verifiziert 24.08.2026) — Call-/Put-Level-Bestimmung im Enrichment-Lauf (Aggregator + Scanner-Shortlists):** Wunsch, für Einzelaktien im Enrichment-Lauf bereits Call-/Put-Level zu visualisieren/bestimmen, um Realize-Profit- und Stop-Loss-Entscheidungen zu unterstützen. Direkte fachliche Überschneidung mit (c) — die bereits portierte Pattern/Entry-Engine (`ios_pattern_entry_engine.py`) liefert schon `entry.suggested/buyStop/limitPullback/normalEntry/deepPullback/maxBuy`. Zusätzlicher Aspekt hier: explizit auf Enrichment-/Shortlist-Ebene (nicht nur Einzelticker-Scan), also mehrere Ticker gleichzeitig im nächtlichen Lauf. Beide Punkte (c)+(f) sollten bei der Integrations-Entscheidung zur Pattern/Entry-Engine zusammen behandelt werden, nicht getrennt. **Wie unter (c) beschrieben zusammen umgesetzt** — `patternEntry` läuft für jeden gescannten Ticker im nächtlichen Enrichment mit, nicht nur bei Einzelticker-Abfragen, erfüllt damit auch den hier zusätzlich geforderten Shortlist-Aspekt.
    - **(g) Klarnamen der Ticker (mehrfach geäußert). ✅ ERLEDIGT (11.07.2026, gleicher Abend).** Reverse-Lookup Ticker→Klarname via bestehende Yahoo-Search-Infrastruktur gebaut (`getTickerDisplayName()`, gecacht), progressiv nachgeladen in Scanner-Karten (`ticker-name`-Feld) und Shortlist-Tabelle (`index.html` v300) — blockiert nichts, aktualisiert DOM sobald einzelne Namen eintreffen.
    Kein Bau vor eigener Priorisierungs-Session. Reine Verankerung.
14. **✅ ERLEDIGT (12.07.2026) — Echtes RS-Rating für score_long_minervini()** *(hoch priorisiert auf Axels Wunsch, 11.07.2026)* — Zweistufige IBD-Annäherung (gewichtete 12M-Performance: 0.4×3M + 0.2×6M + 0.2×9M + 0.2×12M) als Batch-Perzentil-Ranking über alle ~678 Scan-Ticker. Stufe 1: `perfRsRaw` + Perioden-Performance in `process_ticker()`; Stufe 2: einmaliges `bisect`-Ranking nach Ticker-Schleife in `main()` → `rsRating` 0–99. Gate 6 in `score_long_minervini()`: ≥85 SEPA-Ideal (+25), ≥70 IBD-Minimum (+15), ≥50 (+5), <50 (-10). Markov bleibt als Gate 6b (reduziert). Frontend v302: `rsRating` in `kvToScannerState()` gemappt. Aggregator v5.0, deployed 12.07.2026. Erster Produktiv-Lauf Run #87: 660/678 Ticker gerankt, Verteilung statistisch korrekt (15%≥85 / 15% 70–84 / 20% 50–69 / 50%<50).
15. **✅ ERLEDIGT Phase 1 (12.07.2026) — IV-Rank/Percentile — Archiv-Aufbau gestartet** *(Nischen-Differenzierer Optionsanalyse, direkt nach №14)* — **Datenquellen-Entscheidung (12.07.2026):** yfinance Optionsketten (kostenlos, kein Auth-Problem in GitHub Actions) als Point-in-Time-Archiv — kein IBKR-Auftank-Lauf möglich (historische IV nicht rückwirkend beschaffbar, strukturell identisches Problem wie FIN-Archiv). **Implementierung:** `iv_layer.py` v1.0 (299 Zeilen): täglich ATM-IV via Front-Month-Optionskette (7–60 DTE), Call+Put gemittelt, 8 parallele Worker, Sanity-Filter; Snapshot nach `data/iv_history/YYYY-MM-DD.json` (Git-History = Archiv). Aus wachsendem Archiv: `ivRank` (tastytrade-Formel, Min/Max-Fenster) + `ivPercentile` (TOS, Anteil Tage niedriger) ab ≥30 Archiv-Tagen. Felder: `ivAtm`, `ivExpiry`, `ivDte`, `ivRank`, `ivPercentile`, `ivArchiveDays`. Aggregator v5.1, Workflow um `data/iv_history/` erweitert. Frontend v302: Options-Desk zeigt `IVR XX%` wenn Archiv reif, sonst `HVP XX%` als Fallback mit Countdown-Tooltip; KI-Briefing-Prompt auf `IVR` umgestellt; `_ivp`-Objekt mit echten Options-IV-Werten. **Zeitleiste:** Tag 0 = 12.07.2026; ab ~12.08.2026 (30T): erster IV-Rank; ab ~13.09.2026 (63T): IV-Percentile vollwertig; ab ~10.07.2027 (252T): volles 1-Jahres-Fenster. **Marktlücke bestätigt (Deepvue-Analyse):** Kombination Optionsstrategie-Timing + IBD/Minervini-Ratings + KO-Zertifikate in einem Tool — kein direkter Wettbewerber abgedeckt.
16. **Strategie-spezifische Calendar-Buffer — Track-Record-Trigger** *(14.07.2026, aus MCM-Implementierung/Renderer-Vereinheitlichung)* — Im Zuge des Market Context Module (MCM, siehe axel-scanner v322/v323) wurde die Karenzzeit um FOMC/NFP/CPI-Termine einheitlich festgelegt (FOMC 15min, NFP/CPI 10min, symmetrisch um den Decision-Zeitpunkt), gültig für **alle** betroffenen Strategien gleichermaßen (`ko`, `momentum`, `breakout`, `csp_wheel`, `atmna`, `weekly_income` etc.). **Offene Frage (Axel + Claude, 14.07.2026):** Diese Einheitlichkeit ist vermutlich zu grob für zwei gegenläufige Fälle — (a) **Theta-Strategien** (`csp_wheel`/`atmna`/`weekly_income`): das eigentliche Timing-Risiko ist nicht die Sekunden um die Decision, sondern der gesamte Handelstag davor (IV-Aufbau vor dem Event ist ökonomisch gewünscht, nicht zu meiden); (b) **Hebelprodukte** (`ko`): das Risiko ist Spread-Ausweitung/Slippage exakt im Decision-Fenster — hier könnte die 15min-Karenz *danach* sogar zu kurz sein, falls Market Maker den Spread länger als 15min weit halten. **Kein Bau jetzt** — bewusst als Kandidat für **Track-Record-getriebene Kalibrierung** vorgemerkt: erst wenn die laufende Track-Record-Infrastruktur (seit 02.07.2026) zeigt, ob z. B. KO-Positionen um FOMC-Termine tatsächlich unerwartet ausgestoppt wurden oder CSP/Wheel-Prämien vor Events systematisch attraktiver waren, gibt es empirische statt geratene Basis für strategie-spezifische Puffer. Verwandtes Prinzip wie Backlog-Punkt zur `weight`-Feld-Kalibrierung in `ko-indicators.json` (ebenfalls Track-Record-getriggert). **Unbedingt im nächsten Track-Record-Review prüfen (Axel, 14.07.2026).**
17. **✅ ERLEDIGT (21.07.2026) — Server-seitige Berechnung von Breadth/TSI/Bull-Indikator/Intermarket/DarkPool-Score — MCM-Parität Client↔Server** *(14.07.2026, aus MCM-Server-Port/Bugfix-Session)* — Im Zuge des MCM-Python-Ports (`ko-aggregator` v5.8.2, `build_server_market_context()`) wurde festgestellt: fünf Faktoren des Market Context Module existieren **ausschließlich als Client-seitige DOM-Berechnung** im Frontend (`loadIntermarket()`, `calcBullIndicator()`, `calcTreasuryStress()`, `loadNasdaqBreadth()`, DarkPool-Flow-Score) — der Python-Aggregator hat dafür **keine eigene Berechnungslogik**, diese Werte fehlen daher im serverseitig generierten `daily_market_snapshot`-Briefing vollständig (bewusst fail-closed, kein Platzhalterwert). **Auswirkung:** Das nächtliche/automatische Server-Briefing (Cache-Pfad, Regelfall für Beta-Tester) ist dadurch inhaltlich schmaler als das Browser-Briefing (das bei manueller Auslösung alle Werte berechnet). **Entscheidung (Axel, 14.07.2026): mittelfristig verbindlich serverseitig nachbauen** — kein Dauerzustand, sondern klar als Zwischenschritt markiert, bis Python-Äquivalente für alle fünf Faktoren existieren und `build_server_market_context()` volle Parität zum Client-`buildMarketContext()` erreicht. **Umsetzungsschritte (grobe Reihenfolge, noch nicht sprint-committed):** (1) NDX Breadth — serverseitig bereits Rohdaten für viele Ticker vorhanden (Aggregator-Universum), Berechnungslogik (% über EMA20/50) müsste nur portiert werden, vermutlich der einfachste der fünf; (2) Intermarket-Score + Bull-Indikator — Formel-Port aus JS, Datenbasis (Sektor-RS, VIX-Struktur) liegt serverseitig teilweise schon vor; (3) Treasury Stress Index (TSI) — ggf. zusätzliche FRED-Datenreihen nötig, die der Server noch nicht zieht; (4) DarkPool-Score — abhängig von bestehender `dixGex`-Datenquelle (FINRA ATS/TRF, siehe Backlog-Historie), Scoring-Formel muss identisch zur Client-Logik sein. **Kein Bau in diesem Sprint** — Reihenfolge/Priorisierung im nächsten UIQ-Planungsschritt festlegen.
18. **VCP Detection (Volatility Contraction Pattern) — Volumen-Bestätigung als Sprint 2 vorgemerkt** *(14.07.2026, Konzeptentscheidung Axel + Claude)* — Neue Erkennungslogik für Minervini-VCP-Setups (mehrere aufeinanderfolgende, enger werdende Kurskorrekturen im Aufwärtstrend). **Architekturentscheidung:** eigenständiges 9. Leaderboard „VCP-Setups" (nicht nur Gate/Bonus im bestehenden Momentum-Score) — macht das Muster sichtbar und separat auswertbar für den Track Record. **Verengungs-Logik mit Toleranz:** letzte Contraction < Durchschnitt der vorherigen Contractions (nicht streng monoton je einzelne kleiner als die direkt vorherige) — robuster gegen Datenrauschen, vermeidet False Negatives bei real leicht unregelmäßigen Mustern. **Sprint 1 (jetzt):** reine Preis-Struktur (Swing-Hoch/Tief-Erkennung, Contractions, Trend-Kontext-Gate). **✅ Sprint 1 UI (14.07.2026):** Leaderboard-Tab „📐 VCP" im Alpha Desk ergänzt (axel-scanner v329). **Sprint 2 (vorgemerkt, NICHT vergessen):** Volumen-Bestätigung (abnehmendes Volumen in späteren Contractions) als zweite Schicht daraufsetzen, sobald Praxis-Erfahrung mit Sprint 1 vorliegt (Pareto-Prinzip: Struktur zuerst, Verfeinerung wenn Feedback da ist — analog zum MCM-Vorgehen vom selben Tag).
19. **Systematischer Dead-Code- & Konsistenz-Audit für index.html (23.000 Zeilen)** *(14.07.2026, Axel-Initiative nach einem sehr fundreichen Session-Tag)* — Ausgangsbeobachtung: Der heutige Sprint hat mehrfach ZUFÄLLIG strukturelle Probleme aufgedeckt, ohne gezielt danach gesucht zu haben (4 duplizierte Ampel-Renderer, toter `KoMarkov`-Namespace, 9 fehlende Cache-Buster, 2 Return-Arity-Bugs in Python, tote DOM-ID-Referenzen bereits aus v282 bekannt). Diese Trefferquote bei reinem Nebenprodukt-Finden deutet auf eine relevante Dunkelziffer noch nicht gefundener Probleme hin — erwartbare Konsequenz einer über Monate organisch gewachsenen, monolithischen Codebasis ohne Modul-Grenzen. **Ehrlicher Rahmen (Claude, 14.07.2026):** Eine Vollständigkeitsgarantie („garantiert sauberer Code") ist bei dieser Größenordnung realistisch nicht möglich — weder maschinell noch durch menschliches Audit. Realistisch UND wirksam ist ein dreistufiges Vorgehen: **(1) Automatisierte Dead-Code-Erkennung** (schnell, maschinell, objektiv) — Skript das (a) jede Funktionsdefinition gegen tatsächliche Aufrufstellen im gesamten Code prüft, (b) jede `getElementById()`-Referenz gegen tatsächlich existierende `id=`-Attribute validiert, (c) duplizierte Code-Blöcke über Textähnlichkeits-Heuristik identifiziert — liefert eine konkrete priorisierte Fundliste statt vagem Bauchgefühl. **(2) Systematischer Modul-Audit** (mittlerer Aufwand, mehrere Sessions) — das erfolgreiche `calc_markov()`-Auditmuster vom heutigen Tag auf weitere kritische Funktionsgruppen ausweiten (alle `calc_*()`-Funktionen im Aggregator auf Return-Arity-Konsistenz, alle Fetch-Aufrufe systemweit, alle DOM-ID-Referenzen). **(3) Strukturelle Präventivmaßnahme (langfristig, Multi-Wochen-Projekt, NICHT Feierabend-Task):** Migration von Monolith zu ES6-Modulen (analog zum bereits laufenden `ko-modules`-Ansatz für gemeinsame Bausteine) — der eigentliche strukturelle Grund für die Fehleranfälligkeit ist die fehlende Modul-Trennung, nicht Stil/Sauberkeit im engeren Sinne. **Nächster konkreter Schritt (kommende Session, nicht heute):** Claude baut das Analyse-Skript aus (1), liefert eine faktenbasierte Fundliste, daraus wird ein priorisierter Cleanup-Sprint abgeleitet (gleiches Vorgehen wie der heutige Bug-Sprint). **Ergänzung (14.07.2026, Gemini-Vorschlag zur Diskussion gestellt, kein Beschluss):** Gemini schlug als Alternative eine sofortige Vollmigration vor — Vite-Build-Toolchain, ES6-Modul-Struktur (state/api/components getrennt), Pub/Sub-Store nach Redux-Vorbild, HTML-Partials statt Monolith. **Bewertung (Claude):** Technische Diagnose korrekt, Lösung ist Standard-Praxis und funktional richtig — aber teuerste/riskanteste Variante (neue Tool-Chain, neuer Deploy-Workflow, Multi-Wochen-Aufwand) für ein Problem, dessen tatsächliche Größe noch unbekannt ist. Zusätzliches Risiko: mitten in UIQ Phase 0 (laufender Track-Record-Uhr seit 02.07.) bindet eine Vollmigration Zeit und schafft Regressionsrisiko im Produkt, das gerade seinen Track Record aufbaut. **Reihenfolge bleibt wie oben festgelegt: erst Audit-Fakten, dann Entscheidung über den Reaktionsumfang** — Vollmigration ist eine mögliche, aber keine vorausgesetzte Konsequenz des Audits, und würde falls gewünscht als eigene STRATEGIE.md-Entscheidung mit explizitem Zeitrahmen behandelt, nicht parallel zu Phase 0. **Isoliert übernehmenswert unabhängig von der großen Frage:** das Pub/Sub-Store-Pattern aus dem Gemini-Vorschlag könnte inkrementell (ohne Build-Step/Migration) an einzelnen Stellen eingeführt werden, z.B. für die Ampel-/Regime-Daten, die informell bereits so funktionieren (`window._lastMseResult` + Custom Event `ko:regimeChanged`, siehe v323-Renderer-Vereinheitlichung selbigen Tages).

**✅ Audit durchgeführt + Priorität 1-3 umgesetzt (15.07.2026):** Skript aus (1) gebaut und ausgeführt — 557 Funktionsdefinitionen, 47 DOM-ID-Referenzen, 343 Duplikat-Fenster analysiert (axel-scanner v330/v331, ko-modules Commit 02644b8). **Wichtigster Fund:** calcMarkovRegime()/buildTransitionMatrix()/verifyMarkovLabels()/calcMarkovSignal() waren komplett inline in index.html dupliziert, byte-identisch zur CDN-Version aus ko-markov.js — da spätere function-Deklarationen im selben Scope frühere überschreiben, lief NUR die Inline-Kopie, die CDN-Version war toter Code trotz Ladens. Genau das von Gemini beschriebene "Multiple Sources of Truth"-Risiko, hier konkret nachgewiesen statt nur theoretisch. Behoben: Inline-Kopie entfernt. Weitere Fixes: updateRegimeCockpit() (totes Legacy-Widget, lief bei jedem Morning-Briefing-Abschluss unnötig mit inkl. echtem Yahoo-VIX-API-Call) entfernt; m-oil→m-oil2-Namensdrift in 2 aktiv genutzten Funktionen korrigiert (WTI-Ölpreis war immer "—"); 27 bestätigt tote Funktionen + 2 ungenutzte Exports entfernt (~560 Nettozeilen); Intermarket-Auto-Load-Gate in autoMakro() ergänzt (KI bekam sonst still Platzhalter-Daten ohne Nutzer-Warnung, analog MCM-Polling-Gate). Bewusst NICHT entfernt: listIndicators()/listByCategory() — vermutlich absichtlich vorbereitete Infrastruktur (Debug-Tool bzw. dokumentierte Zukunfts-Nutzung), nicht versehentlich tot. **Priorität 4 (offen, niedrige Dringlichkeit, rein kosmetisch):** mehrere sicher geguardete, aber dauerhaft wirkungslose Fundstellen — r-portfolio-rec/r-port-details (calcPortfolioRec zeigt nie etwas an), list-select (updateExistingWatchlist niemals aktiv), ki-dropdown-wrap (Dropdown-Sichtbarkeits-Toggle feuert nie), overheat-text/sektor-overheat-content (Sektor-Overheat-Text wird nie gerendert, beide Ziel-IDs fehlen), Reste der preset-select/ticker-preset-Namensdrift. Kein funktionaler Gewinn bei Fix, nur Code-Ehrlichkeit — bei Gelegenheit, kein eigener Sprint nötig.

20. **dataQuality-Flag im MCM-Context** *(21.07.2026, aus KIMI-Analyse-Reflexion)* — Heute generiert das Morning-Briefing manchmal mit unvollständigen MCM-Daten (einzelne Fetches fehlgeschlagen, DOM-Elemente noch nicht befüllt) ohne das dem Nutzer zu kommunizieren. Ein systematisches `dataQuality: 'full' | 'partial' | 'minimal'`-Flag in `buildMarketContext()` würde transparent machen wenn das Briefing auf unvollständiger Datenbasis erstellt wurde. **Umsetzungsort:** `ko-indicators-loader.js` — Zähle befüllte vs. erwartete Faktoren, leite daraus drei Qualitätsstufen ab, exponiere als `ctx.dataQuality`. Im MB-Tearsheet als kleiner Hinweis anzeigen wenn `partial` oder `minimal`. **Timing:** Post-Phase-0.5, beim nächsten ko-indicators-loader-Sprint (ein Nachmittag, niedrige Hürde, blockiert nichts). Quelle: KIMI-Analyse Juli 2026, destilliert auf den implementierbaren Kern.

21. **regimeConfidence-Anzeige** *(21.07.2026, aus KIMI-Analyse-Reflexion)* — Die MSE gibt heute ein Regime aus ohne Konfidenz-Information. An Tagen mit widersprüchlichen Signalen (z.B. BULL_QUIET bei ndx_breadth-caution) wäre „BULL_QUIET (62%)" informativer als nur „BULL_QUIET". Berechnung: (dominanter Score-Anteil / Gesamt-Score) × 100, adjustiert für Datenqualität. **Voraussetzung:** Track-Record-Daten aus ~60 Tagen Betrieb (Anfang September 2026) um Schwellen zu kalibrieren — was ist eine „hohe" vs. „niedrige" Konfidenz empirisch, nicht geraten. **Timing:** Phase-1-Einstieg, nach erstem Track-Record-Review (~Anfang September). Quelle: KIMI-Analyse Juli 2026.

22. **sizingMultiplier in der Strategie-Ampel** *(21.07.2026, aus KIMI-Analyse-Reflexion)* — Die Ampel zeigt heute nur Farben (grün/amber/rot). Ein numerischer Sizing-Faktor pro Gate (z.B. Momentum 🟡 0.6×) würde die Trading-Entscheidung direkt unterstützen: wie groß soll die Position sein, nicht nur ob sie erlaubt ist. **Voraussetzung:** Kalibrierung der Multiplikatoren erfordert empirische Treffer/Fehlschlag-Raten pro Strategie pro Regime — mindestens 60-90 Tage Track-Record. Jeder Wert vor diesem Zeitpunkt wäre geraten, nicht evidenzbasiert. Die MB-STATEMENT-DATA-MATRIX.md §4.3 hat Regime-basierte Positions-Sizing-Multiplikatoren konzeptionell bereits vorgedacht — das ist die Grundlage für die spätere Implementierung. **Timing:** Phase-1-Einstieg, nach erstem Track-Record-Review (~Anfang September), gemeinsam mit №21. Quelle: KIMI-Analyse Juli 2026.

23. **✅ ERLEDIGT (30.07.2026) — ko-prompts-registry Sprint 2 (Modularisierung Stufe 1)** — Drei verbliebene Inline-Prompt-Strings aus index.html in ko-prompts.js externalisiert: (1) `getIntermarketPrompt(ctx)` — der lange Intermarket/Makro-Analyse-Prompt aus `autoMakro()` (JSON-Output: verdict/verdictText/factors). (2) `getOversoldPrompt(ctx)` — Oversold-Rebound-Scan-Prompt aus `runOversoldScan()`. (3) `getMetaAnalysisPrompt(ctx)` — Backtesting Meta-Analyse-Prompt aus `runMetaAnalysis()`. **Ergebnis:** Alle KI-Call-Prompts in index.html sind vollständig über `KoPrompts.*` gesteuert — kein einziger Inline-Prompt-String mehr in index.html. ko-prompts.js v2.4.0, axel-scanner v414 (30.07.2026).

24. **✅ ERLEDIGT (30.07.2026) — ko-indicators-registry Sprint (Modularisierung Stufe 2)** — Bidirektionales Strategie↔Leaderboard-Mapping als Single Source of Truth in ko-prompts.js verankert. Zwei separate, manuell gepflegte Tabellen (`STRATEGY_TO_LB` und `_lbToStrat`) hatten bereits mehrfach zu Bugs geführt (Bugfix 21.07.: `short_fading → fading_short`; Bugfix 17.07.: Namensdrift `options_csp`). **Lösung:** `lbKey`-Feld zu allen 14 Strategie-Objekten in `STRATEGIES` ergänzt; neue API-Methoden `KoPrompts.getLbKey(stratId)`, `KoPrompts.stratFromLb(lbKey)`, `KoPrompts.getStratToLbMap()`. Beide Tabellen aus index.html entfernt, 5 aktive Call-Sites umgestellt (`renderGateWidget`, `runBestOpportunityKI`, `runAlphaLbKI`). ko-prompts.js v2.5.0, axel-scanner v415 (30.07.2026). **Bestandsaufnahme-Lernpunkt:** Ursprünglich als DOM-Read-Umbau (→ `getIndicatorValue()`) geplant — Analyse ergab dass `getIndicatorValue()` intern ebenfalls `getElementById()` macht und für reine DOM-Reads ohne aggregatorKey-Fallback keinen funktionalen Gewinn bringt. Scope auf das tatsächliche Multiple-Sources-of-Truth-Problem (Mapping-Tabellen) umgelenkt.

28. ➡️ UMGEWIDMET → Refundex (05.08.2026) **Journal-Modul** *(02.08.2026)* — Architektur-Entscheidung: Trade-Journal gehört nicht in UIQ (DSS §0-Filtertest: ein Journal-Eintrag ist kein Entscheidungs-Werkzeug, sondern Positions-Bewirtschaftung nach dem Trade). Richtige Heimat: **Refundex** — dort ist Flex-Query-Anbindung vorhanden, P&L kommt automatisch aus IBKR-Export statt manuell, und die Steuerrelevanz ist direkt angebunden. UIQ-Grundgesetz §3 (Funnel-Strategie): Entscheiden=UIQ, Bewirtschaften=Refundex/Premium Options. Kein UIQ-Code nötig oder gebaut. Refundex-Backlog-Eintrag folgt in separater Session.

29. **MSE Regime-History-Flag + NEUTRAL als 5. Regime** *(07.08.2026, aus Analyse MSE-Zustandslosigkeit)* — **Kernproblem:** Der MSE klassifiziert jeden Tag zustandslos — er kennt nur den aktuellen VIX3M/VIX-Ratio und VIX-Wert, aber nicht den Übergangsvektor. Zwei Tage mit identischem Ratio=1.03 bekommen das gleiche Label `POST_PANIC_REVERSION`, obwohl sie fundamental verschiedene Marktphasen sein können: (A) Markt erholt sich aus Backwardation (`STRESS → POST_PANIC`, Ratio steigt) vs. (B) Markt schwächt ab aus Bull (`BULL_QUIET → POST_PANIC`, Ratio fällt). Heute erhalten beide **identische Strategie-Gates** — das ist suboptimal.

30. **Makro-Regime-Trendanalyse + Meta-Signal-Architektur** *(07.08.2026, aus Analyse Datensatz-Inventar)* — Natürliche Erweiterung von Backlog №29: Die History-Flag-Logik (Übergangsvektor aus Zeitreihen) systematisch auf alle UIQ-Datensätze anwenden und in einer Meta-Beziehung bündeln.

   **Inventar — drei Klassen von Datensätzen:**

   *Klasse A — Zeitreihen mit Verlauf (sofort vektorisierbar):*
   VIX/VIX3M/VVIX/SKEW (252T, täglich), VIX3M/VIX-Ratio (252T, regimeContext bereits implementiert №29), HY-Spread FRED (300 Obs, wöchentlich), Net Liquidity FRED (120 Obs, wöchentlich), Zinsstruktur 10J-2J/10J-3M (FRED, täglich)

31. **IBKR API-Erweiterung — Marktdaten, Fundamentals, Options-Chains** *(07.08.2026, frühe Morgenstunden)* — Konzeptionelle Weichenstellung: Klare Trennung zwischen dem was wir haben und dem was möglich wäre.

   **Was wir haben — Flex Web Service (implementiert, v5.30.0):**
   Reporting-Export für abgeschlossene Trades, Positionen, Dividenden, QSt.
   Kein Live-Zugang, kein Ticker-Universum, keine Marktdaten.
   Zweck: Refundex (Steuer, Journal), nicht UIQ (Entscheidung).

   **Was möglich wäre — IBKR Client Portal (CP) API:**
   REST-API ohne TWS-Installation, OAuth2, JSON-Responses.
   Basis-URL: `https://localhost:5000/v1/api/` (CP Gateway lokal) oder
   `https://api.ibkr.com/v1/api/` (Cloud-Variante, beta).

   *Globale Ebene (Market-Regime + Macro-Regime):*
   - Historische OHLCV für beliebige globale Indizes (DAX, Nikkei, EM, etc.)
     → Macro-Regime nicht mehr US-zentrisch (nur VIX/FRED)
     → Globale Breadth: wie viele Märkte sind gleichzeitig im Bull-Modus?
   - Sektoren-Rotation aus globalen ETFs (MSCI World Sectors)
   - FX-Crosses (EUR/USD, USD/JPY) als Makro-Signal

32. ✅ **ERLEDIGT (24.08.2026) — Testgürtel Regime-Pfad** *(SWOT W1/W2/T3, 07.08.2026)* — Unit-Tests für: `_ratio_to_regime()`-Äquivalent, Regime-Klassifikation mit beiden Ratio-Konventionen (VIX/VIX3M und VIX3M/VIX), `calc_regime_history_flag()` (alle 5 Szenarien bereits manuell getestet → formalisieren). Ablage: `ko-aggregator/tests/test_regime.py`. Schützt das wertvollste Asset: jeder Scoring-Bug der rückwirkend entdeckt wird kontaminiert den Track-Record. **Verifikation 24.08.2026:** Testdatei existierte bereits (25 Tests, alle grün), aber Zeile-für-Zeile-Abgleich mit `classify_regime_v2()` deckte eine echte Lücke auf — der GEX<0-Override-Zweig war komplett ungetestet. 6 neue Tests ergänzt (Override greift bei BULL_QUIET/BULL_FRAGILE, greift NICHT bei POST_PANIC/STRESS_UNSTABLE). 31/31 Tests grün, committed & aus dem Live-Commit erneut verifiziert. Hash `571d527e6e0351f81de11a42c27b525b7e9e70d1`.

33. ✅ **ERLEDIGT (bereits 07.08.2026, verifiziert 24.08.2026) — Ratio-Konvention härten** *(SWOT W2, 07.08.2026)* — `vix_term['ratio']` umbenennen zu `vix_term['ratio_vix_vix3m']` (oder zweites Feld `ratio_3m_1m` ergänzen). Dem Bug-Klasse den Namen wegnehmen: aktuell koexistieren VIX/VIX3M (fetch_vix_term) und VIX3M/VIX (Regime-Klassifikation) im selben Datenobjekt — jede neue Funktion die `ratio` konsumiert kann den v4.3-Bug reproduzieren. **Kleiner PR, große Wirkung. Umsetzung:** zweites Feld `ratio_3m_spot` ergänzt statt Umbenennung (Kompatibilität gewahrt), mit explizitem Warnkommentar im Code. **Verifikation 24.08.2026:** vollstaendiger Codebase- + Client-Grep (`ko-market-state.js`, `axel-scanner/index.html`) bestaetigt — das alte, mehrdeutige `ratio`-Feld hat aktuell null echte Konsumenten (Client berechnet sein `vixRatio` sogar unabhaengig selbst aus Live-Yahoo-Daten).

34. **Backtest-Skript 2007–2026** *(SWOT W7/O2/Go-Kriterium 2, 07.08.2026)* — Historischer Regime-Backtest auf VIX3M-Historie (Yahoo: ^VIX3M ab 2007). Metrik: hätte die Regime-Gate-Logik eine naive Baseline (200T-Momentum × Volatilität) über rollende 12M-Fenster geschlagen? Ersetzt den unterpowerten prospektiven Validierungsrahmen (Ebene 1 braucht n=20 je Kategorie — historisch sofort verfügbar). Output: Equity-Kurve je Regime, Trefferquote, Max-Drawdown. **Go-Kriterium 2 für Kommerzialisierung.**

    **⚠️ WIEDER GEÖFFNET — NICHT VALIDIERT (26.09.2026).** Der Nachweis vom
    26.08.2026 ist ungültig (Look-ahead-Fehler); Go-Kriterium 2 ist nach
    heutigem Stand nicht belegt. Die Regime-Engine und ihre mögliche
    Risikofilter-Funktion bleiben davon getrennt Gegenstand der Forschung.

    - **Fehler:** `refundex/engine/backtest_2007_2026.py` berechnet
      `strat_A_ret = spy_ret * in_market_A` ohne zeitliche Verschiebung. Das
      Regime wird aus den VIX/VIX3M-Schlusskursen von Tag t bestimmt und auf
      die Rendite desselben Tages t angewendet. Da der VIX an Verlusttagen
      steigt, „kennt“ das Gate den Verlust, den es vermeidet (mittlere
      Tagesrendite an STRESS-Tagen: −0,71 % am selben Tag, +0,17 % am
      Folgetag). Korrekt: Regime von t → Position für t+1 (`shift(1)`), wie
      bereits in `ko-aggregator/analysis/regime_compare/dsr_check.py`
      (23.08.2026) umgesetzt — dessen Ergebnis („kein Modell statistisch
      robust gegenüber Buy & Hold“) wurde vor dem ✅ am 26.08. nicht
      gegen den neuen Lauf abgeglichen.
    - **Reproduktion (26.09.2026, Forschungsfassung, nicht extern geprüft)** mit
      `ko-aggregator/analysis/regime_gate_backtest_v2.py` v2.1: identische
      Klassifikation; CBOE-VIX/VIX3M; S&P-500-Preisindex ohne Dividenden aus
      `DIX_GEX_History.csv`; 2011-05-02 bis 2026-08-19 (3.848 Handelstage;
      34 verworfene Tage = US-Feiertage mit CBOE-Zeilen, kein Forward-Fill);
      Signal Schluss t → Position für Rendite t+1; 5 bp je Positionswechsel;
      DSR mit dokumentierter Testfamilie (Gate A, Gate B, regime_v1/v2/5f →
      n_trials = 5). Eingebauter Perturbationstest bestätigt: korrekte
      Variante 0/25 Look-ahead-Verletzungen, fehlerhafte Variante 23/25.

      | Variante | Sharpe | CAGR | Max DD | investiert | Wechsel/Jahr |
      |---|---|---|---|---|---|
      | Buy & Hold | 0,75 | 12,0 % | −33,9 % | 100 % | 0 |
      | Gate A, ohne Lag (Fehler) | 1,57 | 22,6 % | −24,3 % | 95,0 % | 7,3 |
      | **Gate A, mit Lag (korrekt)** | **0,74** | 9,8 % | −26,9 % | 95,0 % | 7,3 |
      | Gate B, ohne Lag (Fehler) | 2,92 | 32,5 % | −8,7 % | 76,8 % | 20,3 |
      | **Gate B, mit Lag (korrekt)** | **0,60** | 5,8 % | −24,1 % | 76,8 % | 20,3 |

      Kostensensitivität Gate A korrekt: 0 bp → 0,76; 20 bp → 0,66 (Gate B:
      0,69 bzw. 0,30). ~~DSR beider Gates in allen Varianten 0,00 (nicht
      signifikant).~~ *(4.33: Rechenartefakt des DSR-Moduls v1, s. Korrektur 4.33
      unten.)* Ohne Lag reproduziert die Rechnung das dokumentierte
      Muster (1,76 bzw. 3,26 mit SPY inkl. Dividenden); mit Lag verschwindet
      der Renditevorsprung.
      Verbleibender, schwächerer Befund: etwas geringerer Max-Drawdown
      (−26,9 % vs. −33,9 %) bei niedrigerer Rendite — Risikofilter-Eigenschaft
      ja, Renditevorteil eines Long/Flat-Gates nein.
    - **Nicht betroffen:** die Trennschärfe-Tests `analysis/regime_v2_backtest.py`
      und `analysis/regime_compare/economic_test.py` (Vorwärtsrenditen ab t,
      zeitlich korrekt).
    - **Herkunft „1,66“ (Korrektur der Korrektur):** Sehr wahrscheinlich
      derselbe fehlerhafte Skriptlauf vom 07.08.2026 (Start 2007 via yfinance):
      SWOT 07.08. beschreibt 1,66 als „Regime-Gates schlagen naive Baseline“
      mit MaxDD −23 % (= Gate-A-Wert dieses Skripts), Skript-Header datiert
      07.08.2026. Einen eigenständigen „DCE-Score-Ranking-Backtest“ gibt es in
      keinem geprüften Repo (ko-aggregator, UIQ-Suite, refundex). Die
      Zuordnung „1,66 = DCE-Backtest“ vom 10.08. war damit vermutlich selbst
      eine Fehlzuordnung (Indizienschluss, nicht durch Neulauf des
      07.08.-Stands verifiziert).
    - **Offen / nächster Schritt:** Go-Kriterium 2 neu definieren und vorab
      fixieren (Kriterium vor dem Test, kein Tuning), dann mit Lag,
      Kosten und DSR prüfen — verbindet sich mit №69 B (Faber-10M-SMA-Vergleich).
      Referenzen auf „Sharpe 1,66/1,76“ in Doku und Übergabeprotokollen
      gelten als überholt. Bis dahin extern keine Backtest-Kennzahlen nennen.
      *(4.33: Go-Kriterium 2 ist inzwischen neu definiert, s. unten.)*

    **KORREKTUR 4.33 (26.09.2026) — DSR-Einheitenfehler, Benchmark-Test als
    Maßstab, Go-Kriterium 2 neu gefasst. Status №34: NICHT BESTANDEN für die
    geprüften Varianten — erneut zu prüfen mit neuen, vorab fixierten
    Varianten.**

    - **DSR-Modul fehlerhaft (v1, 18.08.2026):**
      `ko-aggregator/analysis/deflated_sharpe_ratio.py` setzte die
      annualisierte Sharpe Ratio zusammen mit der Anzahl täglicher
      Beobachtungen in die Standardfehler-Formel ein (Standardfehler Faktor
      ~11 zu klein: 0,023 statt 0,259) und nutzte einen unrealistischen
      Default `sr_std_across_trials = 1,0` (erwartete Max-Sharpe unter H0
      1,19 statt ~0,11). Folge: DSR ≈ 0 für jede Gate-Variante, DSR = 1 für
      Buy & Hold — ein Rechenartefakt. **Betroffen und damit nicht mehr als
      Befund verwendbar:** „DSR 0,00“ in 4.32 (oben, durchgestrichen) und
      die DSR-Werte aus `analysis/regime_compare/dsr_check.py` vom 23.08.2026
      (Aussage „keines der drei Modelle statistisch robust gegenüber Buy &
      Hold“ in `docs/REGIME-BACKTEST-VALIDIERUNG.md`, Nachtrag 23.08., sowie
      der DSR-Testlauf in `docs/Backlog-marketstate-2026-08-18.md`,
      Eintrag 4). Die dort berichteten rohen Sharpe Ratios (0,76/0,80/0,62)
      waren korrekt.
    - **Korrigiert:** `deflated_sharpe_ratio.py` v2.0 (einheitliche Perioden,
      `sr_std_across_trials_ann` Pflichtparameter, Selbsttests mit bekannten
      Erwartungswerten: E[max] von 5/10 Standardnormalen, Standardfehler
      gegen Simulation, Falsch-Positiv-Rate unter H0 ≈ 5 %). Korrigierte DSR
      (Testfamilie n = 5, beobachtete Streuung 0,088): Gate A 0,99,
      Gate B 0,97. **Das ist kein Vorteilsnachweis** — die DSR prüft nur
      „Sharpe > 0 nach Mehrfachtest-Korrektur“, was Buy & Hold ebenso erfüllt.
    - **Maßgeblicher Test ab 4.33: tägliche Differenzrendite gegenüber Buy &
      Hold** (Newey-West-Standardfehler, 5 Lags, einseitig „Gate besser“),
      umgesetzt in `analysis/regime_gate_backtest_v2.py` v2.2 und
      `analysis/regime_compare/dsr_check.py` v2.0. Ergebnisse (Forschungsläufe
      26.09.2026, S&P-500-Preisindex ohne Dividenden, 2011-05-02 bis
      2026-08-19; Gates mit 5 bp Kosten, regime_v1/v2/5f wie am 23.08. ohne
      Kosten):

      | Variante | Differenz p. a. | Information Ratio | t (Newey-West) | p einseitig |
      |---|---|---|---|---|
      | Gate A, Lag 1 (idealisiert) | −2,5 % | −0,25 | −1,26 | 0,90 |
      | Gate A, Lag 2 (konservativ) | −3,0 % | −0,31 | −1,49 | 0,93 |
      | Gate B, Lag 1 | −6,7 % | −0,48 | −2,18 | 0,99 |
      | Gate B, Lag 2 | −6,4 % | −0,47 | −2,11 | 0,98 |
      | regime_v1, Lag 1 | −2,2 % | −0,22 | −1,08 | 0,86 |
      | regime_v2, Lag 1 | −1,9 % | −0,19 | −0,91 | 0,82 |
      | regime_5f, Lag 1 | −4,6 % | −0,42 | −2,00 | 0,98 |

      Keine Variante schlägt Buy & Hold; alle Vorzeichen negativ.
      Deskriptiv: niedrigere Max-Drawdowns (Gate A −26,9 %/−25,1 % vs.
      −33,9 %) bei niedrigerer Rendite.
    - **Ausführungsmodell:** Lag 1 = Handel zum Schlusskurs, obwohl das
      Signal (VIX-Schluss ~16:15 ET) erst danach vorliegt — idealisiert.
      Lag 2 = konservative Verzögerungs-Sensitivität, kein Beleg für
      ausführbare Trades. Eine echte Eröffnungskurs-Simulation ist mit den
      vorhandenen Daten nicht möglich (keine S&P-500-Eröffnungskurse im Repo)
      — dokumentierte Einschränkung.
    - **Weitere Prüfungen (automatisch im Skript):** Look-ahead-Perturbationstest
      (Lag 1/2: 0/25 Verletzungen; fehlerhafte Lag-0-Variante 23/25),
      Kalenderprüfung (einzige Lücke > 2 Werktage: 31.10.2012, Hurrikan
      Sandy; 34 verworfene CBOE-Feiertagszeilen), Initialisierung der ersten
      Position dokumentiert (Einfluss 0 bp bei Lag 1, −34 bp bei Lag 2).
    - **Go-Kriterium 2 — Neufassung 4.33 (vor jedem weiteren Test fixiert,
      kein Tuning):** Ein Regime-Gate besteht nur, wenn (1) die tägliche
      Differenzrendite gegenüber Buy & Hold (gleiche Preisreihe, gleicher
      Zeitraum) in der Lag-1-Variante mit 5 bp Kosten im einseitigen Test
      mit Newey-West-Standardfehler bei 5 % signifikant positiv ist **und**
      (2) die mittlere Differenz bei Lag 2 sowie bei 20 bp Kosten positiv
      bleibt. DSR, CAGR und Max-Drawdown werden berichtet, sind aber kein
      Go-Kriterium. Jede neue Variante (z. B. №69 B, Faber-10M-SMA) wird in
      die Testfamilie aufgenommen, auch wenn sie verworfen wird. *Offen als
      separate Entscheidung (Axel):* ob eine reine Risikofilter-Eigenschaft
      (geringerer Drawdown ohne Renditevorteil) als eigenes, getrennt
      definiertes Kriterium gelten soll.
    - **Einordnung:** Das Ergebnis gilt für die geprüften einfachen
      Long/Flat-Gates dieses Klassifikators und diesen Zeitraum. Es ist
      **keine allgemeine Widerlegung** des Regime-Moduls: Dessen Rolle als
      Kontext- und Risikoinformation (Strategie-Ampeln, Trennschärfe-Tests
      in `regime_v2_backtest.py`/`economic_test.py`) ist davon getrennt zu
      bewerten.

    ~~**✅ ERLEDIGT (26.08.2026)**~~ *(überholt, s. oben)* — `refundex/engine/backtest_2007_2026.py` tatsächlich
    ausgeführt (VIX/VIX3M aus CBOE-Rohdaten, `data/raw_data/VIX3M_History.csv`;
    SPY via yfinance). Ergebnis:

    | Strategie | CAGR | Max DD | Sharpe | % investiert |
    |---|---|---|---|---|
    | Buy-and-Hold SPY (Baseline) | 14,45% | -33,7% | 0,88 | 99,7% |
    | Regime-Gate A (kein STRESS) | 26,19% | -23,3% | **1,76** | 94,8% |
    | Regime-Gate B (nur BULL_QUIET) | 37,26% | -8,5% | 3,26 | 76,3% |

    Gate-A schlägt die Baseline im Sharpe (1,76 vs. 0,88); in den Krisenfenstern
    greift die Sperre sichtbar (Eurokrise: SPY -4,4% vs. Gate-A +20,7%; COVID:
    -9,2% vs. +3,2%). ~~**Go-Kriterium 2 damit erfüllt.**~~ *(überholt 26.09.2026: Look-ahead-Fehler, s. oben)*

    **Zwei Einschränkungen, bewusst nicht geglättet:**
    - **Zeitraum real 18.09.2009–05.08.2026, nicht 2007–2026.** Die "ab 2007"-
      Annahme im obigen Original-Eintrag stützte sich auf eine nie
      gegengeprüfte Yahoo-Notiz; CBOE hat VIX3M nachweislich erst ab
      18.09.2009 berechnet (offizielles First Value Date). Damit fehlt die
      Finanzkrise 2008/09 komplett — die schwerste Stress-Episode, für die
      STRESS_UNSTABLE ursprünglich gedacht ist, ist nicht im Test. Das
      relativiert die Aussagekraft spürbar. Eine geprüfte Drittanbieter-Quelle
      für 2006–2009 (`rtkyboba/vrp-regime-detection-strategy`) wurde bewusst
      NICHT eingebunden, da unklar ist, ob es sich um echte CBOE-Historie oder
      eine nachträgliche Rekonstruktion handelt — eine Naht zwischen zwei
      unterschiedlich konstruierten Datenreihen genau an der Finanzkrise wäre
      ein neues, unkontrolliertes Risiko für die Aussagekraft. Käme allenfalls
      als separat gekennzeichnete Explorationsanalyse infrage, nie als Teil
      dieses offiziellen Ergebnisses.
    - **Sharpe 1,76 ist ein neuer, unabhängiger Wert** — nicht zu verwechseln
      mit dem älteren, falsch zugeordneten "1,66" aus dem DCE-Score-Ranking-
      Backtest (siehe `docs/REGIME-BACKTEST-VALIDIERUNG.md`, Nachtrag
      23.08.2026: jener Wert gehört zu Gate A des DCE-Backtests, hat keine
      Regime-Dimension und war fälschlich als Regime-Validierung zitiert
      worden — reiner Namenszufall zwischen den beiden "Gate A"-Bezeichnungen).


35. ✅ **ERLEDIGT (24.08.2026) — yfinance pinnen + Degradations-Pfad** *(SWOT W4/T2, 07.08.2026)* — Zwei Maßnahmen: (a) `pip install yfinance==X.Y.Z` im GHA-Workflow (aktuell ungepinnt → Breaking-Changes schlagen ungefiltert durch); (b) Bei yfinance-Fetch-Fehlern: Vortages-KV weiterverwenden statt Lauf-Abbruch (`degraded_mode: true` im Output). Ein yfinance-Ausfall ist heute Totalausfall, nicht degradierter Lauf. **Defensive Maßnahme, ~1h. Stand 24.08.2026:** (a) war bereits erledigt (`yfinance==1.5.2` gepinnt, 07.08.2026). (b) war zur Haelfte erledigt: KV-Erhalt + sauberer Exit funktionierten bereits, aber das versprochene `master['meta']['degraded']`-Flag war strukturell nie erreichbar (Exit passiert vor Bau des master-Dicts) — Frontend hatte keine Moeglichkeit, veraltete Daten zu erkennen. Fix: separater KV-Key `degraded_status` (gesetzt bei Degradation, zurueckgesetzt bei naechstem Erfolg) + Frontend-Erweiterung von `checkDataFreshness()` mit praeziser Meldung statt der irrefuehrenden generischen Warnung. Aggregator-Commit `3e62d94ed754e83d9e8d2239a417af53f632d820`, Frontend-Commit `537b206784457ef601510ca39ccc43b2c116e6e2` — beide verifiziert.

36. **Rechtsgutachten beauftragen** *(SWOT T1/Go-Kriterium 1, 07.08.2026)* — WpHG/WpIG-Grenze: Finanzanalyse vs. Anlageberatung. Laut STRATEGIE.md ~800 €, laut SWOT billigster existenzieller Risiko-Abbau der gesamten Roadmap. Muss vor dem ersten zahlenden Kunden stehen — kein Grund zu warten da unabhängig vom Feature-Stand. **Nicht-technisch, aber Kommerzialisierungs-Blocker.**

    **Konkrete Fragen für den Fachanwalt (ergänzt 27.08.2026, aus Legal-Briefing-Audit
    und Folgediskussion — Kontext: Draft 1.0 des Legal Briefings + mündliche
    Vorabeinschätzung eines Nicht-Fachanwalts-Freundes, der Abschnitte 9–11 als
    korrekturbedürftig einstufte):**

    a) **Reicht "regelbasiert + offengelegte Kriterien" als Abgrenzung?** Wo genau
    verläuft die Linie zwischen einem zulässigen Scanner/Screener (Ranking nach
    transparenten technischen Kriterien wie RSI, MACD, HVP, Minervini-Score,
    EMA-Abstand — Analogie: Finviz, TradingView-Screener) und einer "Finanzanalyse"
    bzw. "Anlageempfehlung" i.S.d. Art. 3 Abs. 1 Nr. 34/35 MAR? Reicht es, dass die
    Selektion/Rankierung nach objektiven, dem Nutzer offengelegten Regeln erfolgt,
    unabhängig von der sprachlichen Rahmung ("Top-Kandidat" vs. neutraler Score)?

    b) **Verschärft oder entschärft eine namentliche Ticker-Selektion aus einem
    großen Universum (z.B. "Top-15 von 700+ Tickern") die Einordnung**, selbst wenn
    keine explizite Kauf-/Verkaufssprache verwendet wird?

    c) **"Bring-your-own-AI"-Idee (von Axel aufgeworfen, von Claude als riskant
    eingeschätzt, aber nicht rechtsverbindlich zu klären):** Wäre es zulässig, dem
    Nutzer einen reinen Metriken-Block (ohne UIQ-seitige Interpretation) plus von
    UIQ vorformulierte "Prompt-Empfehlungen" zur Weiterverarbeitung in einer
    eigenen, externen KI-Umgebung des Nutzers mitzugeben — mit dem Ziel, dass der
    Nutzer darüber selbst zu einer Kauf-/Verkaufsentscheidung kommt? Oder ist das
    eine Umgehungskonstruktion, die die Einordnung eher verschärft, weil die
    erkennbare Zweckrichtung (Kauf-/Verkaufsentscheidung) unverändert bleibt und
    UIQ die dafür nötige Anleitung aktiv mitliefert?

    d) **Wo genau darf die Grenze zwischen "Datenlage beschreiben" und
    "Interpretation/Schlussfolgerung anbieten" für Public-User liegen**, ohne dass
    das Produkt seinen entscheidungsunterstützenden Wert verliert? Insbesondere:
    sind Formulierungen wie "Score X/100 — erfüllt Y von Z Kriterien" oder
    "beobachtenswert, da [Kriterium]" bereits unproblematisch, oder wo beginnt die
    Grauzone?

    e) Sind die aktuell laut Prompt-Text bereits BaFin-konform gehaltenen §1-WpHG-
    Klauseln in den Public-Prompts (`ki_briefing_public`, `morning_public`,
    `deep_dive_public` in `ko-ai.js`, sowie der serverseitige `daily_market_snapshot`-
    Prompt in `market_aggregator.py`) inhaltlich ausreichend, oder fehlt dort etwas
    Grundsätzliches?

    **Kontext für den Anwalt:** UIQ befindet sich in geschlossener Beta (kein
    öffentlicher Launch), Go/No-Go-Termin für Kommerzialisierung Dezember 2026. Ein
    parallel begonnener technischer Refactoring-Pass (Backlog №60–62) entfernt
    bereits konkrete Trade-Parameter (Entry/Stop/Ziel/Positionsgröße/Strike/DTE/
    Delta) und werbliche Sprache ("beste Chance", "Handlungsempfehlung") aus der
    Public-Version, unabhängig vom Ausgang dieses Gutachtens — die obigen Fragen
    entscheiden, wie weit dieser Rückbau gehen muss bzw. gehen darf, ohne den
    Public-User-Nutzen zu entwerten.



   *Ticker-Ebene (Aggregator-Universum):*
   - **Fundamentaldaten**: EPS, Revenue-Wachstum, KGV, Debt/Equity direkt von IBKR
     → ersetzt fehlende Fundamentals in Composite Score
     → Value-Leaderboard auf echten Daten statt Näherungswerten
   - **Earnings-Kalender**: Earnings-Date + EPS-Estimate direkt je Ticker
     → Strategie-Gates: automatisch kein Entry 5T vor Earnings (heute manuell)
     → Earnings-Surprise-Historie für Qualitäts-Score
   - **Options-Chain**: IV, Greeks (Delta/Theta/Vega), OI, Volume je Strike
     → IV-Rank aus echten Daten (heute: Approximation via HV-Percentile)
     → CSP/CC: optimale Strike-Wahl automatisiert (Delta-Target statt Daumenregel)
     → PCR direkt je Ticker (nicht nur Markt-PCR)
   - **Short Interest**: Days-to-Cover, Short-Float
     → Squeeze-Risk-Indikator auf echten Daten (heute: calc_squeeze_risk approximiert)

37. **OptionsCoach + OptionsDoktor — KI-gestützter Options-Coaching-Assistant** *(07.08.2026, aus Analyse Flex-XML-Datenbasis)*

   **Kernidee:** Die Kombination aus echten Trade-Daten (Flex-XML 2023–2026), Marktdaten zum Eröffnungszeitpunkt (UIQ: Regime, IV-Rank, RSI), steuerlicher Einordnung (Refundex) und KI-Analyse (Claude) ergibt ein Coaching-Tool das es so nirgendwo gibt.

   **Zwei Modi:**

   *OptionsCoach (prospektiv — vor dem Trade):*
   Prüft vor Eröffnung: Regime-Check (UIQ), Earnings-Gate, IV-Rank-Attraktivität,
   Delta-Auswahl je Regime, Positionsgröße. Verhindert bekannte Fehler systematisch.

   *OptionsDoktor (retrospektiv + laufend — nach/während dem Trade):*
   → Laufende Position: Delta gestiegen? Rollen vs. Rückkauf vs. Hedge vs. Halten.
     Konkrete Handlungsoptionen mit steuerlicher Konsequenz je Option.
   → Abgeschlossene Position: Diagnose — was lief schief?
     Vergleich mit alternativer Strategie. Lernpunkt extrahiert.
   → Lernmuster-Engine: über 50+ Trades hinweg Muster erkennen.
     "In 8/10 Rolls war RSI > 65 bei Eröffnung — du eröffnest CSPs zu spät."

39. **RS-Linien-Neuhoch (rs-line-new-high)** *(08.08.2026, aus Pine-Script-Review IOS Institutional Momentum Engine v3.0)*
    **Kernidee:** Die klassische O'Neil/Minervini-Diagnose: die relative-Stärke-*Linie* eines Tickers macht ein neues Hoch *bevor* der Kurs ein neues Hoch macht — starkes Frühwarnsignal für institutionelle Akkumulation.
    **Abgrenzung zu №14 (RS-Rank):** RS-Rank = Querschnitts-Perzentil aller Ticker ("besser als X% des Universums heute"). RS-Linien-Neuhoch = Zeitreihen-Messung pro Ticker ("eigene RS-Linie auf 63-Tage-Hoch"). Beides ist unabhängig und komplementär.
    **Berechnung (server-seitig, §2.4):**
    `rs_line = close / bench_close` (Bench = SPY, täglich)
    `rs_line_new_high = rs_line >= max(rs_line, 63)`
    Datenbasis: yfinance SPY-OHLCV bereits im Aggregator vorhanden. Kein neuer Datenfeed.
    **Gewichte:** Keine direkte Score-Integration vor Backtest via `backtest_2007_2026.py` (§2.4).
    Zunächst als binäres Feld `rsLineNewHigh: bool` im Snapshot + Display im DeepDive.
    **Visualisierung:** Grünes Flag-Icon im DeepDive-Block wenn True — kein Score-Beitrag vor Validierung.
    **Priorität:** Mittel. **Trigger:** Nächster Aggregator-Indicators-Sprint.
    **Nicht bauen vor:** Backtest-Validierung (№34) abgeschlossen.
    Verwandt mit: №14 (RS-Rank), №34 (Backtest), Pine-Script IOS IME v3.0 rs006.

40. **OBV-Trend als Akkumulations-Proxy** *(08.08.2026, aus Pine-Script-Review IOS Institutional Momentum Engine v3.0)*
    **Kernidee:** On-Balance-Volume > seiner 20-Tage-SMA zeigt netto-institutionellen Kaufdruck — ohne neue Datenquelle, nur aus vorhandenen OHLCV-Daten.
    **Berechnung (server-seitig, §2.4):**
    `obv = cumsum(volume * sign(close - close[1]))`
    `obv_signal = obv > sma(obv, 20)` → bool
    `obv_trend = (obv - obv[10]) / abs(obv[10])` → normierter Anstieg
    Datenbasis: Volume bereits in yfinance-Daten. Kein neuer Datenfeed.
    **Gewichte:** Keine direkte Score-Integration vor Backtest (§2.4).
    Zunächst als Felder `obvAboveMa: bool` + `obvTrend: float` im Snapshot.
    **Abgrenzung:** Kein Ersatz für FINRA-DIX (Dark Pool) — OBV ist börsenöffentliches Volumen.
    Ergänzt die bestehende institutionelle Signalkette (Distribution Days, McClellan).
    **Priorität:** Mittel. **Trigger:** Nächster Aggregator-Indicators-Sprint (gemeinsam mit №39).
    **Nicht bauen vor:** Backtest-Validierung (№34).
    Verwandt mit: №39 (RS-Neuhoch), №34 (Backtest), Pine-Script IOS IME v3.0 ib005/ib006.

41. **Portfolio Heat + Hard-Penalty-Capping als DCE-RiskEstimator-Baustein** *(08.08.2026, aus Pine-Script-Review IOS Position & Risk Engine v2.0)*
    **Zwei untrennbare Konzepte — gemeinsam ein DCE-Baustein:**

    *Portfolio Heat (C):*
    Summe aller offenen Risiken als % des Account-NAV vs. einem konfigurierbaren Maximum (z.B. 8%).
    `portfolio_heat = sum(risk_per_position%) über alle offenen Positionen`
    Beantwortet: "Wie viel Risiko habe ich bereits eingegangen — *bevor* ich diesen Trade eröffne?"
    Direkte Eingabe in DCE `position_size`-Output (§4b: EVT-VaR + Portfolio-Heat → RiskEstimator).
    **Wichtig:** Kein freistehender Score — ein zweiter Positions-Sizing-Entscheider außerhalb der DCE
    widerspräche dem Singularitäts-Prinzip (analog §2.6 für Regime).

    *Hard-Penalty-Capping (D):*
    Verletzungen (Heat > Max, Exposure > 95%) *deckeln* den Konfidenz-Score auf einen Maximalwert
    (z.B. max(score, 35)) statt Punkte additiv abzuziehen. Damit kann kein GREEN-Signal eine
    Risiko-Grenz-Verletzung rechnerisch überstimmen.
    Implementierungsregel für den DCE-RiskEstimator:
    ```python
    if heat_violation:
        confidence = min(confidence_raw, 0.35)
    if exposure_violation:
        confidence = min(confidence_raw, 0.45)
    ```
    **Datenquelle:** Flex-XML via ko-journal.js (offene Positionen, Refundex-Anbindung).
    Voraussetzung: ko-journal.js v1.0.0 ✅ (07.08.2026) + OptionsDoktor-Integration (№37).
    **Trigger:** DCE-Refactoring-Sprint (~September/Oktober 2026, nach BN Phase 1).
    **Nicht bauen vor:** DCE-Refactoring-Sprint gestartet.
    Verwandt mit: ML_KONZEPT §4b (DCE Interface), №37 (OptionsDoktor), №22 (sizingMultiplier),
    Pine-Script IOS Position & Risk Engine v2.0.

42. **Extension-Penalty als Chase-Schutz** *(08.08.2026, aus Pine-Script-Review IOS Entry Score v2.0)*
    **Kernidee:** Ein Ticker der >8% über seiner EMA21 notiert ist "extended" — Einstieg zu diesem
    Zeitpunkt hat historisch schlechtes Aufwand/Ertrag-Verhältnis (überdehnte Moves kehren zur MA zurück).
    Asymmetrische Bestrafung statt linearer Abzug.
    **Berechnung:**
    `extension_pct = (close - ema21) / close * 100`
    `is_extended = extension_pct > 8.0`
    Gate-Logik (server-seitig, §2.4): wenn `is_extended=True` → Malus im Entry-Score oder
    explizite Warnung im DeepDive ("Extended +X% über EMA21 — Chase-Risiko").
    **Schwellenwert 8%:** Aus Pine-Script übernommen, *unvalidiert* — muss durch Backtest
    kalibriert werden (§2.4). Könnte für verschiedene Volatilitäts-Regime unterschiedlich sein
    (High-Beta: 12%? Low-Beta: 5%?).
    **Abgrenzung:** Kein Ersatz für VCP-Tight-Window-Logik (Preis-Struktur-Analyse) — ergänzt
    diese um eine absolute Distanz-Schranke.
    **Anwendungsbereiche:** Minervini-Score-Gate, VCP-Breakout-Score, CSP-Einstieg (Chase-Schutz
    auch bei Options-Strategien relevant wenn Strike nahe aktuellem Kurs).
    **Zunächst:** Feld `extensionPct: float` + `isExtended: bool` im Snapshot + DeepDive-Warnung.
    Score-Integration erst nach Backtest-Kalibrierung.
    **Priorität:** Mittel. **Trigger:** Nächster Aggregator-Indicators-Sprint (gemeinsam mit №39+40).
    **Nicht bauen vor:** Backtest-Validierung (№34).
    Verwandt mit: №13c (Entry-Preispunkte), №18 (VCP), №34 (Backtest),
    Pine-Script IOS Entry Score v2.0.

43. **Leadership-Faktor für MSE** *(08.08.2026, aus Pine-Script-Review IOS Market Engine v3.8)*
    **⚠️ ZURÜCKGESTELLT — post 01.10.2026**
    **Kernidee:** Anteil der Top-10-Leader (NVDA, MSFT, META, AMZN, GOOGL, AVGO, PLTR, GEV, VRT, ANET)
    die über ihrer SMA50 notieren UND den SPY in den letzten 20T outperformen.
    Würde der MSE einen neuen Signal-Input hinzufügen, der heute nicht vorhanden ist.
    **Warum zurückgestellt (§2.6 + Track-Record-Gate):**
    (1) Jeder neue MSE-Input vor Track-Record-Validierung macht den laufenden Track-Record
        schwerer interpretierbar (welche MSE-Definition galt an Tag X?).
    (2) Backtest-Validierung (№34) muss zuerst zeigen ob Leadership einen eigenständigen
        Beitrag über die bestehende MSE-Logik hinaus liefert.
    (3) Gewichte für Leadership-Integration sind per §2.4 unvalidiert — Übernahme aus
        Pine-Script verboten.
    **Trigger: erstes Track-Record-Review + Backtest-Abschluss (~01.10.2026).**
    Verwandt mit: §2.4, §2.6, §2.7 (CODING-RULES), №34 (Backtest), Pine-Script IOS Market Engine v3.8.

44. **UIQ Data Foundation — Unified Metric Container** *(08.08.2026, strategische Erkenntnis aus Morning-Briefing-Bug-Analyse)*

    **Kernidee (Axel, 08.08.2026):** Alle Metriken & Indikatoren täglich in einem
    einheitlichen, validierten Container sammeln, speichern und als Grundlage für
    KI-Analysen nutzen — nicht nur Snapshot-Werte, sondern Zeitreihen mit Verlauf.

    **Was heute fehlt:** ~35 Zeitreihen verteilt über mse_history, macro_zscores,
    vixTerm, fredMacro, iosMarket, pcr, iv_history, fearGreed, breadthOsc — alle
    mit verschiedenen Schemas, keine Vollständigkeitsprüfung, keine strukturierte
    History, kein Backtest-Interface.

    **Ziel-Architektur (Pareto-Entscheidung 08.08.2026):**

    *Schicht 1 — Daily Collection Run (GHA, ~03:37 UTC):*
    Alle 35 Metriken in 3 Klassen sammeln:
    - Klasse 1 (Markt-Regime): VIX, VIX3M, ratio_vix_vix3m, VVIX-Z, SKEW-Pct,
      PCR, MSE-Regime + Confidence, Regime-History-Flag
    - Klasse 2 (Makro-Kontext): HY-Spread, Net Liquidity, MOVE, Fear&Greed,
      IOS Market Score (9 Sub-Scores), McClellan, DIX
    - Klasse 3 (Universum-Aggregat): RS-Rank-Median, %Ticker über SMA200,
      VCP-Dichte, Composite-Score-Trend, Distribution-Days, IV-Rank-Median

    *Schicht 2 — Validator (neu):*
    Jede Metrik bekommt: `value`, `source`, `fetched_at`, `data_date`,
    `staleness_hours`, `status` (fresh/stale/missing/error), `fallback_used`.
    Ohne Validator ist kein Briefing-Wert vertrauenswürdig datierbar.

    *Schicht 3 — Container (zwei Ebenen):*
    - KV-Store: aktueller Tag (Live-Briefing, wie heute)
    - SQLite in GHA (`data/metrics.db`): vollständige Zeitreihe, täglich append.
      Pandas-Interface für Backtest. Rückfüllung: VIX/FRED historisch (frei,
      252T als Startpunkt), Rest ab 08.08.2026.

    *Schicht 4 — KI-Analyse-Input (der eigentliche Mehrwert):*
    KI bekommt nicht nur Snapshot, sondern Zeitreihen-Kontext:
    ```
    Fear & Greed: heute 70 · vor 5T 45 · vor 20T 28 → +42 Punkte (schnelle Umkehr)
    IOS Market Score: heute 83 · vor 5T 71 · vor 20T 65 → strukturelle Verbesserung
    Regime: BULL_QUIET (3T) · davor POST_PANIC_REVERSION (7T) · RECOVERING
    ```
    Erst damit kann die KI Geschwindigkeit, Divergenz und Analogien erkennen —
    nicht nur den aktuellen Wert kommentieren.

    **Verhältnis zu bestehenden Komponenten:**
    - `mse_history` → wird Teil von Klasse 1, nicht ersetzt sondern integriert
    - `iv_history/` → wird Teil von Klasse 3 (IV-Rank-Median)
    - Backlog №30 (Meta-Signal-Architektur) → Data Foundation ist die Datenbasis
    - ML_KONZEPT §3b (Staffel-Sequenz) → BN/HMM brauchen strukturierte Zeitreihen
    - Track-Record (tr:snap/tr:eval) → separates System, bleibt unberührt

    **Implementierungsreihenfolge:**
    ```
    Phase 1: Schema definieren (metric_schema.json) — 1 Session
    Phase 2: Validator-Schicht (metric_validator.py) — 1 Session
    Phase 3: SQLite-Integration in GHA (data/metrics.db, append) — 1 Session
    Phase 4: Zeitreihen-Kontext im Briefing-Prompt — 1 Session
    Phase 5: Backtest-Interface (pandas query) — 1 Session
    Phase 6: Historische Rückfüllung VIX/FRED (252T) — 1 Session
    ```

    **Nicht bauen vor:** UIQ Phase-0-Abschluss (Track Record ≥ 60T, ~01.10.2026).
    Begründung: Data Foundation ist Infrastruktur für Phase 1 (BN/HMM) —
    sie erhöht die Qualität, ist aber kein Phase-0-Blocker.

    **Warum jetzt verankern:** Der Morning-Briefing-Bug (08.08.2026) hat gezeigt
    dass wir nicht wissen ob unsere Metrik-Werte aktuell, stale oder erfunden sind.
    Das ist kein Rand-Problem — es ist der fehlende Unterbau für alles was wir in
    ML_KONZEPT §3b, Meta-Signal (№30) und DCE geplant haben.

    Verwandt mit: №30 (Meta-Signal-Architektur), №34 (Backtest 2007–2026),
    ML_KONZEPT.md §3b, CODING-RULES §2.7 (Track-Record-Integrität).

45. **Beta-Kostenkontrolle — KI-Feature-Klassifizierung (A/B) + Cache-Layer** *(08.08.2026, aus Refundex-Session Token-Kosten-Diskussion)* — Ausgangsfrage: Tokenraten/Kosten bei 10–20 Betausern, Ziel möglichst geringe Kosten in der Testphase.

    **Verifiziert (nicht angenommen) aus `axel-scanner/workers/ko-ai.js`:**
    - Modelle aktuell: `claude-sonnet-4-6` (morning, deep_dive, dark_pool, eic) und
      `claude-haiku-4-5-20251001` (makro, ki_briefing, oversold, meta_analysis) —
      beide aktuell, nicht retired (Fehlalarm aus ungenauer Notiz ausgeräumt).
    - `RATE_LIMITS.morning = 20` trägt bereits Axels eigenen Kommentar:
      *"TEMP hochgesetzt für Phase-0.5-Testphase — vor Beta-Launch auf 2-3 senken"*.

    **Kernerkenntnis:** 6 von 8 Actions (`makro`, `ki_briefing`, `morning`,
    `oversold`, `meta_analysis`, `dark_pool`) hängen ausschließlich von Marktlage/Tag
    ab, nicht von individuellem User-Input — Klasse A, backend-generierbar/teilbar.
    `deep_dive` hängt von Ticker+Tag ab (nicht von User) — deterministisch bei
    gleichem Prompt ("nur Daten aus dem Prompt, keine Erfindungen"), daher pro
    Ticker+Tag cachebar statt pro User. Einzig `eic`/`deep_dive_expert` sind
    echte Klasse B (Axels persönliches Portfolio hart im Prompt, Zeile 144ff.) —
    zu bestätigen, dass `expertMode` exklusiv an Axel gebunden ist und damit
    nicht gegen die Beta-Nutzerzahl multipliziert.

    **Umsetzung (Reihenfolge):**
    1. KV-Cache-Layer vor `callAnthropic()`: `daily:{action}:{modus}:{datum}`
       für die 6 tagesweiten Actions, `deepdive:{ticker}:{datum}:{modus}` für
       Deep Dive. Cache-Hit → kein API-Call.
    2. Nightly-GHA-Erweiterung: die 6 tagesweiten Actions einmal vorgenerieren
       (Batch API, 50% Rabatt, unkritisch für Timing), in KV ablegen.
    3. `RATE_LIMITS.morning` 20→2-3 (Axels eigene TODO-Notiz), wird durch (2)
       ohnehin größtenteils obsolet.
    4. `deep_dive`-Modell vorerst unverändert (Sonnet) — Cache deckelt das
       Volumen bereits; Umstieg auf Haiku 4.5 bleibt Option, falls die
       Cache-Hit-Rate nach Beta-Start niedriger ausfällt als angenommen.
    5. Verifizieren: `expertMode`-Gating exklusiv auf Axel beschränkt.

    **Kein Bau vor:** Punkt 5 (Verifikation), da sonst Kostenannahme auf
    ungeprüfter Basis steht. Sonst kein Blocker — unabhängig von UIQ Phase 0
    umsetzbar, da reine Kosteninfrastruktur ohne Signal-/Scoring-Änderung.

46. **VIX/VIX3M Term Structure (Contango/Backwardation)** *(09.08.2026, aus Pine-Script-Marktsichtung Options-Indikatoren)* — Prio 1, reale Index-Ticker (kein synthetischer Proxy).

    **Konzept:** Verhältnis VIX3M/VIX als struktureller Marktzustands-Indikator
    für Premium-Selling-Strategien (Wheel/CSP):
    - Ratio < 1.0 → Contango → struktureller Rückenwind für Premium-Selling
    - Ratio > 1.0 → Backwardation → Stress-Regime, Premium-Selling reduzieren
    - Ratio > 1.10 → Deep Backwardation, historisch beste Selling-Chance,
      aber erst nach Mean-Reversion-„Hook" abwarten (nicht sofort selling)

    **UIQ-Anschluss:** Passt konzeptionell zur bestehenden 4-Regime-Engine,
    insbesondere STRESS_UNSTABLE. Zwei Optionen, nicht vorentschieden:
    (a) zusätzliche Zeitreihe in Backlog №44 (Data Foundation), oder
    (b) eigenständiger DCE-Input. Datenquelle: reale VIX/VIX3M-Ticker,
    kein Pine-spezifischer Proxy nötig — direkt in Python nachbaubar.

    **Kein Bau vor:** Entscheidung (a) vs. (b), da das die Kalibrierungslogik
    (Brier Score, CODING-RULES §2.6 Regime-Singularität) unterschiedlich betrifft.

47. **Put/Call Ratio (CBOE CPC/PCC)** *(09.08.2026, aus Pine-Script-Marktsichtung Options-Indikatoren)* — Prio 1, reale CBOE-Daten (kein synthetischer Proxy).

    **Konzept:** Ergänzt den bestehenden FINRA Reg SHO DIX um eine zweite,
    unabhängige Sentiment-Dimension (Options-Markt statt Short-Interest).

    **UIQ-Anschluss:** Reale CBOE-Ticker (CPC/PCC), keine Pine-spezifische
    Beschränkung — direkt portierbar. Kandidat für Backlog №44 (Data Foundation)
    als zusätzliche Zeitreihe neben DIX, nicht als Ersatz.

    **Kein Bau vor:** Klärung, ob als eigenständige Metrik oder als
    DIX-Kombinationsindikator geführt (vermeidet Doppel-Zählung von Sentiment
    im Composite Score).

    *Verwandt mit: №44 (UIQ Data Foundation). Herkunft beider Punkte: adversarialer
    Pine-Script-Review (Bear Put Spread v1/PROv2, ChartPrime Bayesian Trend) +
    gezielte Marktsichtung TradingView-Bibliothek nach Options-Konzepten,
    09.08.2026. Details: `docs/UEBERGABE-2026-08-09-pine-review.md`. Architektur-Fund
    aus derselben Session: Pine Script hat keinen Zugriff auf Echtzeit-Optionsketten —
    GEX-/IV-Rank-Indikatoren in Pine sind entweder reine Visualisierung extern
    vorberechneter Werte oder synthetische Historik-Proxys ohne echten
    Optionspreis-Bezug, daher als Prio 2/nicht relevant eingestuft (Details im
    Übergabeprotokoll).*

48. **Konzept-Lehren aus Pine-Review — übertragbar auf UIQ-Strategielogik** *(09.08.2026, aus Bear Put Spread v1/PROv2-Review)* — Arbeitsziel bei Pine-Skripten ist Konzept-/Ideenextraktion für UIQ, nicht Pine-Code-Pflege (Axel-Klarstellung 09.08.2026). Zwei Denkfehler-Muster identifiziert, die als Prüfpunkt für jede künftige UIQ-Options-/Trading-Strategielogik gelten sollen, unabhängig von der konkreten Quelle:

    **(a) Lookback-Monotonie bei Strike-/Schwellenwert-Auswahl:** Navigator PRO v2
    verglich `sixMonthLow` mit `sixWeekLow`, ohne zu bedenken, dass ein längeres
    Lookback-Fenster das Minimum eines kürzeren Fensters nie unterschreiten kann
    (`sixMonthLow ≤ sixWeekLow` gilt strukturell immer) — die daraus abgeleitete
    Strike-Zuordnung war dadurch permanent invertiert. **Prüffrage für UIQ:**
    Bei jeder Logik, die zwei verschieden lange Lookback-Fenster vergleicht
    (Threshold-Auswahl, Strike-Selector, Breakout-Referenz etc.), explizit
    verifizieren, welche Richtung die Monotonie erzwingt, statt sie anzunehmen.

    **(b) Risk/Reward-Asymmetrie gegen die gehandelte Trendrichtung:** TP/SL war
    5%/10% gesetzt, unabhängig davon, ob das Signal mit oder gegen einen
    bestätigten Trend wettet — bei einem Short-Signal in einem bestätigten
    Aufwärtstrend ist das strukturell ungünstig. **Prüffrage für UIQ:** Bei jeder
    Options-/Directional-Strategie (insb. Premium-Selling gegen Trend) TP/SL-Ratio
    explizit gegen die MSE-Regime-Richtung prüfen, nicht als statischen
    Default übernehmen.

    **Kein Bau, reine Heuristik/Merkposten** — anzuwenden als Review-Checkpunkt bei
    künftigen UIQ-Strategiebausteinen (insb. Options-Scorer, Strike-Logik,
    Strategie-Router-Regeln). *Herkunft: `docs/UEBERGABE-2026-08-09-pine-review.md`,
    verwandt mit №46/47.*

49. **Optionsmodul — Kognitive Architektur v1.0** *(09.08.2026, Axel-Manifest + Claude-Ausarbeitung)* — Grundsatzdokument: UIQ ist kein Dashboard/Scanner/Indikator-Sammlung, sondern ein mehrstufiges Entscheidungsmodell nach diagnostischem Vorbild (Axels Praxis als Dermatologe als Strukturgeber).

    **6-Stufen-Kaskade:** Markt verstehen → Investor verstehen → Underlying
    verstehen (KI-assistiert) → Strategie auswählen (KI-assistiert) →
    Trade begleiten (KI-assistiert) → Aus Fehlern lernen (KI-assistiert).
    Verbindet UIQ (Stufen 1–4, Markt-/Underlying-Diagnose) mit Refundex
    (Stufen 5–6, Journal + OptionsDoktor, ROADMAP 2.9/2.12).

    **Inhalt:** Strategiekatalog A–E (Directional-Neutral, Directional,
    Volatility, Range-Bound, Volatility Spreads — je mit Erwartung,
    Chart-Kontext, Greeks-Optimalwerten); charttechnische Trigger
    (Support/Resistance >30 Tage, Breakout mit Volumenbestätigung,
    Earnings/News-Events); Volatilitäts-Kegel (IV-Perzentil-Logik,
    >90P verkaufen / <10P kaufen); 2-stufige Entscheidungsmatrix
    (Richtung × IV-Rang → Strategieempfehlung).

    **Entschieden (09.08.2026):**
    - Investoren-Profil: zweistufig — Onboarding-Selbsteinschätzung +
      Abgleich gegen reales Trading-Verhalten (Diskrepanz-Flag via
      OptionsDoktor-Lernmuster-Engine)
    - CapTrader/IBKR-Anbindung: beide Zwecke parallel — Live-Metriken
      (Greeks/Earnings/Optionsketten) primär für UIQ-Options-Scorer,
      Trade-Dokumentation primär für Refundex-Journal; eine Schnittstelle
      (IBKR TWS API), Flex Query bleibt separat für Steuer-Historie
    - Regime-Mapping v1 (BULL_QUIET→Covered Calls weiter OTM,
      BULL_FRAGILE→Collars/weniger Selling, POST_PANIC_REVERSION→
      aggressive Premium-Ernte, STRESS_UNSTABLE→defensiv/Long Vega bis
      Hook) — **Lehrbuch-Logik, nicht gegen Backtest validiert.**

    **Kein Bau vor:** Regime-Mapping-Validierung gegen 2007–2026-Backtest
    (Gate-A Sharpe 1,66-Infrastruktur bereits vorhanden); IBKR-TWS-API-
    Sprint-Einordnung (Ziel-Repo UIQ vs. Refundex) noch nicht final
    entschieden, nur Vorschlag (`ko-ibkr-live.js` in UIQ).

    **Ergänzt 09.08.2026:** §7 Frage 3 (Volatilitäts-Kegel-Datenquelle)
    entschieden — 2-Phasen-Ansatz: Phase 1 Realized-Vol-Proxy aus Twelve
    Data (sofort startklar, kein Zusatzbudget), Phase 2 echte ATM-IV nach
    IBKR-TWS-API-Anbindung (Scope: nur Journal/Watchlist, Kostenkontrolle
    №45), Parallelbetrieb bis eigener IV-Kegel genug Historie hat.
    Damit sind alle vier §7-Fragen entschieden.

    *Verwandt mit: №44 (Data Foundation), №46/47 (VIX/VIX3M, P/C-Ratio),
    №48 (Konzept-Lehren Pine-Review), ROADMAP 2.9/2.12 (Refundex Journal/
    OptionsDoktor). Vollständiges Dokument:
    `UIQ-Suite/docs/OPTIONSMODUL-ARCHITEKTUR.md` (v1.0, 319 Zeilen).*

50. **Konjunktur-Dimension — identifizierte Lücke in der Data Foundation** *(09.08.2026, aus Kategorienvergleich mit Eric Ludwigs "Kassandra-Indikator", `docs/WETTBEWERBSANALYSE-LUDWIG.md`)* — **kollidiert aktuell mit Feature-Freeze (Axel, 09.08.2026), daher bewusst nicht zur Umsetzung vorgesehen, nur Backlog-Vermerk.**

    **Herkunft:** Kein Reverse Engineering von Kassandra (nicht möglich/nicht
    sinnvoll — Marketing-Text nennt nur 5 Kategorienamen, keine Formel, keine
    Gewichtung, keine verifizierbaren Werte). Stattdessen eigener, offen
    begründeter Abgleich der 5 genannten Kategorien (Momentum, Marktbreite,
    Volatilität, Sentiment, Konjunktur) gegen UIQs bestehende Data Foundation:

    | Kategorie | UIQ-Entsprechung |
    |---|---|
    | Momentum | ADX, chopIndex, trendScore (TVA Sprint A, bereits implementiert) |
    | Marktbreite | McClellan Breadth Oscillator (Backlog #12, implementiert) |
    | Volatilität | VIX/VIX3M Term Structure (№46) |
    | Sentiment | Put/Call Ratio (№47), FINRA Reg SHO DIX (implementiert) |
    | Konjunktur | **keine Entsprechung — echte Lücke** |

    4 von 5 Kategorien bereits abgedeckt oder heute verankert (teils vor
    Kenntnis von Kassandra). Konjunktur/Makro (Zinsstrukturkurve,
    Arbeitsmarktdaten, Einkaufsmanagerindizes o. ä.) fehlt bislang komplett
    in der Unified Metric Foundation (№44).

    **Kein Bau — Feature-Freeze hat Vorrang.** Bei Aufhebung des Freeze:
    zunächst prüfen, welche Konjunkturdaten überhaupt regimerelevant sind
    (nicht jede Makro-Kennzahl ist für Optionsstrategie-Timing brauchbar),
    dann als Kandidat für №44 einordnen.

51. **Konsum-/Rotations-Ratios (Klasse A — täglich, marktbasiert)** *(10.08.2026, Axel-Vorschlagsliste zur Füllung der №50-Lücke)* — **Feature-Freeze gilt weiterhin: nur Backlog-Vermerk, kein Bau.**

    Kandidaten, die in den bestehenden täglichen Aggregator-Lauf passen
    (Preisdaten voraussichtlich bereits im Twelve-Data-Universum, Z-Score-Logik
    der Unified Metric Foundation №44 direkt anwendbar):

    - **XLP/XLY-Ratio (Consumer Staples vs. Discretionary):** klassischer
      Risk-off-Proxy, Ratio + Z-Score fast kostenlos berechenbar.
    - **Growth vs. Value (z. B. IWF/IWD oder VUG/VTV):** Style-Rotation,
      konzeptionell verwandt mit XLP/XLY — **vor Aufnahme Korrelationsprüfung
      gegen XLP/XLY, sonst Doppelzählung im Composite (§2.6-Geist).**
    - **XLP/XLY-Korrelation mit SPX (rollierend):** abgeleitete Metrik,
      Redundanzgefahr mit der reinen Ratio — als optionale Verfeinerung
      geparkt, erst nach Bewährung der Basis-Ratio prüfen.
    - **2Y/10Y-Inversion (FRED `T10Y2Y`, täglich):** Rezessions-Vorlaufindikator
      mit 12–18 Monaten Lead — taugt als struktureller MSE-Kontext, nicht als
      Tagessignal; die handelbare Information ist oft die *Re-Steepening* nach
      Inversion, nicht die Inversion selbst.
    - Put/Call Ratio SPX: **kein neuer Punkt — bereits №47 (Prio 1).**
      CBOE-Feed-Verfügbarkeit im Sprint zu klären.

    **Vor dem Sprint: Endpoints real testen.** FRED-Serien-IDs und
    CBOE-Feed-Lage stammen aus Claude-Trainingswissen (Stand Anfang 2026),
    nicht aus Live-Prüfung.

    *Verwandt mit: №44, №46/47, №50, №52.*

52. **Macro Context Layer (Klasse B — monatlich/wöchentlich, FRED-Pipeline)** *(10.08.2026, Axel-Vorschlagsliste)* — **Feature-Freeze gilt weiterhin: nur Backlog-Vermerk, kein Bau.**

    Makro-Indikatoren mit niedriger Frequenz passen nicht in die tägliche
    Z-Score-Logik → eigene Architektur: KV-Eintrag `macro_context_{month}`,
    wöchentlicher/monatlicher Refresh per FRED-API (kostenlos, ein API-Key),
    Einfluss aufs MSE als langsam drehender Bias-Faktor statt täglicher Z-Score.

    Kandidaten (FRED-Serien-IDs unverifiziert, s. Testpflicht in №51):
    - **Heavy Truck Sales** (`HTRUCKSSAAR`, monatlich, Publikationsverzug) —
      zyklischer Frühindikator
    - **Arbeitslosenrate** (`UNRATE`, monatlich) — Prüfoption: statt Rohrate
      die **Sahm-Rule** (3M-Durchschnitt vs. 12M-Tief) als schärferer binärer
      Rezessionstrigger
    - **UMich Consumer Sentiment** (`UMCSENT`, monatlich + Preliminary Mid-Month)
    - **Core CPI** (`CPILFESL`, monatlich)
    - **NFCI** (`NFCI`, wöchentlich) — **Aufnahme erst nach Grundsatzentscheidung
      №53**

    **Backtest-Pflicht vor Aufnahme:** №51-Punkt 2Y/10Y, Heavy Truck Sales und
    Arbeitslosenrate sind allesamt Rezessionsindikatoren — im Backtest 2007–2026
    prüfen, ob sie *inkrementellen* Wert über das bestehende MSE liefern oder
    nur dessen STRESS-Erkennung duplizieren.

    *Verwandt mit: №44, №50, №51, №53.*

53. **Grundsatzentscheidung NFCI vs. Regime-Singularität (§2.6)** *(10.08.2026)* — **Axel-Entscheidung erforderlich, kein Bau vorher.**

    NFCI (Chicago Fed National Financial Conditions Index) ist selbst ein
    Composite aus ~105 Indikatoren. Abgrenzung zum ausgeschlossenen ChartPrime
    Bayesian Trend: dieser war ein *Regime-Klassifikator* (direkte
    §2.6-Verletzung), NFCI ist "nur" ein Zustandsindex ohne eigene
    Regime-Zuordnung. Claude-Einschätzung: zulässig — aber die Grenzziehung
    (dürfen externe Composites als MSE-Input dienen, solange sie nicht selbst
    Regime klassifizieren?) ist eine Grundsatzentscheidung mit
    Präzedenzwirkung für künftige Datenquellen und liegt bei Axel.

    *Verwandt mit: №50, №52, CODING-RULES §2.6/§2.4.*

54. **Markt-Indikatoren-Wunschliste — kritisch gefiltert** *(10.08.2026, Axel-Vorlage `docs/Markt-Indikatoren (UIQ) - Wunschliste.md`, 37 Positionen in 5 Kategorien)* — **Feature-Freeze gilt weiterhin: nur Backlog-Vermerk, kein Bau. Vor jeder Aufnahme: Redundanz-Prüfung gegen bestehende Indikatoren-Registry (`ko-indicators.json`) UND Backtest-Pflicht wie bei №52 — Pareto-Prinzip, kein Over-Engineering.**

    **Methodik:** Jeder der 37 Punkte gegen die live implementierte Registry
    (`ko-modules/ko-indicators.json`, 32 Einträge) UND gegen die №50-
    Kategorien-Tabelle geprüft — nicht pauschal übernommen.

    **Bereits abgedeckt, keine Dopplung (23 von 37 Punkten):**
    - Sentiment (PCR) → `pcr` bereits implementiert.
    - VIX Backwardation, VIX/VIX-Ratio → beide in `vix_term`
      (Terminstruktur) enthalten — genau das, was `STRESS_UNSTABLE` im
      MSE-Regime triggert (s. `docs/REGIME-BACKTEST-VALIDIERUNG.md`).
    - Komplette Konjunktur-Kategorie (2Y/10Y, Consumer Staples/Discretionary
      inkl. SPX-Korrelation, Growth/Value, Heavy Trucks, Arbeitslosenrate,
      UMich Sentiment, Core CPI, NFCI) → deckt sich fast 1:1 mit №51-53,
      keine neuen Punkte.
    - 10 charttechnische SPX-Indikatoren (SMA 20/50/200, Aroon, Trend-EMA,
      SuperTrend, Half Trend, Wave Trend, MACD, RSI, Momentum, Elder
      Impulse) → laut №50-Tabelle deckt "Momentum" bereits ADX/chopIndex/
      trendScore (TVA Sprint A, implementiert) ab. Diese 10 sind
      größtenteils untereinander redundant (mehrere Trendfolge- und
      Momentum-Varianten desselben Prinzips) — **keine Aufnahme
      empfohlen**, echte Over-Engineering-Gefahr.

    **Genuin neu, aber nur mit Backtest-Vorprüfung aufnehmenswert (3
    Kandidaten):**
    - **S&P500 ATR** — einzige echte Lücke bei Volatilität: misst
      realisierte Kursspanne, nicht implizite Vola wie VIX-Familie.
      Nicht redundant zu `vix_term`/`vvix`.
    - **NYSE Advance/Decline-Line** (kumulierte Rohreihe, nicht Oszillator)
      — `breadth_osc` (McClellan) ist bereits ein A/D-Oszillator, misst
      aber kurzfristige Beschleunigung. Die rohe A/D-Line misst
      längerfristigen Trend — unterschiedliche Zeitebene, potenziell
      komplementär statt redundant.
    - **Hindenburg Omen** (nicht zusätzlich Titanic Syndrome — beide sind
      sich strukturell zu ähnlich, nur eines aufnehmen bei Bedarf).

    **Verworfen als redundant oder zu geringer Grenznutzen:** Titanic
    Syndrome (Dopplung zu Hindenburg Omen), %Stocks>SMA(20/50/100/200 +
    Composite) (5 Varianten desselben Prinzips, `ndx_breadth` deckt
    verwandtes Konzept teilweise ab), NYSE New-High/Low, NYSE Up/Down-
    Volume, VIX MACD (Zusatz-Overlay auf bereits granular erfasste
    VIX-Dynamik), VIX Composite (Namens-Überschneidung mit `vix`, Mehrwert
    unklar).

    **Kein Bau jetzt** — Feature-Freeze hat Vorrang, wie bei №50-53. Bei
    Aufhebung des Freeze: die 3 Kandidaten zuerst gegen den 2011-2025-
    Datensatz aus `docs/REGIME-BACKTEST-VALIDIERUNG.md` prüfen (inkrementeller
    Wert über bestehende MSE-Inputs, exakt wie bei №52 gefordert), bevor
    irgendetwas gebaut wird.

    *Verwandt mit: №44, №46/47, №50-53, `docs/REGIME-BACKTEST-VALIDIERUNG.md`.*

55. **UIQ-Erscheinungsbild — Anzeigemodus-Konzept für V2** *(10.08.2026, Auslöser: UX-Feedback von Axels Tochter — "Wolf im Grizzlypelz statt Wolf im Schafspelz")* — **Kein Bau jetzt, Teil der V2-Modularisierung (verwandt mit Refundex ROADMAP.md 2.18, dieselbe Session).**

    **Befund (Live-Walkthrough der Produktions-App durch Claude, nicht nur
    behauptet):** Übersicht, Makro, Alpha Desk und Scanner wurden mit echten
    Klicks durchlaufen. Bestätigte Kritikpunkte: unerklärter Fachjargon
    (Markov 2.0, TVA, Chop, σ:roh/σ:σ, SEPA/IBP/Sticky/OBV/MTF/PDH-PDL),
    13 gleich gewichtete Strategie-Buttons ohne Rangfolge, die zentrale
    "KI-Strategieempfehlung" optisch nicht von Nebenfunktionen
    unterscheidbar, viele Leerzustände direkt nach Login ("Lädt...", "—"),
    sichtbare Versionsnummer im Header, "Hilfe"-Button ohne erkennbare
    Wirkung, manuelle Fachdaten-Eingabefelder (Anleihe-Auktionsdaten) auf
    der Makro-Seite. **Widerspricht dem eigenen Leitprinzip in Abschnitt 0
    ("muss für jeden Nutzer funktionieren") — kein Nebenwiderspruch,
    sondern eine echte Lücke zwischen Anspruch und Live-Zustand.**

    **Mockups gebaut und von Axel bestätigt ("wirklich ansprechend"):** drei
    HTML-Prototypen (Übersicht, Alpha Desk, Scanner) nach denselben
    Prinzipien — Klartext-Satz statt Kennzahlwand als Erstkontakt, ein
    einziger farblich hervorgehobener Button pro Seite (die KI-Empfehlung),
    Fachbegriffe hinter explizitem "Technische Details"-Toggle statt
    dauerhaft sichtbar, keine Leerzustände ohne echten Inhalt, keine
    Entwickler-Artefakte. Extern zur Prüfung weitergegeben.

    **Technische Prüfung — bestehender EIC/Expert-Umschalter im
    Produktivcode (`axel-scanner/index.html`, `toggleExpertMode()`)
    untersucht, bevor irgendetwas zugesagt wurde:** Der Umschalter existiert
    bereits (PIN-gated, `localStorage`-persistent), steuert aktuell aber nur
    eine schmale regulatorische Dimension (Public/BaFin-konform vs.
    explizite KI-Empfehlungen + Track-Record-Tab) — NICHT die generelle
    visuelle Dichte. Historisch fragil: 5 dokumentierte Bugfix-Runden
    (v255-v260, Onchange-Loops/Event-Races) für genau diesen schmalen
    Umfang. Datei selbst: 1,48 MB, 25.756 Zeilen, ein einziger Monolith
    (bekannte Altlast, s. `ko-aggregator/docs/STRATEGIE.md`: "1266
    hardcodierte font-size-Angaben").

    **Axel-Entscheidung (10.08.2026):** Nicht in den fragilen Monolithen
    nachrüsten. Stattdessen: **"Anzeigemodus" (Einfach/Standard vs.
    Experte) wird von Anfang an als Kernkonzept in die V2-`reporting/
    ko-screen-renderer.js`-Schicht eingebaut** (s. §9 des UIQ-V2-
    Architektur-Entwurfs in `docs/OPTIONSMODUL-ARCHITEKTUR.md` bzw. das
    ES6-Modul-Konzept in Refundex ROADMAP.md 2.18) — nicht als nachträglich
    aufgesetzter Umschalter wie der bestehende EIC-Mechanismus, sondern als
    strukturelle Eigenschaft jeder Komponente von Beginn an.

    **Kein Zeitpunkt festgelegt** — reine Konzept-/Architektur-Notiz für
    den V2-Kickoff, analog zu №54 und der IBKR-Live-API-Recherche.

    **Korrektur (27.08.2026, aus Legal-Briefing-Audit №60–62):** Die
    10.08.-Abwägung war rein aufwandsgetrieben und hat die
    Vertraulichkeitsdimension nicht berücksichtigt — dass der bestehende
    EIC-Umschalter rein clientseitig ist (selbstgesetzter PIN,
    `expert_mode` als ungeprüftes Client-Flag) und damit jeder aktuelle
    Beta-Tester sich selbst freischalten und Axels reale Portfoliodaten
    (NAV, Positionen) aus den Expert-Prompts einsehen könnte. Diese
    Dimension bleibt hier auf V2 verschoben nur für die UX-/Anzeigemodus-
    Frage gültig — die Vertraulichkeitsabsicherung selbst wird als
    eigener, vorgezogener Punkt behandelt (s. №60), da sie **nicht** am
    fragilen Monolithen ansetzt, sondern am separaten `ko-ai.js`-Worker.
    Axel-Bestätigung: Entscheidung vom 10.08. war in dieser Hinsicht
    fehlerhaft.

    *Verwandt mit: Abschnitt 0 (Leitprinzip), §9 UIQ-V2-Architektur-Vision
    in `OPTIONSMODUL-ARCHITEKTUR.md`, Refundex ROADMAP.md 2.18, №60.*

56. **Sektor-Holdings-Update-Erinnerung + Quellenreferenz** *(24.08.2026, aus
    Backlog-№13e-Verifikation)* — Alle 10 `data/holdings_{ETF}.xlsx`-Dateien
    (XLK/XLY/XLF/XLE/XLV/XLI/XLU/XLP/XLC/XLB) stammen vom 19.07.2026 — 36 Tage
    alt zum Zeitpunkt dieses Eintrags, trotz dokumentierter monatlicher
    Update-Pflicht (analog `iwv_holdings.csv`, zuletzt 20.08.2026
    aktualisiert). Bislang kein Erinnerungsmechanismus — die Staleness fällt
    nur auf, wenn jemand gezielt nachschaut (wie hier).

    **Quellen (verifiziert 24.08.2026, per Websuche, nicht aus dem Code
    geraten):** Die Holdings-Dateien sind EMEA-UCITS-Proxys der State-Street-
    SPDR-"S&P U.S. [Sektor] Select Sector UCITS ETF"-Fondsfamilie
    (`ssga.com`, UK/EMEA-Institutional-Seite). Bestätigte Ticker-Zuordnung:

    | US-ETF | UCITS-Proxy-Ticker | Fondsname |
    |---|---|---|
    | XLK | ZPDT | SPDR S&P U.S. Technology Select Sector UCITS ETF |
    | XLF | ZPDF | SPDR S&P U.S. Financials Select Sector UCITS ETF |
    | XLE | ZPDE | SPDR S&P U.S. Energy Select Sector UCITS ETF |
    | XLY, XLV, XLI, XLU, XLP, XLC, XLB | *(noch nicht einzeln verifiziert)* | vermutlich dieselbe Fondsfamilie, gleiches ZPD*-Namensschema |

    **Bewusst nicht geraten:** die restlichen 7 Ticker/Fondsnamen, um keine
    falschen ISINs/Ticker in ein Referenzdokument zu schreiben, das später
    für automatisierte Downloads genutzt werden könnte. Axel kennt den
    tatsächlichen Bezugsweg (er beschafft die Dateien manuell) — Ergänzung
    der Tabelle bei Gelegenheit sinnvoll, kein Blocker.

    **Erinnerungsfunktion — noch nicht gebaut, zwei Optionen zur Wahl:**
    (a) einfache Alters-Prüfung im Aggregator-Lauf selbst: Dateidatum von
    `data/holdings_{ETF}.xlsx` gegen 30 Tage prüfen, bei Überschreitung
    Log-Warnung + optional Eintrag im ohnehin neuen `degraded_status`-KV-Key
    (Backlog №35) als separates Feld `sectorHoldingsStaleAgeDays`, sodass es
    im selben Frontend-Banner-Mechanismus mit auftauchen könnte; (b) rein
    prozessual — Eintrag in `docs/RUNBOOK.md` Steuerjahr-Update-Checkliste
    (analog Refundex-Vorbild) als monatlicher Erinnerungspunkt, ohne Code.
    **Nicht entschieden, welche Variante — nächste Session.**

57. **Aufräumen: veraltete DOM-Lese-Logik in `renderHomeLanding()`** *(26.08.2026,
    aus Backlog-Punkt-19-Analyse-Skript, erste Anwendung)* — Niedrige Priorität,
    nicht blockiert. `renderHomeLanding()` liest Regime/VIX/F&G/PCR-GEX zu Beginn
    noch direkt aus DOM-Kopien anderer Tabs (Alt-Logik vor v334, 15.07.2026) und
    überschreibt sie danach im selben Funktionsdurchlauf mit
    `_refreshHomeStatusTiles()` aus dem MCM-Cache — der eigentlich vorgesehenen
    Ablösung. Alte Logik ist seit v334 tote Vorarbeit, mit einer bekannten
    Ausnahme: Für das GEX-Feld überschreibt `_refreshHomeStatusTiles()` nicht,
    wenn kein MCM-Faktor vorhanden ist (`"—"`-Fall) — dort könnte theoretisch ein
    veralteter DOM-Kopie-Wert stehen bleiben. **Empfehlung:** alte Lese-Logik
    (`axel-scanner/index.html`, ca. Zeilen 2120–2138) entfernen, sobald ohnehin
    an dieser Funktion gearbeitet wird. Kein akuter Patch.

58. **Beobachten: `kvToScannerState`/`loadScannerFromKV`-Fallback-Kopien
    synchron halten** *(26.08.2026, aus Backlog-Punkt-19-Analyse-Skript)* — Kein
    Handlungsbedarf, nur Merkposten. Beide Funktionen existieren als bewusst
    duplizierte Fallback-Kopien (Kommentar im Code: "hier kopiert für
    Scope-Isolation") in zwei verschiedenen `<script>`-Blöcken von
    `axel-scanner/index.html`, mit `window._kvToScannerStateFn` aus
    `ko-kv-state.js` als eigentlicher Primärquelle. Am 26.08.2026 noch
    byte-identisch. Risiko: falls künftig nur eine der beiden Fallback-Kopien
    angepasst wird, driften sie auseinander (analog zum historischen
    Ampel-Renderer-Muster vom 14.07.2026). Bei künftigen Änderungen an einer der
    beiden Stellen: immer beide synchron halten.

59. **"Was wäre wenn"-Analyse** *(07.08.2026, aus Analyse Flex-XML-Datenbasis —
    Hinweis: Titel-Anfang dieses Punkts fehlte bereits vor dieser Bearbeitung
    im Dokument, evtl. bei einer früheren Session verlorengegangen; hier nur
    Markdown-Syntax repariert, kein Inhalt ergänzt)*

   Performance-Analyse auf drei Ebenen:

   *Ebene 1 — Echte Performance:* P&L je Position (EUR, steuerkorrekt), ROC annualisiert,
   Win-Rate je Strategie × Regime, DTE-Klassen-Analyse.

   *Ebene 2 — Counterfactual Szenarien je Position:*
   (A) Kein Rolling → assigned + gehalten: besser/schlechter?
   (B) Anderer Strike (Delta 0.20 vs. 0.30): Prämie vs. Stress-Differenz
   (C) Früher geschlossen (50% Profit-Take): ROC-Vergleich annualisiert
   (D) Alternative Strategie (CSP vs. Spread): gleiches Kapital, anderes Risikoprofil

   *Ebene 3 — Systemische Muster (das wirkliche Gold):*
   "Deine 23 CSPs in BULL_QUIET: Win-Rate 87%, ROC 2.8%/Monat.
   Deine 8 CSPs in POST_PANIC: Win-Rate 37%, ROC -1.2%/Monat."
   "14 Rolls insgesamt — 9 davon (64%) haben das Ergebnis verschlechtert."

   **Datenbasis:** Flex-XML 2023–2026 ✅ · iv_history (ab 12.08.) ✅ · mse_history ✅
   **Lücke:** IV-Rank zum Entry-Zeitpunkt historisch (yfinance Options-History, aufwändig)
   **Trigger:** nach OptionsDoktor (2.12), also frühestens Q1 2027.
   Verwandt mit: №37 (OptionsDoktor), UIQ Track Record, Backtest 2007–2026.



   **Datenfluss:**
   ```
   Flex-XML (alle Trades 2023–2026)
     → parseActivityXML() + Position-Aggregation (Rolls erkannt)
     → OptionsDoktor-Kontext: {position, eröffnung, rolls, aktuell, steuer}
     → Claude Analyse (Strict Extraction Mode, nur Fakten)
     → Diagnose + Handlungsoptionen + Lernpunkt
   ```

   **Alleinstellungsmerkmal:** Kein anderes Tool kombiniert:
   echte Trade-Daten + Marktbedingungen zum Entry + steuerliche Einordnung + KI-Coaching.
   TastyTrade kennt Trades, nicht das Regime. UIQ kennt das Regime, nicht die Trades.
   Refundex kennt beides, macht kein Coaching. OptionsDoktor verbindet alle drei.

   **Architektur:**
   - `ko-journal.js` (ROADMAP 2.9, heute implementiert) = Datenbasis
   - Position-Aggregation: Fills → logische Positionen (Roll = ein Ereignis, nicht 2 Trades)
   - Roll-Erkennung: gleicher Underlying + neuer Strike/Expiry direkt danach
   - UIQ-Integration: Regime + IV-Rank + RSI zum Entry-Zeitpunkt aus mse_history/iv_history
   - Claude-Schicht: Strict Extraction Mode, keine Empfehlungen ohne Datenbasis
   - Lernmuster-Engine: Aggregation über alle abgeschlossenen Positionen

   **Zuordnung:** Refundex (post-trade) oder eigenständiges Modul.
   Entscheidung offen bis UIQ Phase 1 (Track Record) ausgewertet.
   **Trigger:** nach 01.10.2026 (Track Record + IV-Rank reif, Datenbasis vollständig).
   Verwandt mit: Refundex ROADMAP 2.9 (ko-journal.js), UIQ Track Record, ML_KONZEPT DCE.



   *Universum-Ebene:*
   - **Dynamischer Scanner**: IBKR-eigener Scanner (Volumen-Ausreißer, Gap-Up, etc.)
     → Ticker-Universum nicht mehr auf ~700 fixiert
     → Tägliche Ergänzung von Momentum-Kandidaten die noch nicht im Universum sind
   - **Corporate Actions**: Splits, Mergers, Spin-Offs direkt (heute: CorporateActions aus Flex-XML, nur eigene Positionen)

   **Technische Voraussetzungen:**
   ```
   Option A — CP Gateway (lokal, empfohlen für Privatanleger):
     1. Client Portal Gateway herunterladen (IBKR)
     2. Lokal starten: java -jar root/bin/run.sh root/conf.yaml
     3. OAuth2-Login einmalig im Browser
     4. API auf localhost:5000 verfügbar (Session ~24h)
     Nachteil: läuft nur wenn Mac läuft — nicht für GHA-Nachtlauf

   Option B — Cloud-API (beta, kein lokales Gateway):
     Noch eingeschränkt, nicht alle Endpoints verfügbar
     Besser für automatisierte Nachtläufe (GHA)

   Option C — Hybrid:
     CP Gateway für Fundamentals/Earnings (wöchentlich, manuell angestoßen)
     yfinance bleibt für Daily-OHLCV (GHA-Nachtlauf)
     FRED bleibt für Makro
   ```

   **Empfehlung: Option C (Hybrid), stufenweise:**
   ```
   Stufe 1 (~Q4 2026): Earnings-Kalender via CP API
     → höchster sofortiger Nutzen, einfachste Integration
     → wöchentlicher Pull, in KV gespeichert, Gate-Logik nutzt es

   Stufe 2 (~Q1 2027): IV-Rank aus echten Options-Chains
     → ersetzt HV-Percentile-Approximation
     → Voraussetzung: CP Gateway stabil im Betrieb

   Stufe 3 (~Q2 2027): Fundamentaldaten + Short Interest
     → Value-Leaderboard auf echten Daten
     → Composite Score erweitern

   Stufe 3a (Fundamentaldaten, roic.ai) vorziehbar auf ~Q4 2026
   Stufe 3b (Short Interest) bleibt CP-API-gebunden, ~Q2 2027

   Stufe 4 (offen): Globale Indizes für Macro-Regime
     → Macro-Regime nicht mehr US-zentrisch
   ```

   **Update 08.08.2026 (aus roic.ai-Recherche, Refundex-Session):** Stufe 3 lässt
   sich vorziehen und von der CP-API-Abhängigkeit entkoppeln — roic.ai liefert
   Income Statement/Balance Sheet/Cash Flow/Financial Ratios/Valuation Multiples
   direkt per REST, ohne OAuth2/lokales Gateway. Kein Ersatz für CP API insgesamt:
   roic.ai hat keine Options-Chains, keinen Echtzeit-Earnings-Kalender, keinen
   Depotbezug — Stufe 1, Stufe 2 und der Short-Interest-Teil von Stufe 3 bleiben
   CP-API-Aufgabe. Vor Bau zu klären: roic.ai-Rate-Limits (Free 5 req/min/2 Jahre;
   Individual $29/Monat, 300 req/min/5 Jahre) gegen 711-Ticker-Nightly-Run rechnen
   — Free reicht vermutlich nicht für einen vollständigen Lauf. Daher Stufe 3
   aufgeteilt in 3a (Fundamentaldaten via roic.ai) und 3b (Short Interest, CP-API).

   **Abgrenzung zu Flex Web Service (wichtig):**
   Flex Web Service → Refundex (was war: abgeschlossene Trades, Steuer)
   CP API          → UIQ (was ist + was kommt: Live-Daten, Entscheidung)
   Beide nutzen IBKR-Credentials, sind aber völlig verschiedene Systeme.

   **Nächster Schritt:** CP Gateway lokal installieren + Earnings-Endpoint testen.
   Kein Bau vor Abschluss der Meta-Signal-Validierung Ebene 1 (~01.10.2026) —
   Prioritätsspine: UIQ Phase 0 zuerst, CP API ist Erweiterung nicht Fundament.
   Verwandt mit: №29+30 (Meta-Signal), ML_KONZEPT.md §3b, Refundex 2.10 (Flex Web Service)



   *Klasse B — Momentaufnahmen ohne History-Tracking (nachrüstbar):*
   PCR (täglich, KV-Speicherung nötig), Fear&Greed (täglich), MOVE Index (täglich), McClellan Breadth Oscillator (täglich), IOS Market Score (täglich), Distribution Days (täglich)

   *Klasse C — Ticker-Ebene (Markt-Aggregat extrahierbar):*
   RS-Rank-Verteilung (Median/Top-Quartil über alle Ticker), Composite-Score-Trend (Durchschnitt über Universum), VCP-Dichte (Anzahl aktiver VCP-Muster)

   **Schritt 1 — Signal-Trend-Funktion (universell, analog History-Flag):**
   ```python
   def calc_signal_trend(series, window=10, threshold=0.5):
       """Steigungsvektor für beliebige Zeitreihe."""
       # delta über window → RISING | FALLING | STABLE | UNKNOWN
       # Normalisierung: absolut oder Z-Score-Delta je nach Skala
   ```

   **Schritt 2 — Makro-Regime-Kontext (`calc_macro_regime_context`):**
   6 Makro-Regime regelbasiert aus Klasse-A-Vektoren:
   ```
   EXPANSION:      HY stabil/fallend, Net-Liq expandiert, Kurve steilt, VIX niedrig
   LATE_CYCLE:     HY steigt leicht, Net-Liq stabil, Breadth schwächelt
   STRESS_BUILDING: HY steigt schnell, Net-Liq schrumpft, VIX steigt, Ratio fällt
   ACUTE_STRESS:   HY > 5%, VIX > 30, Ratio < 0.98, Net-Liq stark negativ
   RECOVERY:       HY fällt, Net-Liq erholt, VIX fällt, Ratio steigt
   NEUTRAL_MACRO:  Alle Signale nahe 0, keine klare Richtung
   ```
   Output: `master.market.macroRegime` im KV-Store

   **Schritt 3 — Breadth-Trend-Kontext (`calc_breadth_context`):**
   Klasse-B-Signale als Verlauf (KV-History nötig, 30T rolling):
   McClellan-Trend (EXPANDING/CONTRACTING), Distribution-Days-Dichte, IOS-Score-Trend
   Output: `master.market.breadthContext`

   **Schritt 4 — Markt-Breite-Aggregat aus Ticker-Ebene (`calc_universe_context`):**
   Klasse-C: RS-Rank-Median aller Ticker, Anteil VCP-aktiver Ticker, Composite-Score-Trend
   Output: `master.market.universeContext`

   **Schritt 5 — Meta-Signal-Architektur (`calc_meta_signal`):**
   Die eigentliche Kernidee: alle Vektoren in eine Meta-Beziehung setzen.
   ```
   Dimension 1 (Makro-Fundament):  macroRegime      — Wochen/Monate
   Dimension 2 (Mikro-Struktur):   mseRegime        — Tage
   Dimension 3 (Übergangsvektor):  regimeContext    — Richtung des MSE
   Dimension 4 (Markt-Breite):     breadthContext   — Partizipation
   Dimension 5 (Universum):        universeContext  — Ticker-Qualität
   ```

   Meta-Signal-Logik (regelbasiert → später HMM-Input):
   ```
   macroRegime=STRESS_BUILDING + mseRegime=BULL_QUIET + vector=STABLE
     → "Oberfläche trügt" — Gate-Reduktion auch bei ruhigem MSE

   macroRegime=EXPANSION + mseRegime=BULL_FRAGILE + vector=RECOVERING
     → "Kurze Volatilitätsspitze im strukturellen Bull" — weniger defensiv

   macroRegime=RECOVERY + breadth=EXPANDING + universe=RS_IMPROVING
     → "Breite Erholung" — Momentum-Gates grün

   macroRegime=LATE_CYCLE + breadth=CONTRACTING + universe=RS_DETERIORATING
     → "Breite bröckelt" — Positionsgröße reduzieren trotz positiver Oberfläche
   ```
   Output: `master.market.metaSignal` — Konfidenz + narrative Erklärung für Morning Briefing

   **Beziehung zu ML-Architektur (ML_KONZEPT.md §3b):**
   Das Meta-Signal ist der natürliche Input-Vektor für das MCM-HMM (Phase 2, Okt. 2026):
   statt einzelner Indikatoren bekommt das HMM den 5-dimensionalen Meta-Signal-Vektor.
   Das verbessert HMM-Qualität erheblich gegenüber Einzelsignalen.

   **Implementierungsreihenfolge:**
   1. `calc_signal_trend()` universal (20 Zeilen) — sofort möglich
   2. `mse_history` um FRED-Zeitreihen erweitern (HY-Spread + Net-Liq als Arrays)
   3. `calc_macro_regime_context()` (Klasse A, ~80 Zeilen)
   4. KV-History für Klasse-B-Signale (30T rolling, separater KV-Key)
   5. `calc_breadth_context()` + `calc_universe_context()`
   6. `calc_meta_signal()` — Komposition aller Dimensionen
   **Trigger: nach Backlog №29 im Betrieb (~01.09.2026), parallel zu BN-Analyse**

   Verwandt mit: №29 (Regime-History-Flag), ML_KONZEPT.md §3b (Staffel-Sequenz), DCE (nutzt meta_signal als Input)



   **Lösungsansatz 1 — Regime-History-Flag (bevorzugt):** Statt eines neuen statischen Labels wird der Übergangsvektor als Kontext-Objekt mitgeführt:
   ```python
   regime_context = {
       "current":       "POST_PANIC_REVERSION",
       "previous":      ["STRESS_UNSTABLE", "STRESS_UNSTABLE", "BULL_FRAGILE"],
       "vector":        "RECOVERING",   # RECOVERING | DETERIORATING | STABLE
       "stress_days_ago": 2,            # Tage seit letztem STRESS_UNSTABLE
       "consecutive":   3,              # Tage im aktuellen Regime
   }
   ```
   `vector` wird aus `mse_history` (bereits im KV-Store, 30 Tage) abgeleitet — die Datenbasis ist **schon vorhanden**, es fehlt nur die Auswertungslogik. Konsequenz für Strategie-Gates: `POST_PANIC + RECOVERING` → Mean-Reversion-Gates grün, CSP rot (Vola noch hoch); `POST_PANIC + DETERIORATING` → defensiv, CSP amber; `POST_PANIC + STABLE + consecutive≥5` → funktionales NEUTRAL, Theta-Strategien bevorzugt.

   **Lösungsansatz 2 — `NEUTRAL` als 5. Regime:** Eigenständiges Label für stabile Seitwärtsphasen ohne vorherigen Stress-Schock (Ratio ≥ 1.02, VIX 15–22, letzten N Tage kein STRESS_UNSTABLE). Konzeptionell sauberer als History-Flag, aber erfordert ein weiteres Label das den Track-Record-Aufbau verlangsamt (n≥20 pro Regime dauert länger).

   **Bewertung:** Lösungsansatz 1 (History-Flag) ist vorzuziehen — kein neues Label nötig, mehr Information pro Label, Datenbasis bereits vorhanden. Mit dem Flag wird NEUTRAL überflüssig: `POST_PANIC + vector=STABLE + consecutive≥5` ist das funktionale Äquivalent. `NEUTRAL` als separates Label nur wenn der Track Record zeigt, dass die Gate-Unterschiede zwischen den vector-Varianten nicht ausreichen.

   **Validierung:** Siehe `docs/VALIDIERUNG_META_SIGNAL.md` Ebene 1 — Vector-Return-Unterschied (Welch-t-Test, p<0.10, Mindest-n=20 je Kategorie, ~01.10.2026).

   **Sofort:** regimeContext in tr:snap speichern (v5.30.0) — damit Forward-Return je vector-Kategorie messbar wird.

   **Voraussetzung für Implementierung:** Track-Record-Daten aus ≥90 Tagen Betrieb (ab ~01.10.2026) — erst dann ist empirisch prüfbar ob `POST_PANIC(RECOVERING)` vs. `POST_PANIC(DETERIORATING)` tatsächlich unterschiedliche Hit-Rates erzeugen. Kein Bau vor diesem Zeitpunkt — jede Grenzlinie vorher wäre geraten. **Trigger: erstes vollständiges Track-Record-Review mit h30-Daten (~01.10.2026).** Verwandt mit №16 (Calendar-Buffer), №21 (regimeConfidence), №22 (sizingMultiplier) — alle Track-Record-getriggert.


27. **Mindest-Volumen-Filter AVWAP + OB-Detector** *(02.08.2026)* — Illiquide Titel (z.B. AIVAF: ADX 45.6 aber ER 0%) erzeugen unplausible TVA-Regime-Signale. Fix: `compute_anchored_vwap()` und `compute_orderblocks()` nur für Ticker mit `avgVol20 >= 100_000` (Tages-Durchschnittsvolumen). Analoge Logik zu `_is_etf_or_crypto`. **Priorität: Niedrig** — bei nächster passender Session implementieren.

26. ✅ ERLEDIGT (03.08.2026, Aggregator v5.25.0) **TVA MathLibrary — Score-Refactoring Sprint A** *(02.08.2026, aus Pine-Script-Analyse)* — Referenzdokument in `docs/TVA_MATHLIB_ANALYSE.md` (vollständige Python-Port-Snippets). Vier hochrelevante Funktionen portierbar ohne neue Datenquellen:
   - `f_stdTrendScore`: Trend Score −100..+100 aus EMA+RSI+ADX — neues Feld `trendScore` in `process_ticker()`; kompakter und einheitlicher als aktueller Composite Score
   - `f_marketRegime`: 8 Regime + 3-Bar-Hold-Filter — Ergänzung zu Markov, reduziert Regime-Flipping-Rauschen
   - `f_chopIndex`: Chop Index 0–100 aus ADX+DI+ER+BB — neuer MCM-Faktor, ersetzt implizite HVP/bbPos-Kombination
   - `f_sellProbability`: Sigmoid für `score_short_breakdown()` — analog dem bereits in v5.23.0 aktiven Minervini-Sigmoid
   **Offene Lücken für vollständige f_buyProbability:** ADX-Wert fehlt noch in `process_ticker()`; `distToAvwapPct` (seit v5.22.0 live!) als Support-Distanz-Faktor in Minervini eintragen. **Kein Bau vor Backlog-Priorisierungs-Session** — reine Verankerung damit der Sprint nicht in Vergessenheit gerät. Quelle: TVA MathLibrary (Pine Script v6 Library), analysiert 02.08.2026.

60. **✅ ERLEDIGT (27.08.2026): Server-seitige Prüfung des `expert_mode`-Flags
    im `ko-ai.js`-Worker** *(aus Legal-Briefing-Audit)*

    **Befund:** `expert_mode` wurde vom Client als reines Boolean gesendet
    und im Worker ungeprüft zur Prompt-Auswahl verwendet
    (`selectSystemPrompt(action, expert_mode)`, bereits im Code selbst als
    bekannte Phase-1-Grenze dokumentiert: "harte Trennung erst mit
    Phase-2-JWT"). Der EIC-PIN-Gate davor ist rein clientseitig
    (`localStorage`, selbstgesetzt) — keine echte Identitäts-/
    Qualifikationsprüfung. Die Expert-Prompts (`eic`, `ki_briefing_expert`,
    `deep_dive_expert`, `morning_expert`) enthalten Axels reale
    Portfoliodaten im Klartext (NAV ~€212K, aktive Positionen: DDOG, AMSC,
    IREN, PBR, CLSK, NVO, MMM, HOOD, ENVX u.a.).

    **Warum zeitnah statt V2:** Laut `ko-aggregator/docs/STRATEGIE.md`
    sind bereits mehrere echte Beta-Tester parallel aktiv ("5+
    Beta-Tester" im Kontext der KI-Kontingent-Skalierung dokumentiert).
    Das war kein regulatorisches Vor-Launch-Thema, sondern ein aktuelles
    Vertraulichkeitsrisiko in der laufenden Beta.

    **Abgrenzung zu №55:** Die 10.08.-Entscheidung (kein Nachrüsten im
    Monolithen) bleibt für die UX-/Anzeigemodus-Frage gültig. Dieser Punkt
    setzte bewusst **nicht** am fragilen `axel-scanner/index.html`-Toggle
    an, sondern ausschließlich am separaten, sauber versionierten
    `ko-aggregator/workers/ko-ai.js`.

    **Umsetzung (`ko-ai.js` v1.11, Commit `63aa38c`):**
    `expert_mode` wird jetzt hart auf `expertModeRequested && isOwner`
    geprüft — `OWNER_TOKEN` ist das einzig verfügbare Merkmal, das Axel
    persönlich von den STATIC_TOKEN-Beta-Testern unterscheidet (Token-Hash-
    Allowlist wurde verworfen: STATIC_TOKEN ist für alle Nutzer identisch,
    liefert also keinen Einzelnutzer-Hash). Zusatzfund beim Umsetzen: die
    `eic`-Action hatte gar keinen Public/Expert-Split im Code und war
    unabhängig vom Flag über die API erreichbar — jetzt ebenfalls hart auf
    `isOwner` gesperrt (403 für Nicht-Owner). Abgelehnte Expert-Anfragen
    werden als `<action>_EXPERT_DENIED` geloggt.

    **Deploy-Verifikation:** `OWNER_TOKEN`-Secret im Cloudflare-Dashboard
    für `ko-ai` gesetzt, Worker-Code v1.11 manuell über "Edit code"
    deployed (kein CI/CD-Workflow für diesen Worker vorhanden) — inkl.
    Stolperstein "Version committed ≠ auf 100% Traffic befördert"
    (Cloudflare legt bei Secret-Änderungen automatisch eine neue Version
    an, die erst nach explizitem "Promote" aktiv wird). Funktional
    bestätigt: CSP-ATM/NA-Live-Abfrage liefert für Axel (Owner) weiterhin
    die vollständige Expert-Ausgabe — Zugriff für den Owner unverändert,
    Public/Expert-Trennung für alle anderen Token-Inhaber jetzt serverseitig
    hart statt Client-Flag-basiert.

61. **✅ ERLEDIGT (27.08.2026): Aggregator-KI-Enrichment ohne Public/Expert-
    Trennung** *(aus Legal-Briefing-Audit)* — `enrich_shortlist_with_ai()`
    und `enrich_options_watchlist_with_ai()` (`market_aggregator.py`)
    erzeugen im nächtlichen Batch für alle Nutzer gleichermaßen konkrete
    Trade-Parameter (trigger, stopLoss, target, positionPct, leverageRec,
    strikeSuggestion, dte, deltaTarget) — kein Modus-Split im Code.

    **Zusatzfund beim Umsetzen (schwerwiegender als ursprünglich vermutet):**
    Die Auslieferung dieser Daten lief über drei `/public/*`-Endpunkte im
    `ko-sync`-Worker (`master_market_data`, `options_watchlist`,
    `daily_market_snapshot[_us]`), die **komplett unauthentifiziert** waren
    ("öffentlich, kein Token nötig" stand wörtlich im Code) — nicht nur für
    Beta-Tester mit `STATIC_TOKEN` einsehbar, sondern für jeden im Internet,
    der die URL kennt. Vermutlich der konkreteste Einzelfall dessen, was der
    Anwalt in Abschnitt 9–11 kritisiert hat.

    **Umsetzung:**
    - `ko-sync-worker.js` v2.0 → v2.1: alle drei `/public/*`-Endpunkte
      verlangen jetzt `Authorization: Bearer <STATIC_TOKEN|OWNER_TOKEN>`
      (gleiches Schema wie `ko-ai.js`). Zusätzlich werden
      `masterShortlist[].ki` und `optionsWatchlist[].ki` für Nicht-Owner
      gefiltert: `trigger/stopLoss/target/crv/holdingDays/positionPct/
      leverageRec` bzw. `strikeSuggestion/dte/deltaTarget/premiumEstimate`
      entfernt, `strategy/riskClass/keyRisk/note` bleiben erhalten (Badge
      "✓ KI-angereichert" + Strategie-Einordnung bleiben für alle sichtbar,
      nur ohne konkrete Zahlen). Owner (`OWNER_TOKEN`) erhält weiterhin die
      vollständigen Rohdaten.
    - `axel-scanner/index.html` v480/v481: neue Helper-Funktion
      `_publicKvAuthHeaders()`, an allen sechs Aufrufstellen der drei
      Endpunkte ergänzt.
    - **Übersehen beim ersten Durchgang, per Live-Fehler entdeckt:**
      `ko-modules/ko-market-state.js::loadHistoryFromAggregator()` (siebte
      Aufrufstelle, separates CDN-verteiltes Repo) rief `master_market_data`
      ebenfalls ohne Header auf → `KV 401`, Regime-History fiel auf
      inkrementellen Fallback zurück (kein Absturz, aber Datenverlust bei
      der 30-Tage-History). Fix in v2.5, `index.html`-CDN-Hash-Pin auf
      `a834eb47fa34fb588b15b3cdef7f483e0d33f112` aktualisiert (v481).
    - **`ko-sync`-Worker hatte zusätzlich noch gar keine `STATIC_TOKEN`/
      `OWNER_TOKEN`-Secrets** (separater Worker von `ko-ai`, keine
      gemeinsame Secret-Verwaltung) — nachträglich mit denselben Werten wie
      bei `ko-ai` ergänzt, plus erneut das "Promote-auf-100%"-Stolperstein
      von №60.

    **Begründung für Token-Pflicht statt Beibehaltung als unauthentifiziert:**
    Axels ursprüngliche Kostenkontrolle (kein teures Neu-Generieren pro
    Beta-Tester-Abruf) hängt am einmal-täglichen Aggregator-Batch, nicht am
    fehlenden Login — ein reiner Lesezugriff auf fertige KV-Daten kostet
    nichts zusätzlich, mit oder ohne Token.

    **Verifikation (Konsole, nach vollständigem Fix):** `[MSE v2] History
    aus Aggregator geladen — 175 Tage`, `[KV-Scanner] 732 Ticker geladen`,
    Morning Briefing lädt sauber aus KV-Cache — keine 401er mehr. Zwei
    unabhängig bestehende, nicht durch diese Änderung verursachte
    Restmeldungen bewusst nicht weiterverfolgt: `[HomeSektorKondensat]
    nicht verfügbar` (vermutlich weiterer, noch ungeprüfter KV-Key-Aufruf
    ohne Header) und `[Auth] ko-auth nicht erreichbar — Fallback admin`
    (totes Code-Gerüst für ein künftiges Tier-System, `getUserFeatures()`
    wird aktuell nirgends gelesen — faktisch folgenlos, s. Beobachtungsposten
    unten).

62. **🔧 VORSCHLAG VORLIEGEND (27.08.2026): UI-Terminologie
    "Empfehlung"/"Handlungsempfehlung"** *(aus Legal-Briefing-Audit)* —
    Durchgängige Verwendung von "Empfehlung"/"Handlungsempfehlung" als feste
    UI-Labels (Buttons, Badges, Modulnamen) in `axel-scanner/index.html`,
    unabhängig davon wie deskriptiv der dahinterliegende KI-Text im
    Public-Modus tatsächlich formuliert ist. Systematische Durchsicht aller
    Fundstellen abgeschlossen (Entwickler-Changelog-Kommentare und
    Expert/EIC-only-Text bewusst ausgenommen — dort ist direktive Sprache
    seit №60 korrekt auf den Owner beschränkt). Konkrete Umbenennungsliste
    mit Axel abgestimmt (u.a. "HANDLUNGSEMPFEHLUNGEN"-Badge →
    "MODELLBEWERTUNG", "Beste Chance über alle Strategien finden" →
    "Höchste Modellkompatibilität über alle Strategien finden"). **Noch
    nicht umgesetzt** — zurückgestellt zugunsten der Rechtsgutachten-Fragen
    (№36-Ergänzung), da die grundsätzliche regulatorische Grenze
    (Interpretation vs. Datenbereitstellung) erst dort geklärt wird und das
    Ergebnis die endgültige Wortwahl mitbestimmen kann.

    *Verwandt mit: №60, №61, №36.*

63. **Beobachtungsposten, kein akuter Punkt (27.08.2026, Nebenfund bei
    №61-Verifikation):** `ko-auth`-Worker existiert noch nicht;
    `verifyUserToken()` fällt bei Nichterreichbarkeit auf Tier `admin` mit
    allen Features zurück (`TIER_FEATURES_DEFAULT.admin`, inkl.
    `expertMode: true`). Aktuell folgenlos, da `_userTier`/`getUserFeatures()`
    nirgends im Code gelesen werden — totes Vorbereitungs-Gerüst für ein
    künftiges Free/Pro/Premium-Abomodell. **Wichtig für später:** Sobald
    `ko-auth` gebaut und `getUserFeatures()` erstmals verdrahtet wird, muss
    der "Fallback admin bei Nichterreichbarkeit" bewusst überdacht werden —
    sonst entsteht dort ein neues, dem heutigen №60-Fund strukturell
    ähnliches Problem (Fail-Open statt Fail-Closed bei Auth-Ausfall).

64. **Axel-Entscheidung (28.08.2026):** Eigener Ticker-Score
    `score_options_atmna()` für CSP(ATM/NA) soll gebaut werden — aktuell
    existiert nur ein regime-weiter Ampel-Tag (grün/gelb/rot fürs gesamte
    Regime), kein Score pro Einzeltitel wie bei anderen Strategien
    (`sDividend`, `sValue` etc.). **Separate Session, kein Nachmittagsprojekt**
    — reine Vormerkung. Hängt inhaltlich mit №65 zusammen (beide betreffen
    die ATM/NA-Aufbereitung), aber unabhängig planbar.

    **Nachtrag zu №64 (24.11.2026, Fassung 4 vom 25.11.2026; extern abgenommen 25.11.2026) — Status, Abgleich mit der Primärquelle, Messregeln für die Optionsbewertung**

    **Status:** Dokumentation und Backlog. Freeze unverändert; keine Änderung an Score, Registry oder Gates. Quellen: Buch „Optionen unschlagbar handeln“ (Primärquelle der ATM/NA-Regeln, erneut gegengelesen 24.11.2026), Livestream des Autors (Dez. 2021), Optionsdienst desselben Autors (2024), `docs/AUDIT-TRACKRECORD-STRESS-2026-11-24.md`. Keine Tickernamen.

    **1. Statuskorrektur**

    Der Eintrag №64 („soll gebaut werden“) ist veraltet:
    - `score_options_atmna()` ist seit 16.09.2026 implementiert (`ko-aggregator/market_aggregator.py`, Docstring „NEU (16.09.2026, Backlog #64)“; Leaderboard `options_atmna` = Top 20 nach `sAtmna`).
    - Die Regeln aus der Primärquelle stehen seit 18.08.2026 in `ko-modules/ko-strategy-registry.js` (`atmna.rules`: ATM, 30 Tage, Monatsverfall bevorzugt, Prüfpunkt 5 Tage vor Verfall, Gewinnmitnahme 50/60/70 % nach Restlaufzeit, drei Rollstufen mit 30–60 Tagen und höchstens 90, asymmetrischer Covered Call nach Andienung, Basispreis-Abstand höchstens 2,5 %).

    Vorschlag: №64 als umgesetzt kennzeichnen (Datum 16.09.2026) und auf diesen Nachtrag verweisen. „Umgesetzt“ bezeichnet nur die Implementierung. Drei Ebenen bleiben getrennt: (1) Implementierung der Regeln, (2) Übereinstimmung mit der Primärquelle (Abschnitt 2: teilweise), (3) empirischer Nutzen (nicht belegt; nur über die Hypothesen in Abschnitt 4).

    **2. Abgleich Score gegen Primärquelle**

    | Kriterium | Primärquelle | UIQ heute | Befund |
    |---|---|---|---|
    | Strike, Laufzeit, Prüfpunkt, Rollen | ATM, ~30 Tage, 5 Tage vor Verfall, drei Rollstufen (30–60 Tage, höchstens 90) | in der Registry abgebildet (`atmna.rules`) | übereinstimmend |
    | Gewinnmitnahme | als Beispiel („eine Möglichkeit wäre“): schließen, wenn mindestens 70 % der Prämie in den ersten 50 % der Laufzeit verdient sind; zusätzlich z. B. Gewinnstopp bei 75 % | Registry: schließen bei 50 % (Restlaufzeit > 50 %), 60 % (30–50 %), 70 % (< 30 %) | teilweise Übereinstimmung; Abweichung der Schwellen (UIQ schließt in der ersten Laufzeithälfte schon bei 50 % statt 70 %) noch fachlich zu bewerten → H-FIN-7 |
    | Endspiel nach Andienung | 1 Call am Geld, ~30 Tage, je 200 Aktien (asymmetrischer Covered Call); Erhöhung auf 2 Calls in Rollstufe 3 | Registry `postAssignmentEndgame`: 1 ATM-Call je 200 Aktien, 30 Tage | in der Registry abgebildet; von der Auswertung (Trade-Doktor) noch nicht geprüft |
    | Einstiegssignal | RSI ≤ 70 und **steigend**; MACD-Histogramm ≥ 3 Tage steigend **oder** MACD-Kaufsignal ≤ 7 Tage | Bonus für RSI-**Niveau** 40–60 und Bollinger-Mitte; keine Richtung, kein MACD | Abweichung; Nutzen offen → H-FIN-9 |
    | Qualität des Basiswerts | Umsatz, Gewinn je Aktie, operativer/freier Cashflow über ~10 Jahre steigend; Ausschüttungsquote ≤ 60 %; KGV < 20 (Tech höher) | nicht im ATM/NA-Score; `score_underlying_assignment_quality()` (UAQ) existiert separat, fließt nicht ins Ranking | Lücke; → H-FIN-10 (gemeinsam mit H-DIV-1) |
    | Volatilität | hochvolatile Aktien meiden (Verweis auf das Kapitel zur impliziten Volatilität); ruhig verlaufende Aktien bevorzugen | HVP = Perzentil der aktuellen 30-Tage-**historischen** Volatilität innerhalb der eigenen letzten 252 Handelstage (`calc_hv_percentile`), also relativ zur eigenen Historie, weder absolute Höhe noch implizite Volatilität; Gate HVP ≥ 20, Bonus min(HVP/5, 15) Punkte, d. h. höheres HVP → höherer Score | mögliche inhaltliche Spannung; Metriken nicht unmittelbar vergleichbar (Quelle: absolute bzw. implizite Volatilität; UIQ: relatives Perzentil der historischen Volatilität) |
    | Kursband | 15–80 $ (kapitalabhängig) | weder Gate noch Score | Lücke; bewusst offen lassen, da kontoabhängig |
    | Optionsliquidität | Open Interest und Tagesvolumen dreistellig, enge Spanne, Basispreis-Abstand ≤ 5 %, Weeklies als Plus | ohne Optionsketten nicht abbildbar (CAQ bewusst nicht implementiert) | dokumentierte Datenlücke |
    | Quartalszahlen | kein Ausschlussgrund; nur bei regelmäßigen Sprüngen > 10 % abwägen | gemeinsames Earnings-Gate `_options_base_candidate_gates` für CSP, ATM/NA, Weekly und Collar, **gilt also auch für `options_atmna`**: Sperre bei Zahlen in 1–7 Tagen, Malus −20 Punkte bei 8–14 Tagen; Zahlen in 15–30 Tagen (innerhalb einer 30-Tage-Laufzeit) ohne Einfluss | UIQ strenger als die Quelle; bewusste Abweichung, nicht stillschweigend vereinheitlichen |

    **3. Messregeln für die Bewertung von Optionsstrategien**

    Diese Regeln betreffen nur Auswertung und Darstellung, nicht die Scores.

    | Nr. | Regel | Begründung |
    |---|---|---|
    | M1 | Eine Trefferquote wird nie ohne Höhe der Verluste bzw. Erwartungswert ausgewiesen | Bei Short Puts mit niedrigem Delta ist eine hohe Quote strukturell; bei ATM/NA entsteht sie vor allem durch Rollen |
    | M2 | Gerollte Positionen zählen als **ein** Trade (Rollkette), Ergebnis erst bei Abschluss der Kette | sonst erscheint jeder Rollvorgang als eigener Gewinner |
    | M3 | Bewertung zusätzlich zum Tageskurs inklusive offener Buchverluste; je Rollkette zusätzlich der größte zwischenzeitliche Buchverlust und die Dauer der Kette. **Offener Spezifikationspunkt** (vor jeder Auswertung festzulegen); Vorschlag: Buchverlust täglich zum Schlusskurs (Options-Mittelkurs und Aktie), ausgewiesen in Dollar und in Prozent des höchsten in der Kette gebundenen Kapitals (Basispreis × 100 × Kontrakte); Dauer in Handelstagen von der Eröffnung des ersten Puts bis zur Schließung der letzten Position einschließlich Endspiel. Ohne Optionskurse (vor Phase D) nicht berechenbar. Noch festzulegen: (1) ob realisierte Ergebnisse geschlossener Teilpositionen mit dem Buchergebnis der offenen Positionen zu einem kumulierten Kettenergebnis verrechnet werden; (2) wie Aktienbestand, Covered Calls und Dividenden nach Andienung in die Bewertung der Kette eingehen; (3) wie das höchste gebundene Kapital nach Andienung bestimmt wird. **M3 darf vor diesen Festlegungen nicht als vollständig spezifizierte Messregel in eine Auswertung übernommen werden.** | die Trefferquote einer Rollstrategie zeigt offene Verluste nicht; ohne diese Angaben kann wiederholtes Rollen wirtschaftlich problematische Positionen lange offenhalten, ohne in der Schlussbilanz sichtbar zu werden |
    | M4 | Track-Record-Werte der Optionslisten heißen „Basiswert-Referenz, keine Options-P&L“ | entspricht Backlog-Punkt B4 |
    | M5 | Ranglisten mit identischer Sortierung zählen als **eine** Evidenzquelle **für die Kandidatenauswahl**. Unterschiedliche Strategieausführungen und deren wirtschaftliche Ergebnisse werden dadurch nicht gleichgesetzt und nicht aus der Auswertung entfernt; verhindert wird nur, dass dieselbe Auswahlbasis mehrfach als unabhängige Bestätigung zählt | Dokumentierter Auditbefund: Die drei Ranglisten waren an den 44/44 gemeinsamen Tagen des Auditzeitraums identisch. `options_weekly` und `options_collar` sind Top 20 nach `sCsp`, also dieselbe Liste wie `options_csp` (`market_aggregator.py`, Leaderboard-Definitionen; Weekly bewusst, Collar als dokumentierte Wissenslücke) |
    | M6 | Für ATM/NA ist „Quartalszahlen in der Laufzeit“ in der Auswertung kein Risikofaktor an sich, sondern nur bei historisch großen Kurssprüngen nach Zahlen. Geltungsbereich: Das betrifft die Auswertung, nicht die Auswahl; in der Auswahl gilt das gemeinsame Earnings-Gate auch für ATM/NA (Abschnitt 2, Zeile Quartalszahlen) | Primärquelle; die abweichende Regel des Optionsdienstes (Ausschluss) gilt für dessen Delta-<-0,20-Ansatz, nicht für ATM/NA |

    **Folge für Backlog-Punkt B3 (Track-Record-Audit):** Die Ursache der identischen Options-Ranglisten ist damit geklärt: Sie sind beabsichtigt bzw. als Wissenslücke dokumentiert, kein Datenfehler. B3 wird aufgeteilt: **B3a** (abgeschlossen als Dokumentation und Auswertungsregel M5; das ist keine empirische oder fachliche Bestätigung, dass `sCsp` für die Collar-Auswahl geeignet ist) und **B3b** (offene Fachfrage: Ist `sCsp` die geeignete Bewertungsfunktion für die Collar-Auswahl?).

    **4. Bezug zu den Quellenregeln**

    Prüfung der Abweichungen nur über die vorab definierten Hypothesen: H-FIN-7 (Gewinnmitnahme), H-FIN-8 (Rollen zum Tageskurs), H-FIN-9 (Einstiegssignal), H-FIN-10 (Qualitätsfilter); s. `docs/SUITE-BACKLOG-QUELLENREGELN-LUDWIG.md`. Eine Änderung von `score_options_atmna()` erst nach bestandenem Abbruchkriterium und außerhalb des Freezes. Die abweichende Behandlung von Quartalszahlen bleibt eine bewusste Abweichung und wird nicht stillschweigend zwischen Strategien vereinheitlicht.

    **Abgrenzung zu Runde 2:** Dieser Nachtrag ändert nichts an `PRAEREG-TR-RUNDE2-GATES-2026-11-24.md`. Die Messregeln M1–M6 dürfen Zusammensetzung und Bewertung der konfirmatorischen Stichprobe nicht verändern.

65. **✅ VOLLSTÄNDIG ERLEDIGT (29.08.2026, Kernfund 28.08.2026): Clientseitig
    eingebetteter EIC-Instruktionsblock unabhängig vom serverseitigen
    isOwner-Gate** *(Legal-Briefing-Audit, wichtigster Folgefund zu №60/61)*

    **Befund:** `getKiSystemPrompt()`/`getMorningBriefingPrompt()`
    (`ko-prompts.js::_getSystemPrompt()`/`_getMorningPrompt()`) bauten
    clientseitig einen kompletten "EIC-Instruktions-Block" (u.a. "gib
    KONKRETE, DIREKTE Handlungsempfehlungen") **direkt in den User-Prompt-
    Text** ein — gesteuert allein durch `_expertModeActive`/`_eicUnlocked`
    (Client-Variablen, selbstgesetzter PIN, s. №60). Das lief am
    serverseitigen `isOwner`-Gate in `ko-ai.js` komplett vorbei: Der Worker
    wählt zwar korrekt den Public-Systemprompt für Nicht-Owner, aber der
    eingebettete User-Prompt-Text enthielt trotzdem die EIC-Instruktion —
    live beobachtet an einer Covered-Call-Analyse im Public-Toggle-Zustand,
    die trotzdem konkrete Strike/Delta/Prämien-Zahlen + Rangfolge
    ("AFL > GOOG >> CIFR") enthielt.

    **Fix (`ko-prompts.js` v2.5.6→v2.5.7, `index.html` v483):**
    `_getSystemPrompt()`/`_getMorningPrompt()` liefern jetzt IMMER die
    deskriptive Coaching-Variante, unabhängig vom `eic`-Parameter. Die
    Public/Expert-Unterscheidung liegt ausschließlich noch serverseitig
    (bereits isOwner-gehärtet). Für Axel als Owner keine Änderung der
    Ausgabequalität. `getKiSystemPrompt()`-Fallback-Kopie in `index.html`
    mitgezogen. Vollständig committed und verifiziert (0 Treffer für die
    gefährliche Instruktion, CDN-Pin korrekt auf neuen Commit-Hash).

    **Noch offen — strukturell verwandter, separater Befund:** Die
    Options-Desk-Strategie-Templates selbst (`ko-prompts.js`: `cc`, `atmna`,
    `csp_wheel`, `weekly_income`, ggf. weitere von den 14 Strategien)
    verlangen in ihrer `AUFGABE`-Sektion **unabhängig vom eic-Fix oben**
    explizit konkrete Strike-Empfehlung/Prämien-Schätzung/TOP-3-Rangfolgen —
    das ist ein anderer Mechanismus (Aktions-spezifisches Prompt-Template,
    kein `_getSystemPrompt()`-Aufruf) und war nicht Teil dieses Fixes.
    `atmna` hat zusätzlich einen fest einprogrammierten Text-Marker
    "⛔⛔⛔ EIC-MODUS ⛔⛔⛔" im Template selbst. **Vollständige 14-Template-
    Bestandsaufnahme (von Axel angefordert) wurde nur teilweise
    durchgeführt** (csp_wheel, atmna, weekly_income, cc, collar, momentum
    gesichtet; ko, breakout, vcp, swing, meanrev, dividend, value,
    fading_short nur per Keyword-Scan grob klassifiziert, nicht einzeln
    gelesen) — Fortsetzung für morgen vorgemerkt.

    **Zu klären, bevor hier weitergebaut wird:** Axel hat parallel heute
    (Commit-Historie zeigt v482 in `index.html`, `ko-sync-worker.js` v2.2,
    `market_aggregator.py` v5.38.0) bereits ein Options-Desk-Redesign mit
    `t.ki_eic`-Feld umgesetzt (serverseitig gefilterte Owner-only-Zahlen,
    passend zur Entscheidung "gemeinsame Analyseschicht + numerischer
    Owner-Extra-Layer"). Unklar, ob dieses Redesign die Prompt-Text-Ebene
    (`ko-prompts.js`-Templates) bereits mit abdeckt oder nur die
    Daten-/Rendering-Schicht (`market_aggregator.py`, `ko-sync-worker.js`,
    Karten-Darstellung) — **erste Aufgabe morgen: Abgleichen, was von №65
    durch das bereits umgesetzte Redesign erledigt ist.**

    **✅ VOLLSTÄNDIG ERLEDIGT (29.08.2026):** 14-Template-Bestandsaufnahme
    abgeschlossen — die 8 gestern nur grob klassifizierten Templates (`ko`,
    `breakout`, `vcp`, `swing`, `meanrev`, `dividend`, `value`,
    `fading_short`) verlangten alle ebenfalls konkrete Handlungsparameter,
    exakt wie bei den bereits bekannten fünf Options-Templates. Fix:
    `ko-prompts.js` v2.5.7→v2.6.0 — jede der 14 `.prompt(ctx)`-Funktionen
    prüft jetzt `ctx.isEic`; ohne explizites `true` läuft einer von zwei
    neuen geteilten Public-Buildern (`_publicEquityPrompt`/
    `_publicOptionsPrompt`, deskriptiv, keine Kursziele/Stops/Strikes/
    Deltas/Prämien, basierend auf dem je Strategie bereits vorhandenen
    `focus`-Array). `ctx.isEic` wird jetzt einheitlich in `openKiBriefing()`
    und `runOptionsKiBriefing()` gesetzt (`index.html` v484) — vorher nur
    bei `value`. Das zum Options-Desk-Redesign parallel gebaute `t.ki_eic`
    (Backlog oben) ist ein separater, unabhängiger Mechanismus (filtert
    nächtliche Batch-Zahlen server-seitig über `ko-sync-worker.js`) und
    deckte die hier gefixte Live-Prompt-Ebene nicht ab — beide Mechanismen
    bleiben nebeneinander bestehen, keiner ersetzt den anderen.

    **Drei Zusatzfunde beim Umsetzen, alle mitbehoben:** (a) hart
    verdrahtetes `strat === 'atmna'` in `runOptionsKiBriefing()` sendete
    unconditional `expert_mode:true` an `ko-ai.js`, unabhängig vom
    tatsächlichen EIC-Status des Nutzers — folgenlos für die
    Vertraulichkeit (isOwner-Gate seit №60 hält das ab), aber fachlich
    falsch, jetzt korrigiert. (b) `runValueKiBriefing()` rief die Action
    `'value_briefing'` auf, die in `ko-ai.js`/`ACTION_CONFIG` nicht
    existiert — der Call schlug dadurch **immer** fehl und die Funktion
    lief **permanent** über einen Direkt-Anthropic-API-Fallback im Browser
    (eigener API-Key des Nutzers), komplett außerhalb der
    BaFin-Compliance-Architektur (kein System-Prompt, kein isOwner-Gate,
    kein Rate-Limiting) — korrigiert auf `'ki_briefing'`. (c) im
    `value`-Template wurde `ctx.tickers` (von `index.html` übergebene
    Kandidatenliste) nie serialisiert — Value bekam praktisch keine
    Einzeltitel-Daten, nur den kurzen Datums/Regime/VIX-Header; jetzt
    behoben, inkl. Feldnamen-Mismatch zwischen den zwei Aufrufstellen
    (`rs`/`rsRating`, `hvp`/`ivp`).

    **Bewusst NICHT angefasst — Axel-Entscheidung (29.08.2026):** der
    `ki_briefing_expert`-System-Prompt in `ko-ai.js` (Direktiv-Sprache
    "Handeln:"/"priorisieren"/"militärisch präzise", Quelle der vom
    externen Reviewer kritisierten ATM/NA-Ausgabe) bleibt für den
    EIC/Owner-Zugriff unverändert. Begründung: EIC ist rein persönlicher
    Eigengebrauch (kein Kunden-/Beratungsverhältnis, keine Verbreitung an
    Dritte) — MAR/WpHG-Anlageberatungstatbestände setzen beide eine
    Drittwirkung voraus, die hier architektonisch ausgeschlossen ist
    (isOwner-Gate seit №60). Axel möchte im EIC-Modus ausdrücklich die
    vollen, nicht entschärften regelbasierten Strike-/DTE-/Roll-Empfehlungen
    weiter nutzen. Diese Entscheidung gilt spezifisch für die Action
    `ki_briefing` (Options-Desk-Buttons) — s. №66 für die separate,
    unverdrahtete `eic`-Action.

    *Verwandt mit: №60, №61, №62, №64, №36, №66.*

66. **Entscheidung (29.08.2026): `eic`-Action bleibt unverändert und
    unverdrahtet — Warnpflicht bei künftiger Anbindung** *(Legal-Briefing-
    Audit, Anschlussfrage zu №65)*

    **Kontext:** Nach der externen Review des ATM/NA-Outputs (harsche
    Kritik an "Handeln: WMT priorisieren"-Sprache, Quelle:
    `ki_briefing_expert`-System-Prompt) wurde geprüft, ob die noch
    schärfere, separate `eic`-Action (eigener System-Prompt, baut Axels
    reale Portfolio-Charakteristika — NAV ~€212K, aktive Positionen
    namentlich, Delta-Budget-Regeln — direkt ein; PFLICHT-Output u.a.
    `AKTION: KAUFEN/VERKAUFEN/HALTEN`, Entry/Stop/Ziel in $, Positionsgröße
    in % und €, abschließendes "EIC-FAZIT: klare Empfehlung ohne
    Einschränkung") ebenfalls Handlungsbedarf hat.

    **Befund:** (a) Zugriff bereits vollständig gehärtet seit №60
    (`action === 'eic' && !isOwner` → 403). (b) Vollständige Codesuche
    (`index.html`, `ko-modules/*`, restlicher `ko-aggregator`) bestätigt:
    **keine einzige Aufrufstelle** für `action: 'eic'` existiert aktuell
    irgendwo im Frontend — totes, aber vollständig zugriffsgeschütztes
    Backend-Feature.

    **Entscheidung (Axel, 29.08.2026):** So lassen, kein Umbau. Begründung
    (Claude-Empfehlung, von Axel übernommen): MAR (Investment Recommendation)
    und WpHG/MiFID (Anlageberatung) setzen beide eine Verbreitung an Dritte
    bzw. ein Kunden-/Beratungsverhältnis voraus — ein Tool, das ausschließlich
    dem Betreiber selbst anzeigt, was es aus dessen eigenen Regeln berechnet,
    fällt nicht darunter. Zusammen mit dem toten Frontend-Pfad kein
    Handlungsbedarf; vorsorgliche Entschärfung ohne aktiven Nutzungspfad wäre
    Aufwand ohne Wirkung (Pareto-Prinzip). Axel nutzt EIC-Modus bewusst und
    regulatorisch unabhängig für die vollen, nicht entschärften
    regelbasierten Strike-/DTE-/Roll-Empfehlungen.

    **Warnpflicht (verbindlich):** Falls die `eic`-Action jemals eine
    UI-Anbindung bekommt (Button, Menüpunkt, o.ä.), muss sie vorher densel­ben
    Public/EIC-Review durchlaufen wie ATM/NA in №65 — diese Entscheidung gilt
    nur für den aktuellen, unverdrahteten Zustand.

    *Verwandt mit: №60, №65, №36.*

67. **✅ Erstfassung (29.08.2026): UIQ Regulatory Language Specification v1.0**
    *(Externe Rechtsberatung, vierter Review-Zyklus zum CSP(ATM/NA)-Public-
    Output)*

    **Auslöser:** Vier aufeinanderfolgende Review-Zyklen (28./29.08.2026) am
    selben Output zeigten denselben Fehlermodus — einzelne problematische
    Formulierungen verschoben sich mit jeder Runde, statt strukturell zu
    verschwinden (v2.6.0 → v2.6.1 → v2.7.0 → v2.8.0 in `ko-prompts.js`).
    Reviewer-Empfehlung (Zyklus 4): nicht weitere Einzelfälle prüfen, sondern
    ein verbindliches, modulübergreifendes Sprach-Regelwerk erstellen, das
    der Fachanwalt als konkret geprüftes Produktverhalten beurteilen kann,
    statt einer abstrakten Beschreibung.

    **Umsetzung:** Neues Dokument `docs/UIQ-REGULATORY-LANGUAGE-SPEC.md`
    (v1.0) — konsolidiert alle bisherigen Wortverbote/Ersatzformulierungen
    aus den vier Review-Zyklen in ein einziges Regelwerk: was UIQ sagen
    darf/nicht darf (§1), konsolidierte Verbotsliste (§2), Pflicht-
    Ersatzformulierungen (§3), Datenhoheit-Katalog was ausschließlich beim
    Broker bleibt (§4), Pflicht-Abschlussformulierung (§5), Modul-Rollout-
    Status über alle 10+ Strategien plus Morning Briefing/Master
    Shortlist/Deep Dive (§6), Single-Source-Prinzip Spec-vor-Code (§7).

    **Zwei neue Fehlerkategorien identifiziert (Zyklus 4), die kein
    regulatorisches, sondern ein fachliches Problem sind — noch NICHT in
    `ko-prompts.js` kodiert, s. Spec §9:**
    - **Begriffs-Integrität:** UIQ-Indikatoren dürfen nicht durch ähnlich
      klingende, aber fachlich andere Begriffe ersetzt werden (Fund:
      "HVP96%" wurde im Output als "IV-Percentile" bezeichnet — Historical
      vs. Implied Volatility sind unterschiedliche Größen); Extremwert-
      Label müssen zur Zahl passen (Fund: RSI 77 fälschlich als
      "Überverkauftheitssignal" statt "überkauft" bezeichnet).
    - **Kausalitäts-Integrität:** mehrgliedrige Kausalketten ohne
      Datenbeleg sind verboten (Fund: "komprimierte Prämie → höhere
      Wahrscheinlichkeit → zügige Gewinnmitnahme" sowie "RSI 30 →
      Gegenbewegung → keine Andienung" — beides aus den Modelldaten nicht
      ableitbar).

    **Status:** Entwurfsstufe (v1.0), Grundlage für Backlog №36
    (Rechtsgutachten). §9 dokumentiert vier offene Punkte: Kodierung von
    §1.3/§1.4 in `PUBLIC_REGULATORY_GUARDRAIL`, ersatzlose statt gehedgte
    Streichung von Prämienerwartungs-Sätzen, Modul-Rollout (Master
    Shortlist → Equity-Strategien → Deep Dive), SUITE.md-Verweis (dieser
    Eintrag).

    *Verwandt mit: №65, №66, №36.*

68. **✅ Erledigt (29.08.2026): Regulatory/Architecture Review von SUITE.md
    selbst — Public Safety Boundary verankert** *(externe Rechtsberatung,
    fünfter Review-Zyklus — diesmal nicht am Output, sondern am
    Dachdokument selbst)*

    **Befund:** SUITE.md 4.24 beschreibt an mehreren Stellen noch "das
    ideale UIQ" (interne Architekturphilosophie), während die Suite
    inzwischen über die vier vorangegangenen Review-Zyklen (№65)
    regulatorisch das tatsächlich veröffentlichbare UIQ definiert hat —
    beides muss zusammengeführt werden, ohne die technische Architektur
    (MCM, Decision Engine, Strategie-Gates, ML-Konzept) anzutasten.
    Empfohlene Methodik (übernommen): drei Ebenen trennen — **A**
    unverändert lassen (Technik), **B** intern schärfen (Decision-System-
    Sprache bleibt intern erlaubt), **C** neue Public Boundary ergänzen.

    **Umsetzung (kein Rewrite, gezielte Ergänzungen):**
    - **§0 (Leitprinzip):** neuer Abschnitt "Interne vs. öffentliche
      Beschreibung" — die OB/WIE/WAS-Formulierung bleibt intern gültig,
      für Public-Kontexte gilt die Ersatzformulierung "UIQ strukturiert
      die Entscheidungsfindung des Nutzers …". Neues Design-Prinzip:
      "UIQ hat für dich entschieden" ist in keinem Public-Kontext eine
      zulässige Selbstbeschreibung.
    - **Grundgesetz #4 (No-Hallucination)** ergänzt: gilt jetzt explizit
      auch für Validierungssprache — "wissenschaftlich validiert"/"Beweis"
      nur bei tatsächlicher externer wissenschaftlicher Validierung, sonst
      "historisches Testergebnis unter definierten Modellannahmen".
    - **Neues Grundgesetz #11 (Analyse/Execution-Trennung):** die
      UIQ/Broker-Funktionsmatrix (Strategie-Fit vs. konkrete Option,
      DTE-Bereich vs. exaktes Expiry, etc.) als verbindliche Prüfmatrix für
      jedes neue Options-Feature, nicht nur im Legal Briefing.
    - **Neuer Abschnitt §3.8 "Public Safety Boundary":** was Public darf/
      nicht darf, Abstufungs-Beispiel-Tabelle (zulässig → eindeutig
      außerhalb), regulatorische Selbstbeschreibungs-Regel ("konstruktiv
      darauf ausgelegt" statt der juristischen Schlussfolgerung selbst),
      Einordnung der bisherigen Output-Entwicklung als Beleg für
      strukturelle statt kosmetische Verbesserung.

    **Bewusst nicht umgesetzt:** kein Rewrite des 231-kB-Dokuments — der
    Reviewer hat das ausdrücklich empfohlen, um den Anwaltstermin klein und
    bezahlbar zu halten. Nächster Schritt (offen): §3.8 mit dem Legal
    Briefing für den Fachanwalt synchronisieren.

    **Nebenfund:** Reviewer zitierte in der Review-Begründung selbst den
    veralteten, bereits am 23.08. korrigierten Sharpe-Wert "1,66" (s.
    Changelog 4.18) statt des aktuellen Regime-Gate-Werts 1,76 — vermutlich
    Arbeit von einer älteren Dokumentfassung. Kein SUITE.md-Fehler, nur
    zur Kenntnis vermerkt.

    *Verwandt mit: №65, №67, №36.*

69. **Pareto-Roadmap „Beweisbarkeit vor Features" (neu 24.09.2026)** *(aus
    GitHub-Recherche Owner Earnings / Infrastruktur, 16 öffentliche Repos
    gesichtet, Code jeweils selbst gelesen, nichts ausgeführt)*

    **Leitlinie (Axel, 24.09.2026):** Aktuelle Phase ist „bestehendes System
    belastbar machen → Datenintegrität → reproduzierbare Evaluation →
    Compliance-Fähigkeit → Go/No-Go", nicht „mehr Intelligenz hineinbauen".
    Die Punkte A–D erzeugen praktisch keine laufenden API-Kosten.

    **Verbindliche Reihenfolge:**

    0. **Abschnitt-7/8-Templating abschließen** (Plan vom 13.09.2026) —
       **Stand ungeklärt, vor Beginn im Code verifizieren.** Zwei Aussagen
       vom 24.09.2026 widersprechen sich: (a) `UEBERGABE-2026-09-24.md`:
       Templating v1.22 → Produktions-Incident (Prompt-Anweisungen statt Text
       in Abschnitt 7+8 aller 15 Strategien), v1.23 = Rückbau, Neuaufbau als
       „Option B“ mit drei getrennten Rollen (`PromptInstruction78()` /
       `BuildPublicSection78()` / `insertAbschnitt78()`) festgelegt, aber
       nicht gebaut; (b) Recherche-Chat: „begonnen, Restpunkt
       `finalizeStrategyResult()`“. Wird vor A abgeschlossen, kein Umschwenken
       mitten im Umbau; die Roadmap für 25.09.2026 (Nachtlauf-Prüfung,
       Commit A Phase C, `fading_short`-Token-Limit) hat Vorrang vor №69.

    A. **Aggregator-Robustheit + Point-in-Time-Regel** (~1 Session)
       - Drei Statusebenen: **RUN SUCCESS ≠ DATA SUCCESS ≠ DATA QUALITY
         SUCCESS** — ein erfolgreicher GHA-Lauf mit 0/735 Tickern ist kein
         erfolgreicher Aggregator-Lauf.
       - Vor dem KV-Write: Mindestabdeckung relativ zum Universum (Vorschlag
         ≥95 % gescort, Pflichtfelder ≥98 %), sonst Abbruch ohne Write.
         Relative statt absoluter Schwellen, damit sie bei Universumsänderung
         nicht veralten. (Quelle: `j-poc/buffet-scanner`)
       - Ersatzquelle nur bei gleichem Datenstand (z. B. PCR-VIX-Proxy,
         CBOE-Feeds); kein älterer Stand unter neuem Datum.
         (Quelle: `397367315-hub/ai-buffett-quant`)
       - Fehler-Mail/Heartbeat bei gescheitertem oder unplausiblem Lauf —
         „keine Meldung" darf nicht „alles in Ordnung" bedeuten.
         (Quelle: `kdtmac/buffett-engine`)
       - **Point-in-Time-Regel** in die Fair-Value-Methodology-Spec (nur
         Doku, Engine bleibt eingefroren): Zeitkette `period_end → filed →
         available → snapshot → evaluation_date`; `available = filed + 1
         Handelstag` (konservativ, da EDGAR `companyfacts` keine
         Einreichungsuhrzeit liefert); Backtests nur mit `available ≤
         evaluation_date`. Hintergrund: EDGAR liefert je Jahr den zuletzt
         eingereichten (ggf. restated) Wert → sonst Look-ahead-Bias.

    B. **Faber-Vergleich** (~0,5–1 Session) — empirische Entscheidungsfrage
       vor Dezember, daher vor C
       - VIX3M/VIX-Gate (Punkt 34) vs. Faber-10-Monats-SMA (SPY,
         Monatsschluss, Umsetzung im Folgemonat) vs. Buy-and-Hold.
       - Zeitraum identisch zu Punkt 34 (18.09.2009–05.08.2026), gleiche
         Kostenannahmen.
       - Kennzahlen: Sharpe, Max Drawdown, Umschlag.
       - **Kein Tuning, Erfolgskriterium vor dem Lauf schriftlich fixieren**
         (Vorschlag: Gate gilt nur als überlegen, wenn es Faber bei Sharpe
         UND Drawdown schlägt).
       - Ergebnis in jedem Fall dokumentieren; ein negatives Ergebnis ist
         eine Erkenntnis, kein Fehlschlag.

    C. **Automatische Feldprüfung** in `ahsub/uiq-devtools` (~1 Session),
       bewusst klein
       - Feldverweise in `ko-prompts.js`/`index.html` per Regex →
         Referenzliste → Abgleich mit den Ausgabe-Keys von
         `market_aggregator.py` → PASS / MISSING / AMBIGUOUS.
       - Als Pre-Commit/GHA-Gate vor weiteren Feldänderungen; macht die
         7-Stellen-Checkliste (Entscheidung 07.09.2026, Option A) maschinell
         prüfbar. Noch keine Canonical Metrics Pipeline (bleibt v2.0).
       - (Quelle: `vikd1000/investment-council`, `validate.py`, MIT)

    D. **JSON-Sidecar + deterministischer Prüfer** für die Public-KI-Ausgabe
       (~1,5–2 Sessions), vor dem Fachanwalts-Termin (№36)
       - LLM liefert **nur Behauptungen** `{ticker, section, field, value}`.
       - **Code** ergänzt `snapshot_value` und `match` (mit
         Rundungstoleranz) und prüft Text ↔ Sidecar ↔ Snapshot (u. a.
         Ticker-Scope Abschnitt 3 vs. 4–9, zitierte Zahlen). Das LLM darf
         `match` nie selbst setzen.
       - Bei Fehler max. 1 Wiederholung; **kein zweiter LLM als Prüfer**.
       - Setzt die serverseitige Zweitkontrolle (Entscheidung 06.09.2026)
         um und ersetzt die fragile Ticker-Extraktion per Regex (vgl.
         Fettdruck-Bug 22.09.2026, v2.54.2).
       - (Quelle: `georgeztian/buffett-equity-research-graph`, MIT)

    **Zurückgestellt (bewusst nicht jetzt):**
    - *Stufe B (bedingt):* Belege pro Kriterium statt roher Zahlen im Prompt
      (zusammen mit Templating-Folgeschritten); Selbstwiderlegung mit
      Kippschwelle + beobachtbarem Prüfereignis (zuerst nur EIC §23);
      Value-Fallen-Flag + sektorabhängige Schwellen + Veto-Deckel (bei
      nächster Überarbeitung von `value`); zinsabhängige Bewertungsschwelle
      (Gewinnrendite − 10J-Anleihe) als Kontextfeld.
    - *Stufe C (Fair-Value-Auftauen bzw. v2.0):* Owner-Earnings-Kern —
      OE-Spanne gesamter Capex vs. Erhaltungs-Capex ≈ Abschreibungen
      (`kdtmac/buffett-engine`), SBC-Korrektur Ω = (Cw − Ce) + T + P·ΔS,
      OE = N + G − Ω (`ChenFindling/tragic-algebra-analyzer`), implizite
      Rendite als Anker, Realitätsanker-Test (Annahme ÷ letztes Quartal × 4);
      Quality-Style/Piotroski und Gewinnqualitäts-Warnsignale (nach
      Bewährung der Master-Prompts, vgl. 07.09.2026); Architektur
      Daten → Schema → reine Rechenschicht mit Herkunft pro Wert
      (= Canonical Metrics Pipeline / Option B); Uneinigkeit der
      Strategie-Scores als Meta-Merkmal (BN-Analyse).
    - *Nicht übernehmen:* Personas realer Investoren, direktive
      Kauf-/Verkaufsausgaben und Positionsgrößen, Multi-Agent- oder
      LLM-Prüfer-Workflows pro Ticker (Kostenkonflikt), einfache
      DCF-Rechner.

    **Lizenzhinweise:** MIT (Übernahme erlaubt): `investment-council`,
    `buffett-engine`, `buffett-equity-research-graph`. Ohne Lizenz (nur
    Konzepte): `tragic-algebra-analyzer`, `buffet-scanner`. GPL-3.0
    (kein Code in UIQ): `Benjamin-Graham-and-Warren-Buffett-Model-…`.

    **⚠️ Sicherheitswarnung:** `Choppy-superfamilymuscoidea9021/buffett-skills`
    ist eine Malware-Kopie von `agi-now/buffett-skills` (ZIP mit
    `Application.bat` → `compiler.exe` + `lua51.dll` + verschleiertem
    `gc.txt`, LuaJIT-Loader-Muster für Infostealer). Nie herunterladen oder
    ausführen. Künftige Repo-Sichtungen vorher auf Klone mit Zufallsnamen,
    ZIP/EXE im Repo und „SmartScreen übergehen"-Anleitungen prüfen.

    **Nicht mehr separat:** automatische Ticker-Universum-Pflege — läuft
    bereits als TICKER_MASTER Phase C + `add_ticker.py`; der
    Survivorship-Hinweis betrifft den offenen ex-IWV-Befund.

    **Vollständige Stoffsammlung:** `docs/UEBERGABE-2026-09-24.md`,
    Abschnitt „Nachtrag“.

    *Verwandt mit: №34, №36, Entscheidungen 06.09./07.09./13.09./18.09.2026.*

70. **earnings_invest — Earnings-Revisions-Strategie (RESEARCH, Phase 0
    abgeschlossen, Bau zurückgestellt)** *(Konzept Axel; Phase-0-Feasibility
    23.09.2026; Entscheidung 24.09.2026)*

    **Konzept:** `docs/EARNINGS-INVEST-STRATEGY.md` (v0.1, Axels Original,
    unverändert). Machbarkeitsbericht: `docs/EARNINGS-INVEST-PHASE0-FEASIBILITY.md`.
    Maßgeblich für Inhalt und Layer-Struktur sind diese beiden Dokumente,
    dieser Eintrag fasst nur Stand und Entscheidung zusammen.

    **Phase 0 (Data Feasibility) — abgeschlossen 23.09.2026, Punkte A/B/C:**
    - Alpha Vantage `EARNINGS_ESTIMATES` liefert EPS-Konsens-Snapshots
      (7/30/60/90 Tage zurück) und eine Revisionszählung up/down
      (7/30 Tage). **Nur für EPS** — für Revenue gibt es weder bei AV noch
      bei FMP eine Revisionshistorie. Die Lücke gegenüber Konzept §4
      (EPS und Revenue gleichrangig) ist nur über ein eigenes Archiv schließbar.
    - Historie quartalsweise ab 2017-06-30; Schema stabil über IBKR, MPC,
      MRK, NVDA, CAT und STNG (live getestet). FMP nur per Desk-Recherche,
      nicht mit eigenem Key.
    - Datenqualität: `eps_estimate_revision_down_trailing_7_days` oft `null`
      statt `0` (nie blind als 0 werten); Platzhalterwerte (MPC
      `revenue_estimate_high` sieben Quartale identisch 40 Mrd.); dazu
      Split-Artefakte und Nullwert-Anomalien als dokumentierte Muster.
    - `EARNINGS_CALENDAR`-Bulk gegen das 737-Ticker-Universum: 15 Ticker
      im 5–15-Handelstage-Fenster (Momentaufnahme 23.09.2026).
    - Punkt C: `earnings_estimates_archive.py` v0.3 in `ko-aggregator`
      committed — tägliches Point-in-Time-Archiv für EPS und Revenue
      (Python, analog `iv_layer.py`), Free-Tier-sicher über persistentes
      Tagesbudget-Log statt fixer Obergrenze, erkennt die drei
      Anomaliemuster.

    **Entscheidung (24.09.2026): noch nicht bauen.** Vor jeder darauf
    aufbauenden Arbeit zwei Prüfungen:
    (a) **Point-in-Time:** Ändert Alpha Vantage historische Schätzwerte
        nachträglich? Falls ja, sind die 7/30/60/90-Tage-Felder für
        Backtests nicht zeitpunktgetreu (Look-ahead-Bias, vgl. PIT-Regel
        №69 A).
    (b) **Backtest-Validität:** Ist der DCE-Backtest-Sharpe durch geglättete
        Renditen inflationiert?
        **→ Beantwortet 26.09.2026:** Geglättet sind die Renditen nicht
        (echte Tagesrenditen Schluss zu Schluss). Der Sharpe ist aber durch
        die zeitgleiche Verwendung des Regimes (**Look-ahead-Fehler**)
        inflationiert. Ein separater DCE-Score-Ranking-Backtest ist bisher
        nicht nachgewiesen; die Zahl „1,66“ stammt wahrscheinlich aus
        demselben Regime-Gate-Skript (nicht abschließend verifiziert).
        Details und Nachrechnung: №34. Konsequenz für №70: Jeder künftige
        Backtest (auch earnings_invest) muss Signal t → Position t+1,
        Wechselkosten und DSR enthalten. Offen bleibt nur (a).
        *(4.33: DSR nur mit `deflated_sharpe_ratio.py` ≥ v2.0 und nur als
        Nebeninformation; maßgeblich ist der Test gegen die jeweilige
        Benchmark, s. №34.)*

    **Offen:** erster echter Archivlauf (kein Dry-Run); Einbindung in den
    GHA-Workflow im Code verifizieren; danach Phase 1 (Feature
    Specification). Separat: Earnings-Vorfilter für das KI-Enrichment
    (Bezug №61).

    *Verwandt mit: №15 (IV-Archiv-Muster), №61, №69, №71.*

71. **Event & Surprise Gate · Sprint 1 (Deterministic Shadow Mode)**

    **Status:** BACKLOG · eigene Session · kein Eingriff in den produktiven Pfad
    **Ziel:** Kostenfreie, rein deterministische Event-Protokollierung für
    bereits veröffentlichte Kandidaten, um vor jeder KI-/News-Stufe empirisch
    zu prüfen, ob das Gate messbaren Informationswert liefert.

    **Architektur**
    - Separater Shadow-Step NACH `generate_public_recommendations.js`
    - Anforderung: Gate-Fehler dürfen den Digest nie beeinflussen. Vorgesehener
      Mechanismus: GHA `continue-on-error: true` (bzw. gleichwertig) — konkrete
      Umsetzung bei Implementierung im Workflow zu verifizieren
    - Liest die veröffentlichten Kandidaten aus dem bestehenden Output, verändert nichts
    - Persistenz: append-only JSONL im Repo (Content-Hash), keine DB-Tabellen

    **Scope**
    - Alle veröffentlichten Strategien; Ereignisfenster strategiespezifisch:
      DTE (csp_wheel, atmna, weekly_income, cc, collar) bzw. typische Haltedauer (Equity)
    - Earnings: Quelle = vorhandener Aggregator-Earnings-Kalender
    - Makro: FOMC, CPI aus statischer, versionierter Jahres-Kalenderdatei
    - SEC 8-K (nur homeMarket=US): Erkennung + Item-Nummer-Klassifikation (z.B. 2.02, 5.02, 1.01)

    **Status-Werte:** PASS · WARN · UNVERIFIED · NOT_APPLICABLE
    - zusätzlich `would_block` (bool, hypothetisch, ohne Wirkung)
    - Grundsatz RUN ≠ DATA ≠ DATA_QUALITY: fehlende/nicht abrufbare Daten nie als PASS

    **Pflichtfelder pro Eintrag**
    gate_version, snapshot_id*, ledger_id*, ticker, strategy, event_type, event_subtype,
    event_status, event_date_status**, event_time, source, source_verified, checked_at,
    reason_code, would_block
    (* vorhandene IDs verwenden — Existenz/Format im Code zu verifizieren)
    (** nur wo die Unterscheidung fachlich existiert: Earnings → `estimated | confirmed`
    zum checked_at-Zeitpunkt; FOMC/CPI/8-K → `null`)

    **Erweiterungskandidat: Surprise-Detektor „SigmaSpike“ (ergänzt 28.09.2026)**
    *(Quelle: A. Grimes, „Quantitative Analysis of Market Data: a Primer“, Abschnitt
    SigmaSpike. Übernahme bei Sprint-Start entscheiden — bleibt deterministisch,
    ohne LLM/News-API, also im Sprint-1-Rahmen.)*
    - **Zweck:** Das Kalender-Gate erkennt nur *angekündigte* Events. SigmaSpike
      erkennt *unangekündigte* Bewegungen, also Kursreaktionen, zu denen es im
      Kalender kein Event gibt (eigentlicher „Surprise“-Teil des Gates).
    - **Definition (je Ticker, Tagesschlusskurse):**
      `ret_t = C_t / C_{t−1} − 1` · `sd20_t = Stdabw(ret_{t−19..t})` ·
      `BaseVar_t = sd20_t × C_t` · `Spike_t = (C_t − C_{t−1}) / BaseVar_{t−1}`
      → Bewegung in Einheiten der eigenen jüngsten Vola, strikt PIT (nur Vortageswerte
      im Nenner).
      **Druckfehler im Buch:** Schritt 4 steht dort mit „ד statt „÷“; ohne
      Division ist das Ergebnis kein σ-Maß.
    - **Neue event_type:** `PRICE_SURPRISE`, `event_subtype` = `UNEXPLAINED`
      (kein Kalender-Event im Fenster ±1 Handelstag) bzw. `EXPLAINED`
      (fällt mit Earnings/FOMC/CPI/8-K zusammen), dazu das Zusatzfeld `spike_sigma`
      (vorzeichenbehaftet). Bei weniger als 21 Schlusskursen → `UNVERIFIED`, nie PASS.
    - **Schwellen empirisch, nicht normalverteilt:** 5–6σ-Tage kommen auch bei Large Caps
      mehrmals im Jahr vor. Die WARN-Schwelle (Startwert ±3σ, `would_block` nur
      hypothetisch) wird aus der Verteilung von `spike_sigma` im Shadow-Ledger
      kalibriert, bevor sie irgendwo wirkt; Schwelle versioniert über `gate_version`.
    - **Options-Bezug:** Implizite Vola läuft laut Grimes meist nahe der 20T-HV. Ein
      Spike ohne vorheriges IV-Ramp-up überrascht daher auch den Optionsmarkt.
      Später optional (mit IV-Archiv, №70/№15): IV-Anstieg vor dem Event protokollieren,
      um „angekündigte“ von „echten“ Überraschungen zu trennen.
    - **Offen / im Code zu verifizieren:** ob der Aggregator ≥21 Schlusskurse je Ticker
      bereits im veröffentlichten Output bzw. KV mitführt (sonst Lesezugriff auf die
      vorhandene Kurshistorie, kein neuer Datenabruf); Behandlung von Splits/Dividenden
      (adjustierte Kurse verwenden).

    **Bewusst NICHT in Sprint 1**
    LLM-Abfragen, News-API, Websuche, Competitive Intelligence, Wettbewerbergraph,
    wirksame BLOCK-Entscheidung, Änderung des Public Outputs, LLM-confidence

    **Bekannte Lücke:** Abend-Run (22:00 UTC) sieht keine US-Premarket-Meldungen —
    dokumentiert, Lösung (strukturierter Pre-Market-Check ohne KI) erst im Freigabemodus

    **Erfolgsmessung (forward-only, kein Hindsight)**
    PASS vs. WARN: Forward Return, Forward Drawdown, Gap-/Event-Moves;
    Anzahl Events, UNVERIFIED-Quote, FP/FN nach manueller Review

    **Exit-Kriterien**
    Kandidatenübernahme zuverlässig · Earnings/FOMC/CPI/8-K deterministisch erkannt ·
    JSONL reproduzierbar · Digest nachweislich unbeeinflusst · UNVERIFIED/NOT_APPLICABLE
    sauber von PASS getrennt · ≥30 WARN-Fälle oder ≥8 Wochen Shadow-Daten (später Eintretendes)

    **Danach:** Entscheidung über Sprint 2 (LLM-Extraktion, News-Discovery).
    Amgen/Novartis (Pelacarsen) als Golden Test Case für die Frage, ob Stufe 2
    indirekte Surprises prinzipiell findet — NICHT für Wirksamkeitsmessung
    (hindsight-kontaminiert).

    *Verwandt mit: №70 (Earnings-Datenbasis), №69 A (RUN ≠ DATA ≠ DATA QUALITY).*

72. **Scoring-/Daten-Integritäts-Audit aus Momentum-Briefing 26.09.2026 (neu 26.09.2026)**
    *(Anlass: Review des Scanner-Tab-Briefings „Momentum“, generiert 26.09.2026
    21:00, 10 Titel; Zweitmeinung eines externen Reviewers + Gegenreview Claude)*

    **Status:** AKTIV · löst den **Codefreeze** aus (siehe Kopf dieses Dokuments)
    **Charakter:** Diagnose zuerst (Grundgesetz #9) — alle Befunde unten sind
    **Hypothesen**, bis Rohdaten und Code sie belegen. Kein Score, keine
    Schwelle und kein Prompt wird vor Abschluss von A1 verändert.

    **Befunde im Snapshot**
    - **ARM:** SEPA-Score 100 bei Abstand −30,29 % zum 52-Wochen-Hoch.
      Minervinis Trend Template verlangt Kurs innerhalb von ca. 25 % unter
      dem 52W-Hoch → entweder prüft der Score das Kriterium nicht, oder
      `52W-H` wird anders berechnet als im Score (Intraday vs. Close,
      Split-Adjustierung, Datenquelle). Auffällig zusätzlich: EMA200-Abstand
      +32,1 % bei gleichzeitig −30 % zum Hoch.
    - **QTEC:** ETF im SEPA-Einzelaktien-Universum; Ausbruchsvolumen 19,11x
      bei negativem OBV (▼0,76) — typisches ETF-Artefakt
      (Creation/Redemption, Rebalancing, dünne Basis), nicht belegte Akkumulation.
    - **ASML:** Earnings-Feld leer, obwohl als engste EMA50-Lage im Fokus.
      Nächster Bericht laut Aggregatoren 14.10.2026 vor Börsenöffnung
      (Recherche 26.09.2026) — Status dort uneinheitlich
      (TipRanks „confirmed“, MarketChameleon „expected“); offizielle
      ASML-IR-Ankündigung noch nicht geprüft.
    - **HVP/IVP vermischt:** ARM mit HVP, ASML/QTEC mit IVP, trotzdem
      gemeinsame Aussage „niedrigstes Volatilitätssignal der Gruppe“.
    - **Markov-Stickiness 50 % = „mittel“:** bei zwei Zuständen Zufallsniveau;
      Schwellen (50–65 % = mittel) gegen Zustandsanzahl und Basismodell prüfen.
    - **Composite-Deckelung:** zwei Titel mit 100 bei n = 10 → Score
      diskriminiert an der Spitze nicht mehr („Top-Kohorte“ als Symptom).

    **Architekturgrundsatz (neu, gilt modulübergreifend):** Ein nachgelagerter
    Decision-/Briefing-Layer darf Fehler oder Unsicherheit aus dem
    vorgelagerten Daten-/Scoring-Layer nie durch eine sprachlich überzeugende
    Synthese verdecken. Solange A1 offen ist, darf ARM nicht uneingeschränkt
    als vollständiges SEPA-100-Setup erscheinen (betrifft nur künftige Outputs;
    der laufende Digest wird während des Freeze nicht angefasst).

    **Verbindliche Reihenfolge**

    **A1 · Deterministischer Snapshot-Invarianten-Prüfer.**
    *Ziel:* generischer, read-only Prüfer zur systematischen Erkennung von
    Daten-, Scoring- und Semantikwidersprüchen in UIQ-Snapshots — unabhängig
    von KI-Briefings und API-Aufrufen. Jeder manuell gefundene Befund wird als
    Regel formuliert und läuft danach über das gesamte Universum
    (Anekdote → systemweite Suche).
    *Ort:* `ahsub/uiq-devtools`, aufbauend auf dem bestehenden Feld-Audit.

    *Scope:*
    1. Generisches **Regelregister** mit stabilen IDs, Bedingung, erwarteter
       Invariante, Schweregrad, betroffenen Feldern und **Referenz auf eine
       dokumentierte fachliche Definition** (Quelle im Code bzw. Konzeptdokument).
       Keine Regel ohne Definitionsreferenz — sonst automatisiert der Prüfer
       eine falsche oder veraltete Annahme als Fehler.
    2. **Erste Regel `SEPA_TEMPLATE_52W`:** SEPA-Maximalscore nur bei
       Erfüllung sämtlicher verpflichtenden Template-Kriterien. Grenzwert und
       Berechnungsdefinition werden aus der tatsächlichen UIQ-Implementierung
       abgeleitet (nicht aus Literaturwerten angenommen). Diagnose-Ausgabe je
       Ticker: `price`, `high_52w` (+ Quelle, Intraday/Close,
       Split-Adjustierung, Zeitstempel), `dist_52w_high`, `sepa_score_raw`,
       `sepa_score_normalized`, `trend_template_52w_pass`,
       `trend_template_all_pass`, `failed_criteria[]`.
    3. Prüfung sämtlicher verfügbaren Ticker und Strategien pro
       Aggregator-Snapshot.
    4. Weitere Regelklassen: Score-Sättigung (Anteil am Maximum, Gleichstände,
       Streuung), Feldwidersprüche, Instrumentuniversum (z. B. ETF in
       Einzelaktien-Strategie), Metrikkonsistenz (HVP/IVP unter einem Label),
       Missingness (fehlend ≠ neutral), robuste Ausreißer (Median/MAD) und
       Label-Semantik (verbale Stufe ↔ Zahlenschwelle).
    5. Ergebnis als maschinenlesbarer **Auditbericht**: Regel-ID, betroffene
       Instrumente, Schweregrad, relevante Feldwerte.

    *Technische Anforderungen:*
    - Read-only: keine Änderung an Aggregator, Snapshot, Scores oder Outputs.
    - Keine KI-Aufrufe, keine zusätzlichen API-Kosten.
    - Reproduzierbar bei identischem Snapshot und Regelwerk.
    - Schweregrade `ERROR` · `WARNING` · `INFO`; keine Fehlerklassifikation
      ohne fachliche Invariante.
    - Regeln versioniert und mit positiven und negativen Testfällen abgesichert;
      ARM-Snapshot 26.09.2026 als erster Regressions-Fixture.

    *Abgrenzung:* A1 prüft die interne Konsistenz des Snapshots. Der
    JSON-Sidecar aus №69 prüft nachgelagert die Übereinstimmung zwischen
    validiertem Snapshot und KI-Aussagen.

    *Abnahmekriterium:* ARM wird durch `SEPA_TEMPLATE_52W` reproduzierbar
    erkannt, sofern der tatsächliche SEPA-Score die 52W-Bedingung verletzt,
    und der Prüfer weist alle weiteren entsprechenden Verstöße im geprüften
    Universum aus. Die Ursache ist genau einer Klasse zugeordnet:
    **Datenfehler** · **fehlendes Kriterium** · **missverständliche
    Score-Bezeichnung**. Fix-Regel für „Kriterium fehlt“ (Umsetzung erst nach
    Freeze-Aufhebung): Verstoß gegen hartes Template-Kriterium ⇒ Status
    `TEMPLATE_FAIL`, ein hoher Teilscore erscheint nie als vollständiges
    SEPA-Setup.

    **Zwischenstand 26.09.2026 (Code-Lesung, noch ohne Snapshot-Abgleich):**
    Quelle `ko-aggregator/market_aggregator.py`, `score_long_minervini()`.
    - **52W-Nähe ist kein Pflicht-, sondern ein Bonuskriterium:** ≥ −5 % → +20,
      ≥ −10 % → +12, ≥ −15 % → +6, darunter 0 Punkte ohne Malus. Pflicht (Return 0)
      ist allein Gate 1 (Stage-2-Kette Kurs > EMA50/SMA150/EMA200, 50 > 150 > 200).
    - **Sigmoid-Sättigung:** additive Rohpunkte bis ca. 178; die Glättung
      `100/(1+e^(−0,06·(raw−50)))` liefert gerundet bereits ab **raw ≥ 139 den
      Wert 100**. Ein ARM-ähnliches Profil ohne jeden 52W-Bonus (raw ≈ 158)
      ergibt 100. „SEPA 100“ heißt damit „genug Punkte“, nicht „alle
      Template-Kriterien erfüllt“ — erklärt auch die Top-Kohorten-Bildung.
    - `pctFromHigh52` wird sauber aus den Schlusskursen der letzten 252 Tage
      berechnet (`max(closes[-252:])`) — kein Hinweis auf Datenfehler.
    - **Vorläufige Klassifikation:** fehlendes Kriterium, verstärkt durch
      missverständliche Score-Bezeichnung. Formal bestätigt erst nach
      (a) Abgleich mit den echten ARM-Rohwerten des Snapshots und
      (b) Verifikation, dass das Briefing-Label „SEPA-Score“ auf `sMinervini`
      abbildet (Mapping in `axel-scanner`/`ko-prompts.js`, noch nicht gelesen).
    - **Zusatzfund (Bug, nicht gefixt — Freeze):** Liquiditäts-Malus im selben
      Score: `if avg_vol < 500_000: −20 elif avg_vol < 250_000: −35` — der
      zweite Zweig ist unerreichbar, sehr illiquide Titel erhalten −20 statt −35.
    - **Folgerung für das Regelregister:** zusätzlich zu `SEPA_TEMPLATE_52W` eine
      Sättigungsregel (Anteil Titel am Maximum je Score, Abstand Rohwert zur
      100er-Schwelle). Voraussetzung: Rohwert vor Sigmoid wird mit ausgegeben
      (bisher nicht) — für den Prüfer zunächst durch Nachrechnen im Devtool
      lösbar, ohne Aggregator-Eingriff. Da die Sigmoid-Glättung auch in
      anderen Strategie-Scores stecken kann, gilt die Sättigungsprüfung für
      alle Scores, nicht nur SEPA.

    Der Codefreeze bleibt gewahrt; Änderungen erfolgen ausschließlich in
    `uiq-devtools`.

    **A2 · Event-Status-Felder (billig, Risiko aktuell real).** Erweitert
    №71, kein eigener Gate-Bau: Earnings-Feld mit `event_date`,
    `event_source` (Unternehmens-IR vs. Aggregator), `event_verified_at`,
    `event_status` ∈ `CONFIRMED | PROJECTED | UNKNOWN | CONFLICT`.
    PROJECTED = aus historischem Muster geschätzt (rechnen mit Warnhinweis);
    UNKNOWN/CONFLICT nie als „kein Risiko“ bzw. PASS. Ein Aggregator, der
    „confirmed“ meldet, ist keine Bestätigung. Briefing nennt Datenlücken
    ausdrücklich. (Entspricht №71 `estimated | confirmed`, ergänzt um
    UNKNOWN/CONFLICT — bei Umsetzung Feldnamen vereinheitlichen.)

    **A3 · ETF-Universum + Volumen-Plausibilität.** Instrumenttyp vor der
    Strategieauswertung prüfen: Einzelaktien → SEPA inkl. RS/Earnings/VCP;
    ETFs → separates Momentum-Modell (Trend, relative Performance,
    Liquidität) oder separates Tag, nie als SEPA-Aktienkandidat.
    Volumen-Referenzbasis = **Median** 50 Tage (nicht Mittelwert).
    Audit-Schwellen (vorläufig, nicht kalibriert): < 3x regulär ·
    3–5x dokumentieren · ≥ 5x `VOLUME_OUTLIER_REVIEW` · fehlende/unplausible
    Basis → Volumensignal nicht verwertbar. Ausreißer ≠ negatives Signal,
    darf aber nie ungeprüft als Akkumulation in den Score gehen.

    **A4 · Metrik-Hygiene.** HVP und IVP getrennt ausgeben, keine gemeinsame
    Rangfolge; Markov-Stickiness-Schwellen gegen Übergangsmatrix und
    Zustandsanzahl kalibrieren; Composite als Rohscore + normalisiert +
    Perzentil getrennt ausgeben.

    **A5 · Entry-Readiness (erst nach A1–A4).** Eigener Status neben der
    Setup-Qualität: Pivot-/EMA50-Zone, Stop-Distanz, Chance-Risiko-Verhältnis.
    Ein perfekter SEPA-Score gibt keinen Einstieg frei. Public-Formulierung
    gemäß UIQ-REGULATORY-LANGUAGE-SPEC (qualitativ, keine Einzeltitel-Auswahl
    im Stil „ich würde X wählen“).

    **Zusatzbefund 27.09.2026 · PCR ist durchgehend ein VIX-Proxy (nur Doku,
    kein Fix — Freeze).** Code-Lesung `ko-aggregator/market_aggregator.py`:
    `fetch_pcr_cboe()` ruft
    `www.cboe.com/publish/scheduledtask/mktdata/datahouse/totalpc.csv` ab —
    die Adresse liefert HTTP 404 (Prüfung 27.09.2026), auf GitHub Actions laut
    Code-Kommentar zusätzlich 403. Damit greift bei **jedem** Lauf
    `calc_pcr_proxy()` — eine Umrechnung aus VIX-Niveau, VIX/VIX3M-Ratio und
    VVIX. Folgen: (a) Die PCR-Regeln im Macro Risk Overlay
    (`apply_macro_risk_overlay`: < 0,75 CC abgewertet, > 1,10 Spread bevorzugt)
    und die PCR in `calc_macro_zscores` reagieren faktisch auf die
    Vol-Struktur → **Doppelzählung** statt unabhängiger Sentiment-Information;
    (b) Label-Semantik: „PCR“ suggeriert eine gemessene Put/Call-Ratio
    (Grundgesetz „Briefing-Layer darf Unsicherheit nicht wegformulieren“ /
    A1-Regelklasse Label-Semantik). Die freie Cboe-PCR-Historie
    (`cdn.cboe.com/resources/options/volume_and_call_put_ratios/`) endet am
    04.10.2019 — auch die korrigierte URL liefert also keinen aktuellen Wert.
    **Entscheidungsgrundlage:** Regime-Backtest H2
    (`docs/REGIME-BACKTEST-ROADMAP-2026-09-27.md`) prüft auf 2006–2019, ob die
    echte PCR gegenüber dem Proxy Mehrwert hat. Kein Mehrwert → Proxy ehrlich
    als „VIX-Proxy“ benennen bzw. aus dem Overlay nehmen; klarer Mehrwert →
    Kosten-Nutzen-Prüfung einer aktuellen PCR-Quelle. Umsetzung erst nach
    Freeze-Aufhebung, Einordnung in A4 (Metrik-Hygiene).
    **Quantifiziert 27.09.2026 (H2-Datenaudit, `regime-test/results/h2_audit/`,
    deskriptiv, 2009–2019):** Der Proxy bildet die Put/Call-Ratio **nicht** ab –
    ρ(echte Cboe-Total-PCR, Proxy) 0,39; Zustände mit den produktiven Overlay-
    Schwellen (0,75/1,10) stimmen zu 42 % überein, **κ 0,08 (≈ Zufall)**. Zusätzlich
    ein **Kalibrierungs-/Skalenproblem**: mit dem Proxy meldet das Overlay an 51 % aller
    Tage „Gier“ (CC-Abwertung), mit der echten Total-PCR an 6,5 %. **Konsequenz
    (Doku, kein Fix – Freeze):** Der Proxy ist ein eigenständiger VIX-basierter
    Stressindikator und darf nicht als PCR bezeichnet oder interpretiert werden
    (Umbenennung „VIX-Stress-Proxy“); die Overlay-Schwellen sind unabhängig davon zu
    überprüfen. Ein PCR-Renditetest wurde bewusst nicht durchgeführt (Daten nur bis
    10/2019, aussageschwach); echte PCR bleibt Forschungsoption. Details:
    `docs/REGIME-BACKTEST-ROADMAP-2026-09-27.md` (H2).

    **Freeze-Aufhebung:** durch Axel, sobald das A1-Abnahmekriterium erfüllt
    ist (Regelregister + `SEPA_TEMPLATE_52W` laufen, Ursache klassifiziert,
    ARM-Fixture eingefroren). Die übrigen Regelklassen aus A1 Punkt 4 sind
    **kein** Freeze-Kriterium — sie wachsen danach laufend im Devtool weiter.
    Nach der Aufhebung zuerst der A1-Fix, dann A2–A5 als vorgezogener Block
    vor №69/№71.

    *Verwandt mit: №71 (Event-Gate), №69 A (RUN ≠ DATA ≠ DATA QUALITY),
    Grundgesetz #9 (Debug-Protokoll), №67 (Regulatory Language Spec).*
    
73. **Repo-Sichtbarkeit und Schutz proprietärer Prompts/Codes (neu 26.09.2026)**

    **Status:** OFFEN · Entscheidung vor Beta-Freigabe/Kommerzialisierung
    **Anlass:** Beim Anhängen für №72 fiel auf, dass `ahsub/ko-aggregator`
    öffentlich ist. Axel: Frage stellt sich ohnehin mit Blick auf öffentliche
    Zugänglichkeit von KI-Empfehlungen, proprietären Prompts und Code.

    **Zu klären (Bestandsaufnahme zuerst, dann Entscheidung):**
    - Sichtbarkeit aller UIQ-Repos erfassen (`ko-aggregator`, `ko-modules`,
      `axel-scanner`, `ko-sync`, `workers`, `UIQ-Suite`, `uiq-devtools`) und je
      Repo Inhalt einordnen: Scoring-Logik, Prompts, Konzeptdokumente, Secrets-Historie.
    - **Git-Historie:** Privatisieren schützt nichts, was bereits öffentlich war
      (Forks, Caches, Archive). Früher committete Secrets gelten als
      kompromittiert und müssen rotiert sein, unabhängig von der Sichtbarkeit.

    **Architektur-Abhängigkeiten, die eine reine Umstellung auf „privat“ brechen:**
    - `ko-modules` wird laut RUNBOOK über **jsDelivr** (hash-pinned) ausgeliefert —
      jsDelivr bedient nur öffentliche GitHub-Repos. Privatisierung ⇒ Auslieferung
      bricht; Ersatz nötig (z. B. Cloudflare Worker/Pages/R2).
    - **Prompts, die im Browser ausgeführt oder dorthin geladen werden, sind
      unabhängig von der Repo-Sichtbarkeit für jeden Nutzer lesbar** (DevTools).
      Echter Schutz heißt: Prompt-Aufbau serverseitig im Worker, Client erhält
      nur das Ergebnis. Das ist eine Architekturfrage, keine Einstellungsfrage.
    - **GitHub-Actions-Kosten:** öffentliche Repos haben unbegrenzte
      Standard-Runner-Minuten, private nur das Plan-Kontingent. Aggregator-,
      CoT- und Backup-Workflows vor Umstellung gegen das Kontingent rechnen
      (Projekt-Ökonomie).
    - GitHub-Integrationen (Claude-App, Watchdog-PAT, Cron-Trigger) auf
      Zugriffsrechte für private Repos prüfen.

    **Abwägung:** Öffentliche Nachvollziehbarkeit kann regulatorisch/vertrauens-
    bildend nützlich sein (Methodik, Literaturverzeichnis), steht aber gegen
    Schutz von Scoring-Logik und Prompt-Know-how. Denkbar: getrennte Ebenen —
    öffentlich dokumentierte Methodik, privater Code, Prompts ausschließlich
    serverseitig.

    **Entscheidung 29.09.2026 (Axel):** Die öffentliche Git-Historie, in der
    `ki_eic` in 47 Snapshots enthalten ist, **bleibt unverändert** (keine
    History-Umschreibung). Offen bleibt die Sichtbarkeitsfrage insgesamt (s. o.).

    *Verwandt mit: BACKLOG v2.0 zentrale Datenabrufe/Key-Leaks, №72
    (Anlass), BaFin-Voranfrage.*

74. **Historische `strategy_score`-Semantik der Optionsstrategien (neu 29.09.2026 — Nummer von Axel bestätigt)**

    **Status:** ENTWURF · nur Dokumentation und Leseregel, **nichts eingespielt**, Rollout des Fixes separat (s. Abhängigkeiten)
    **Anlass:** №72 Folgeaudit Teil 2, Befund G1: Bei den fünf Optionsstrategien war
    `strategy_score` in Decision-Snapshot/Ledger, Public Digest und
    Kandidaten-Pool-Archiv der **Composite-Score**, nicht der Ranking-Score
    (Options-Leaderboard-Zeilen trugen `sCsp`/`sAtmna`/`sCc` nicht; der Generator
    fiel still auf `candidate.score` zurück).

    **Entscheidung (Entwurf):**
    - **Zeitraum:** 16.09.2026 bis einschließlich letztem Lauf vor dem P0-Rollout.
      Beginn = Einführung der Options-Strategien im Generator (v1.4); der erste
      tatsächliche Options-Archiveintrag ist vor dem Einspielen gegen die
      Archivschlüssel zu prüfen (nicht verifiziert).
    - **CSP/Wheel, Weekly, Collar, CC:** `LEGACY_COMPOSITE`.
    - **ATMNA:** ebenfalls `LEGACY_COMPOSITE`, mit dokumentierter Sonderregel: bis
      Aggregator **5.42.3** (Leaderboard `options_atmna` seit 08.09.2026, v5.41.0)
      sortierte das Leaderboard noch über `sCsp`; ab **5.43.0** existiert der
      eigenständige `sAtmna`-Rankingpfad (Backlog #64). Eine Rekonstruktion darf
      daher nicht dieselbe Funktion rückwirkend auf alle Snapshots anwenden.
    - **Ab Rollout:** `strategy_score_basis = RANKING_SCORE` (bzw. `UNAVAILABLE`
      mit `strategy_score = null`, kein Ersatzwert).
    - **Keine Änderung bestehender Archive/Digests.** Kein Überschreiben, keine
      nachträgliche Feldergänzung in Altbeständen.
    - **Manifest als historische Leseregel** (`UIQ-Suite/docs/strategy_score_basis_manifest.json`,
      Ablageort von Axel bestätigt 29.09.2026): Trägt ein Eintrag `strategy_score_basis`, gilt es
      unverändert; fehlt es, ist die Manifest-Regel anzuwenden (Strategie +
      Eintragsdatum). Ein fehlendes Feld im Altbestand heißt **nicht**, dass der
      Datensatz verändert wird. Kein Treffer ⇒ `UNCLASSIFIED`.
    - **`RECONSTRUCTED_RANKING`:** technisch möglich, **nicht beschlossen**;
      reservierte Basis für einen späteren, getrennten Datensatz, ersetzt nie
      Ledger-Werte.
    - **Kein Options-Track-Record, keine Renditeinterpretation:** Es gibt keine
      historischen Optionsketten; auch ein rekonstruierter Score wäre ein Score,
      keine Rendite.

    **Drei getrennte Zeitreihen (Definition):**

    | Basis | Bedeutung |
    |---|---|
    | `LEGACY_COMPOSITE` | historisch gespeicherter, aber falsch benannter Composite-Score |
    | `RANKING_SCORE` | ab Fix tatsächlich verwendeter Ranking-Score |
    | `RECONSTRUCTED_RANKING` | später eventuell aus alten Snapshots rekonstruiert (getrennt) |

    **Ausdrücklich nicht Gegenstand:** Der P0-Fix bedeutet **nicht**, dass das
    CSP-/ATMNA-Ranking korrekt ist. Offen bleiben Score-Sättigung (Deckel 100),
    Gleichstandsgruppen, fehlender Tie-Breaker, EMA200-Rolle bei ATM/NA,
    Earnings-Datenlücke, ETF-/Optionsliquidität (P1/P2, eigene Entscheidungen).

    **Abhängigkeiten:**
    - **Codefreeze:** aufgehoben (Axel, 28.09.2026; am 29.09.2026 bestätigt).
      Der Rollout des Fixes (`market_aggregator.py` v5.44.1,
      `generate_public_recommendations.js` v1.26) ist damit nicht durch den Freeze
      blockiert, erfolgt aber erst **nach der Entscheidungsrunde** (Axel).
    - **Rollout-Reihenfolge:** Aggregator → neuer Snapshot (T5 grün) → Generator.
    - Abgrenzung zu №73: №73 behandelt Repo-Sichtbarkeit und Git-Historie (S5/S6),
      nicht die Score-Semantik.

    **Technische Befundnotiz (Nachweis, nicht Teil der Datenlogik):**
    - Stand 29.09.2026, 26 Snapshots (16.–29.09.): CSP-Top-20 aus
      `tickers[].scoreCsp` und CC-Top-20 aus `tickers[].scoreCc` stimmen in 26 von
      26 Fällen mit den Leaderboards überein; ATMNA-Top-20 mit der heutigen
      `score_options_atmna()` in 25 von 26 (Ausnahme: `2026-09-16_00`, Aggregator
      5.42.3, damals Ranking über `sCsp`; vor 5.43.0 stimmt `options_atmna` in den
      geprüften Snapshots ab 08.09. mit `top20(scoreCsp)` überein).
    - Verglichen wurden Top-20-Listen (Symbole, Reihenfolge), nicht jeder
      Einzelwert; die Leaderboards trugen keine Scorewerte.
    - Equity-Leaderboards: in den 26 Snapshots trugen alle Zeilen ihr
      Ranking-Feld (0 fehlend/`null`); für frühere Zeiträume nicht geprüft.
    - Die Rekonstruktionsprüfung belegt Machbarkeit, ist aber für die
      Datenintegrität (Kennzeichnung per Manifest) nicht erforderlich.

    *Verwandt mit: №72 (Folgeaudit Teil 2, Befund G1), №73 (Abgrenzung),
    TRACK_RECORD_SPEC, Grundgesetz #9 (Debug-Protokoll).*

75. **Alpha-Discovery-Framework — Forschungsauftrag (neu 30.09.2026)**

    **Status:** ENTWURF · nur Dokumentation, **Forschungs-Backlog, kein Bau** · Einspielung erst nach Review und Freigabe durch Axel
    **Anlass:** Externe Brainstorming-Sammlung zu Marketstate und Alpha-Quellen (29.09.2026),
    vom Reviewer als Forschungs-Backlog eingeordnet, nicht als Roadmap.

    **Leitregel (methodische Schutzplanke, wörtlich):**
    **Keine Zahl aus einem externen Papier wird zu einer UIQ-Schwelle, Gewichtung oder
    Score-Komponente ohne eigene Präregistrierung und Validierung.**

    **Operationalisierung der Leitregel (gilt für №75 und alle daraus folgenden Arbeiten):**
    - **Geltungsbereich:** externe Literatur, Blogs, Modell-/KI-Vorschläge und
      Brainstorming-Sammlungen sowie Parameter, Ergebnisse und Designentscheidungen
      aus H6 oder anderen Regime-Tests. Aus keiner dieser Quellen darf ein
      **Schwellenwert, eine Gewichtung, eine Feature-Auswahl, eine Score-Komponente
      oder eine Prompt-Formulierung** direkt in ein UIQ-Produktivfeld übernommen werden.
    - **Zulässig:** Quellen als Hypothesengeber. Eine Hypothese wird zu einer
      präregistrierten Testfamilie (Hypothese, Messgröße, Variantenzahl, Testfenster,
      Korrekturverfahren, Abbruchkriterium) und erst nach Validierung und
      **eigener, dokumentierter Entscheidung von Axel** zur UIQ-Regel.
    - **H6-Abgrenzung:** H6-Methodik (Isolation, Einfrieren) darf als Muster dienen;
      H6-Parameter und -Ergebnisse dürfen nicht als Vorgabe, Startwert oder
      Auswahlkriterium für №75 verwendet werden, solange H6 nicht abgeschlossen ist.
    - **Prüfstelle:** Jede Änderung mit Bezug zu №75 nennt im Commit/Review die
      Präregistrierung und die Entscheidung, auf die sie sich stützt. Fehlt beides,
      wird sie nicht eingespielt.
    - **Kennzeichnung:** Ein Wert ohne eigene Validierung trägt im Bestand die
      Herkunft `UNVERIFIED` (bzw. `INHERITED`/`CITED`, falls Quelle belegt), nie `DECISION`.

    **Grundgedanke:** Marketstate beantwortet „In welcher Umgebung befinden wir uns?“;
    ein Alpha-Layer würde fragen, welche beobachtbare Eigenschaft nach Kontrolle für
    Markt und Marketstate zusätzliche Rendite-/Risikoinformation liefert. Kein Composite
    als Ausgangspunkt.

    **Scope (Reihenfolge verbindlich):**
    1. **Bestandsaufnahme vor Neuentwicklung („Alpha Audit of Existing Assumptions“):**
       alle produktiven Equity- und Optionskriterien mit den bestehenden Herkunftstags
       `CITED / INHERITED / DECISION / UNVERIFIED` erfassen (keine neue Taxonomie).
       Grundlage sind die Inventur aus №72 (Optionen) und der Equity-Audit (folgt).
    2. **H6 als methodisches Vorbild:** Isolation, Einfrieren und Verzicht auf
       nachträgliche Erweiterung. Das Framework wird nicht in den laufenden Test
       hineingemischt. Zu Inhalt und Stand von H6 trifft dieser Eintrag keine Aussage.
    3. **Multiple-Testing-Regel:** Testfamilien und Variantenzahl werden vor der
       Auswertung festgelegt; DSR bzw. eine geeignete Korrektur ist Teil des Designs,
       nicht Nachbesserung nach einem interessanten Ergebnis.
    4. **Datenverfügbarkeit explizit:** Equity-Alpha und Options-Alpha getrennt.
       Keine Options-Alpha-Aussage, solange echte Optionsketten-Daten fehlen
       (`ki_eic` ist Modellschätzung, siehe №72).
    5. **Alpha Map ausschließlich hypothetisch:** keine Pfeile, Farben, Scores oder
       Prompt-Semantik im Produkt, solange kein OOS-Nachweis vorliegt.
    6. **Kein Composite im ersten Schritt:** ein möglicher „Alpha Evidence Score“ ist
       Ergebnis der Forschung, nicht ihr Ausgangspunkt.

    **Ausdrücklich nicht Teil dieses Eintrags:** Feldnamen, Testfamilien und
    Schwellen (werden erst nach Sichtung der Regime-Test-Dokumente festgelegt);
    Änderungen an `regime-test`; Gewichte, Schwellen, Feature-Auswahl oder Score-Komponenten;
    Options-Backtest als Strategie-Rendite.

    **Abhängigkeiten:** №72 (Equity-Audit vor Punkt 1 abschließen), №74 (Datenbasis
    der historischen Scores), Abschluss von H6.

    *Verwandt mit: №72, №74, Regime-Forschung (separates Repo).*

76. **Externe Value-/DCF-Listen: Discovery-Universum und Value × Momentum-Crossover — Forschungsauftrag (neu 03.10.2026)**

    **Status:** ENTWURF · nur Dokumentation, **Research / Vorstudie, kein Bau** · Einspielung erst nach Review und Freigabe durch Axel
    **Priorität:** nach P1 #5 (`ki_eic`) · **Produktionsstatus:** unverändert
    **Anlass:** Externe Scanner-Listen (Simply Wall St: „Valuation Pearls“, „Undervalued Stocks Based On Cash Flows“, Dividendenliste) aus einem parallelen Brainstorming wurden am 03.10.2026 gegen das UIQ-Equity-Universum (738 Ticker, Snapshot `2026-10-03_01`) gespiegelt; vom Reviewer als Forschungs-Backlog eingeordnet, nicht als Roadmap. Dach: №75.

    **Leitregel (wörtlich, erbt №75):**
    **Externe Listen dienen ausschließlich als Discovery-Universum. Ihr Urteil über „Unterbewertung“ wird nicht als UIQ-Urteil übernommen.** Externe Schwellen, Gewichte oder Rankings werden nicht ohne eigene Präregistrierung und Validierung zu UIQ-Komponenten.

    **Bisherige Befunde (Vorprüfung 03.10.2026, nicht als vollständige Stichprobe zu lesen):**
    - Die maschinell eingelesene Schnittmenge mit den 738 Tickern ist klein: Valuation Pearls 2 Treffer (ACAD, RIO), DCF-/Cashflow-Liste 19 Treffer. Eingelesen werden konnten nur 144 von 235 bzw. 250 von 451 Zeilen (Ursache offen); die Overlaps sind daher **Untergrenzen**. Die Listen sind damit **kein Filter des bestehenden Universums, sondern überwiegend eine externe Universumserweiterung**.
    - Von den 19 DCF-Treffern haben nur NVDA, SU und SHEL `sMinervini ≥ 94`; ADSK, ORCL, GD, PAYX und TXT haben `sMinervini = 0` (RS 12–33).
    - Earnings-Daten der 19 Treffer: 10 `NOT_QUERIED`, 4 `STALE_PAST`, 5 `KNOWN_FUTURE` (Bezug: D16, 200er-Abfragegrenze).
    - Die Bedeutung der Spalte **„Valuation“** ist in den drei Tabellen nicht geklärt (P/E oder DCF-Unterbewertung); ein Stichprobenvergleich (NVDA: Liste 29,3 gegen `peForward` 14,9 im Snapshot) löst das nicht auf. Eine Übernahme als P/E oder DCF-Unterbewertung ist unzulässig, bis die Definition der Quelle geklärt ist.
    - Duplikate in den Ausgangslisten (OPHC, 3611, AUB) sind vor jeder Auswertung zu bereinigen.
    - Beobachtung zu bestehenden Strategien (ohne Bewertung, ungeprüft gegen die Score-Logik): Im Digest 03.10.2026 führt `dividend` Rang 1 mit TER (FCF-Rendite 0,62 %), `value` Rang 1 mit NVDA (KBV 24,67, FCF-Rendite 0,74 %). Einordnung gehört in Phase C.

    **Untersuchungsfragen:**
    1. Welche Spalten und Kennzahlen liefern die externen Listen tatsächlich, und welche Definition hat `Valuation` je Quelle?
    2. Welche Titel sind nach Bereinigung tatsächlich im UIQ-Universum?
    3. Welche Crossover entstehen zwischen Value-/FCF-/DCF-Merkmalen und UIQ-Momentum-/SEPA-Merkmalen?
    4. Wie häufig entsteht ein Zustand `VALUE_TRAP_RISK` (konzeptioneller Zustand, **keine** Score-Komponente)?
    5. Welche Rolle spielen Handelbarkeit, Datenqualität und Earnings-Datenverfügbarkeit?
    6. Wie unterscheiden sich die externen Listen von den bestehenden UIQ-Strategien Value und Dividend?

    **Drei Verwendungsarten (Trennung verbindlich):**
    - **A — Beobachten:** Ausgewählte Kandidaten über den bestehenden Listen-Import (`importListCSV`, `leWLImportToActive` im Scanner) manuell ansehen. Keine Erweiterung des Produktionsuniversums. Zu beachten (laut Code, nicht jeder Pfad geprüft): importierte Titel laufen im Live-Scan, nicht im Snapshot; D18/D19 gelten, Bewertungen daher nur außerhalb des US-Fensters oder im Tageschart; kein `earnings_state`, kein Digest-Ranking, kein Track-Record; bei Nicht-US-Titeln ist eine eindeutige Börsen-/Yahoo-Symbolzuordnung nötig (Zuordnung durch `getExchange()` ungeprüft). A dient der Exploration und ersetzt keine Studie.
    - **B — Einmalige Research-Auswertung:** Ein separates Offline-Skript (z. B. in `uiq-devtools`) wertet eine datiert archivierte Kandidatenliste gegen historische Tagesdaten aus; Ticker normalisiert, Datenqualität und Fehler gezählt, Ergebnisse außerhalb des Produktionspfads. Verändert weder Aggregator, Worker, KV, Digest noch das öffentliche Universum.
    - **C — Reproduzierbarer Research-Run im separaten Research-Repository (nur Option, kein Beschluss):** Der Run läuft **nicht** in der UIQ-Infrastruktur, sondern im eigenständigen privaten Repository `uiq-research` (siehe „Architekturvorschlag“). Ausdrücklich **kein zweiter Produktions-Aggregator und kein „Aggregator light“.** Zweck: reproduzierbare, datierte Snapshots für **vorab definierte** Research-Fragen, insbesondere zur Forward-Analyse von Value × Momentum. Grundprinzip: **nur Daten speichern, die nicht zuverlässig rekonstruierbar sind** (datierte Listenmitgliedschaft, Quelle und Abrufdatum, Ticker-/Börsen-Zuordnung, Fundamentaldaten-Schnappschüsse mit Datenstand, Datenqualitätsstatus, Fehler/unauflösbare Titel); Kurs- und daraus ableitbare Momentumkennzahlen werden aus reproduzierbarer Historie neu gerechnet. Der Run erzeugt **keine** UIQ-Scores, Composite Scores, Rankings, Signale, Position Sizing, Produktionsschwellen oder öffentlichen Digest-Felder. Jeder Snapshot trägt die Version des Research-Skripts. **Metrikdefinitionen:** Eine Research-Metrik darf bewusst anders berechnet werden als in UIQ, sofern das dokumentiert ist; erst wenn beide Definitionen identisch sein sollen, ist ein dokumentierter Referenzvergleich nötig. Die Produktionsimplementierung gilt nicht automatisch als „Wahrheit“ des Research-Projekts. **Nicht-US-Titel:** Mapping `Research-Ticker → Börse → Datenanbieter-Symbol`; Zustände `resolved` / `unresolved` / `ambiguous` / `stale` / `errors` werden gezählt, nicht stillschweigend ausgeschlossen.

    **Architekturentscheidung (Axel + Review, 03.10.2026):** Research erfolgt außerhalb von UIQ in einem eigenständigen privaten Repository `uiq-research` (maximale Isolation, Einbahnstraße). **Einschränkung: Es wird noch kein `uiq-research`-Repository angelegt und keine technische Umsetzung begonnen.** Reihenfolge: P1 #5 → №76 Phase A/B → Ergebnis der Vorstudie → ggf. Aktivierung von Option C. №76 bleibt zunächst eine Research-Frage, kein Entwicklungsprojekt.

    **Architekturgrundlagen (Review 03.10.2026):**
    - **Governance:** Research darf UIQ beobachten und Ergebnisse liefern; UIQ konsumiert Research **nie automatisch**. Einbahnstraße: *externe Daten → Research → Befund → menschliche Entscheidung → ggf. später UIQ*; niemals *Research → UIQ-KV / Aggregator / Digest / UI*.
    - **Maximale Isolation:** kein gemeinsamer Laufzeitpfad mit UIQ; keine Imports, die Produktionscode des Aggregators ausführen; keine Schreibrechte auf `uiq-archive`, KV oder Worker; keine Research-Daten im UIQ-Digest oder UI. Eine Übernahme von Ergebnissen in UIQ ist ausschließlich über einen dokumentierten Befund und eine nachgelagerte, explizite Entscheidung möglich (№75).
    - **Zielstruktur (Skizze, nicht festgelegt):** `uiq-research/` mit `README.md`, `GOVERNANCE.md`, `projects/076-value-momentum/` (`preregistration/`, `input/`, `scripts/`, `snapshots/`, `results/`, `findings.md`), `schemas/`, `mappings/`, `docs/`. `regime-test` wird nicht mitbenutzt (H6 bleibt eingefroren, №75).
    - **Keine Plattform auf Vorrat:** Stufe 1: einfaches privates Repo mit №76 als erstem Projekt. Stufe 2: zweites unabhängiges Projekt; erst dann prüfen, welche Infrastruktur tatsächlich wiederverwendet wird. Stufe 3: erst danach gemeinsame Komponenten abstrahieren. Das Repo wird erst angelegt, wenn die Vorstudie (Phase A/B) Bedarf zeigt und Option C aktiviert wird.

    **Methodik (Reihenfolge verbindlich):**
    - **Phase A — Datenhygiene:** Originallisten unverändert und datiert archivieren (Quelle, Abrufdatum, Spaltensemantik); Duplikate und nicht eindeutig identifizierbare Titel markieren; unvollständigen Import nicht als vollständige Stichprobe behandeln.
    - **Phase B — deskriptive Crossover-Analyse:** Join gegen den Snapshot; Overlap und Coverage dokumentieren; Value-/FCF-Merkmale nur deskriptiv mit `sMinervini`, RS, Earnings-Daten und Handelbarkeitsmerkmalen kreuzen; `VALUE_TRAP_RISK` nur als Zustandshypothese prüfen.
    - **Phase C — Einordnung bestehender Strategien:** `value` und `dividend` gegen die Equity-Inventur (`AUDIT-72-EQUITY-INVENTUR-2026-09-30.md`) einordnen; prüfen, ob die externe Discovery nur Vorhandenes dupliziert oder eine neue Informationsdimension liefert.
    - **Entscheidung über Option C** erst nach Phase A–C.
    - **Phase D — Präregistrierung** (nur danach): Hypothese, eindeutige Datenquellen, Filterdefinitionen, Haltedauer, Benchmark, Kostenannahmen, Ausschlussregeln, Umgang mit fehlenden/stale Earnings-Daten, Metriken, Forward-Tracking im Shadow-Modus.

    **Validierungsprinzip:** Die heutigen Listen sind **nicht point-in-time**; eine rückwirkende Performanceauswertung enthielte Selektions- und Look-ahead-Bias. Ein belastbarer Test ist erst nach Präregistrierung durch Forward-Tracking im Shadow-Modus möglich.

    **Quellen und Rechte:** Es werden Quelle und Abrufdatum dokumentiert. Eine dauerhafte Speicherung kompletter externer Tabellen oder deren Dateninhalte erfolgt erst nach separater Prüfung der zulässigen Nutzung (von Claude nicht geprüft). Aussagen zur Handelbarkeit bei CapTrader/IBKR, Quellensteuer und Währung bedürfen separater Verifikation.

    **Abbruchregel:** Option C wird nur umgesetzt, wenn die deskriptive Vorstudie zeigt, dass das externe Universum eine eigenständige, reproduzierbar untersuchbare Informationsdimension liefert, die nicht bereits durch die bestehenden UIQ-Value-/Dividend-/Momentum-Strategien abgedeckt ist. Der Run kann jederzeit eingestellt, das Repository archiviert werden, ohne einen Produktionspfad zu verändern.

    **Ausdrücklich nicht Teil dieses Eintrags:** Änderung von Produktionsscores, neue Gewichte oder Schwellen, Backtest auf Basis heutiger Listen als historisches Signal, Übernahme externer Rankings, Änderung der bestehenden Value-/Dividend-Strategien, Erweiterung des 738er-Produktionsuniversums, Aussage zur Handelsfähigkeit bei CapTrader ohne Verifikation.

    **Reihenfolge:** P1 #5 → №76 Phase A–C → Entscheidung über Option C und über die Anlage von `uiq-research` → ggf. Phase D → ggf. Research-Run → erst danach Forward-Tracking.

    **Abhängigkeiten:** №75 (Dach), P1 #5, №72 (Equity-Inventur), D16 (200er-Abfragegrenze, Earnings-Abdeckung), D18/D19 (Live-Scan, nur für Verwendung A).

    *Verwandt mit: №72, №75, Befundregister (Nachträge 01.10. und 03.10.2026).*

77. **Track-Record-Audit 24.11.2026: Folgepunkte (Datenintegrität, Market State, Evidenz) (neu 25.11.2026)**

    **Status:** Backlog. Freeze unverändert; keine Umsetzung vor ausdrücklicher Freigabe. Quelle: `docs/AUDIT-TRACKRECORD-STRESS-2026-11-24.md` (v2, SHA-256-Präfix `f9060d33cbb8cd98`), externe Abnahme 24.11.2026. Priorisierung nach externem Review: zuerst, was die nächste belastbare Auswertung verhindert oder eine irreführende Aussage ermöglicht.

    | Prio | Punkt | Bereich | Inhalt | Art |
    |---|---|---|---|---|
    | P0 | B2 | Datenintegrität | `dataAsOf` je Snapshot und je Ticker in `tr:snap` protokollieren; Umsetzungsverzug und Kontamination sonst nicht trennbar | Code (Schema-Version) |
    | P0 | B1 | Datenintegrität | tatsächlich angewandte Gates je Strategie × Tag in `tr:snap` protokollieren, einschließlich aller MCM-Faktoren (Herabstufungen) — nicht nur die berechnete Basis-Gate-Tabelle; Abnahmekriterium. Dringlich: Jeder Tag ohne Protokoll ist unwiederbringlich verloren, weil die Tages-Keys überschrieben werden | Code (Schema-Version) |
    | P0 | B4 | Evidenz | Options-Track-Record als „Basiswert-Referenz, keine Options-P&L“ kennzeichnen, bis Phase D der Track-Record-Spec umgesetzt ist (`TRACK_RECORD_SPEC.md` §8: Options-Track-Record mit Strike-Metrik; Termin offen) | nur Kennzeichnung, keine Logikänderung |
    | P1 | B3a | Evidenz | identische Options-Ranglisten (alle drei Ranglisten Weekly, Collar und CSP an 44/44 gemeinsamen Tagen identisch): Ursache geklärt — `options_weekly` und `options_collar` sind Top 20 nach `sCsp` wie `options_csp` (Nachtrag №64, Messregel M5). Dokumentieren und bei jeder Performanceauswertung als **eine** Evidenzquelle behandeln | Dokumentation, Auswertungsregel |
    | P1 | B3b | Evidenz | offene Fachfrage: Ist `sCsp` die geeignete Bewertungsfunktion für die Collar-Auswahl? Identische Kandidatenliste belegt weder Fehlimplementierung noch sinnvolle Bewertung | Fachfrage, lesend |
    | P1 | B7 | Evidenz | Mindestumfang nach unabhängigen Tagen bzw. Perioden statt nach Empfehlungen; Spec-Änderung mit Schema-Version und Changelog | Spec |
    | P1 | B5 | Market State | Semantik dokumentieren: POST_PANIC_REVERSION ist ein Verhältnisband (0,98–1,05), kein nachgewiesener Post-Panik-Zustand; PANIC-Zustand und MCM-HMM nicht aktiv (`hmm_state` leer in 233/233 Snapshots) | Dokumentation |
    | P2 | B6 | Market State | Mindestdauer/Hysterese als präregistrierte Hypothese in `regime-test` (9 Wechsel in 25 Handelstagen) | Forschung |
    | P2 | B8 | Evidenz | Gate-Tabelle BULL_QUIET (Sperre Mean Reversion/Fading Short) erst nach Runde 2 als Hypothese weiterverfolgen | Forschung |

    **Reihenfolge in P0:** B2 und B1 gemeinsam spezifizieren, getrennt implementieren, getrennte Felder (Datenbasis ≠ Freigabeentscheidung). B4 ist sofort möglich, sobald der Freeze Kennzeichnungen zulässt.

    **Runde 2:** präregistriert in `PRAEREG-TR-RUNDE2-GATES-2026-11-24.md` (dokumentierte Basis-Gate-Auswahl gegen Zufallsauswahl, geschichtet nach Tag und Richtung, Einheit Strategie × Tag). Eine spätere Umsetzung von B1 erweitert die konfirmatorische Auswertung nicht rückwirkend um tatsächliche MCM-Gates; diese sind allenfalls Gegenstand einer getrennt ausgewiesenen Auswertung ab vollständiger Protokollierung. B8 darf nicht zur Erklärung oder Veränderung der Runde-2-Ergebnisse herangezogen werden. Primäre Ergebnisse frühestens Februar 2027 — nicht verfügbar für den Go/No-Go-Termin Dezember 2026.

    *Verwandt mit: №64 (Nachtrag Optionsbewertung, Messregel M5), №72; Präregistrierung Runde 2 in `regime-test` (Commit `d9c382d`).*

79. **UIQ Options Decision Engine – Evidenzprüfung (neu 01.12.2026)**

    **Status:** PARKED · nur Dokumentation · **keine Implementierung, keine Änderung der Produktionslogik** · Aktivierung erst nach abgeschlossener und ausgewerteter Runde 2 und gesonderter Freigabe durch Axel
    **Anlass:** Reviewer-Einschätzung zur Weiterentwicklung von UIQ vom Market-State-System zu einem persönlichen Decision Support System (01.12.2026). Axels Entscheidung vom selben Tag: **erst den Nutzen der Regimeklassifikation nachweisen, dann darauf aufbauende Optionslogik entwickeln** (Leitlinie „Beweisbarkeit vor neuen Features“, 24.09.2026).

    **Dieser Eintrag ist keine bestätigte strategische Erweiterung.** Er hält nur fest, welche Annahme vor jedem Bau geprüft werden muss.

    | Punkt | Festlegung |
    |---|---|
    | Ziel | Prüfen, ob CSP- und Covered-Call-Strategien in bestimmten UIQ-Regimen einen risikoadjustierten Vorteil gegenüber Buy & Hold bzw. Cash bieten |
    | Referenzen | Cboe S&P 500 PutWrite Index (PUT) und Cboe S&P 500 BuyWrite Index (BXM) |
    | Vergleich | Buy & Hold (S&P 500 Total Return) und Cash (T-Bill) |
    | Regimezuordnung | `classify_regime_v2()` unverändert, vorab festgelegt |
    | Evidenzgrundlage | Präregistrierungsentwurf **H20** in `regime-test` (`docs/preregistration/H20_optionsstudie_cboe_ENTWURF.md`, Branch `h20-optionsstudie-cboe-entwurf`, Rev. H20.1), geparkt |
    | Voraussetzung | Runde 2 abgeschlossen und ausgewertet (primäre h7/60-Auswertung frühestens um den 19.02.2027; der Termin um den 06.01.2027 betrifft nur die deskriptive h7/30-Auswertung) |
    | Spätere Umsetzung | nur bei positivem Ergebnis von H20 im Sinne der dortigen Definition (siehe unten), ausschließlich im separaten Options-Modul (Entscheidung 24.08.2026), ausschließlich EIC; keine Orderempfehlung, keine automatische Ausführung; nachvollziehbare Entscheidungsunterstützung mit Datenqualitätskontrolle und dokumentierten Ausschlussgründen |
    | Public-Modus | ausgeschlossen (Nähe zur Anlageberatung; BaFin-Voranfrage offen) |

    **Was als „positives Ergebnis von H20“ gilt:** ausschließlich das Kriterium in H20 Abschnitt 3.3 – ein **risikoadjustierter** Vorteil (Sharpe-Differenz innerhalb eines Regimes, Holm-korrigiert über alle geplanten Vergleiche), der zugleich eine vorab festgelegte **wirtschaftliche Mindestgröße** erreicht, einen **Kostenabschlag** übersteht, nicht durch schlechteres Extremrisiko erkauft ist und im Vorzeichen robust bleibt. **Ein statistisch signifikanter Regimeeffekt allein (Ebene 1 von H20) ist kein Nachweis eines wirtschaftlichen Vorteils** und berechtigt nicht zur Umsetzung. Auch ein positives Ergebnis gilt nur auf Indexebene; jede darauf aufbauende Logik braucht eine eigene Präregistrierung. **Solange die wirtschaftlichen Erfolgskriterien von H20 (Mindestgröße, Kostenabschlag) nicht mit dem Freeze von H20 verbindlich festgelegt sind, gilt „positives Ergebnis von H20“ nicht als erfüllbare Aktivierungsvoraussetzung; №79 bleibt bis dahin in jedem Fall PARKED.** Regimeabhängigkeit und wirtschaftlicher Nutzen sind zwei getrennte Nachweise; ein signifikanter Interaktionstest ist kein Erfolgskriterium für eine Options Decision Engine.

    **Methodische Grenzen (verbindlich für jede spätere Interpretation):**
    - PUT und BXM sind systematische Indexstrategien mit eigenen Regeln, **keine** Nachbildung von UIQ-Strategien (`csp_wheel`, `atmna`, `cc`, `collar`, `weekly_income`) oder Axels Trades. Kapitalbindung, Cash-Verzinsung, Drawdowns, Volatilität und Transaktionskosten müssen vergleichbar behandelt werden.
    - Long Calls sind nicht Gegenstand der Vorprüfung (andere Risikostruktur, bräuchten Optionshistorien).
    - **Keine Vermischung mit Runde 2:** Die Optionsstudie beeinflusst weder Stichprobe noch Hypothesen noch Auswertung von Runde 2; ihr Evaluationsfenster endet vor dem Stichprobenbeginn von Runde 2 (09.11.2026).

    | Arbeit | Status |
    |---|---|
    | Runde 2 Track Record | laufend, unverändert |
    | Optionsstudie Cboe (H20) | geparkt |
    | Präregistrierungsentwurf | Vorbereitung erlaubt |
    | Konfirmatorische Auswertung | nicht freigegeben |
    | Options Decision Engine | nicht freigegeben |
    | Produktionsänderungen | keine |

    **Bereits vorhanden (Ist-Stand, nicht Teil dieses Eintrags):** fünf Optionsstrategien mit Coaching-Kette und regimeabhängiger Ampel, IVP-Integration, EIC-Schritt 7 (Strike/DTE ohne Live-Optionsketten).

    *Verwandt mit: №34 (Regime-Gate-Backtest nicht bestanden), №64, №75 (Leitregel: keine externe Zahl ohne eigene Präregistrierung), №77 (B4 Options-Track-Record, B5 Semantik POST_PANIC_REVERSION); Entscheidung Options-Modul 24.08.2026; Ontologie STYLE/SETUP/VEHICLE.*

80. **Alpha Desk „Beste Chancen“ – Prüfauftrag Kandidatenauswahl (neu 01.12.2026)**

    **Status:** PRÜFAUFTRAG · nur Dokumentation · **keine Implementierung** · Umsetzung in `index.html` (`axel-scanner`) nur als separater Auftrag mit gezieltem Schreibzugriff, nach Review dieses Eintrags und ausdrücklicher Freigabe durch Axel; Merge/Deployment erst danach
    **Anlass:** KI-Ausgabe „🎯 Beste Chancen — Top-5 über alle Strategien“ (Alpha Desk) vom 01.12.2026 bei Regime POST_PANIC_REVERSION und Strategie-Ampel „nur Mean Reversion grün“: Sie präsentierte fünf Momentum-Titel (alle Composite 100/A+) und erklärte einen davon zum „stärksten Mean-Reversion-Kandidaten“, obwohl dessen eigener MR-Score 0 betrug; Optionsaussagen stützten sich auf HVP statt auf vorhandene IVP-Daten. Reviewer-Analyse und Code-Prüfung am selben Tag.

    **Ursache (belegt, ausgelieferter Stand v516 = `axel-scanner` `main` `d3391e6`, von Axel im Browser bestätigt; Snapshot `uiq-archive` `data/snapshots/2026-12-01_04.json.gz`):**
    1. `runBestOpportunityKI()` sortiert alle Zeilen aller 15 Leaderboards nach `t.score || t.compositeScore`. Das Feld `score` der Leaderboard-Zeilen ist der technische **Composite-Score** des Titels (`calc_composite_score()`), nicht der Strategie-Score des Leaderboards. Mean-Reversion-Kandidaten haben strukturell einen niedrigen Composite-Score und erscheinen daher kaum.
    2. Der Composite-Score ist bei 100 gekappt (Rohwert bis 125). Am 01.12. standen 60 Leaderboard-Zeilen bei 100; die stabile Sortierung löst Gleichstände nach der Leaderboard-Reihenfolge auf (`long_minervini` zuerst).
    3. Die berechneten Strategie-Gates werden bei der Auswahl nicht berücksichtigt.
    4. Prompt über die alte Familie `getKiSystemPrompt()` statt `KoPrompts.get()` (ohne 9-Punkte-Guardrails); HVP wird übergeben, `ivpPercentile` nicht; der Prompt erzwingt die Wahl eines „stärksten Kandidaten“; unbekanntes Leaderboard fällt still auf `'momentum'` zurück (Fehlerklasse wie in `runAlphaLbKI()`, behoben 06.09.2026).

    **Anforderungen:**

    | Nr. | Änderung | Absicherung |
    |---|---|---|
    | A1 | Rangfolge je Strategie nach deren **Strategie-Score** | Score-Semantik und Wertebereich je Strategie vorab dokumentiert |
    | A2 | **Keine gemeinsame Top-5** über Strategien ohne dokumentierte Vergleichslogik | Darstellung **getrennt je freigegebener Strategie** |
    | A3 | Nur Strategien mit **grünem Gate** gelten als freigegeben | „Grün“ bedeutet ausschließlich, dass diese Funktion die Strategie berücksichtigen darf (**Auswahlberechtigung**) – weder Kaufwürdigkeit eines einzelnen Titels noch Freigabe eines persönlichen Trades. Bedeutung von Gelb wird gesondert definiert; bis dahin gesperrt |
    | A4 | **Mindestschwellen** je Strategie | Bestehende Schwelle aus dem Code dokumentieren (Ausgangspunkt: Schwellen der Master-Shortlist in `build_leaderboards()`); existiert keine belastbare Schwelle, wird sie **nicht** für diesen Auftrag neu optimiert – die Strategie liefert bis zur Klärung keine qualifizierten Kandidaten. Schwelle und Strategie-Score müssen **dieselbe dokumentierte Skala** verwenden; eine Master-Shortlist-Schwelle wird nicht ungeprüft übernommen. Ist-Stand (`ko-aggregator` `market_aggregator.py`, Z. 6078–6105): Die Schwellen gelten dort für die unveränderten Strategie-Felder `sMrLong` (≥ 45), `bestShort` (≥ 55), `sMinervini` (≥ 75), `sSwing` (≥ 70) und `sFading` (≥ 70), nicht für den regimegewichteten `masterScore`; die `elif`-Verkettung ist Teil der Shortlist-Logik und wird nicht übernommen. Für die übrigen Leaderboards ist dort keine Schwelle festgelegt |
    | A5 | Zustand **`NO_QUALIFIED_OPPORTUNITY`** als reguläres Ergebnis | Keine Ersatzempfehlung, keine erzwungene Auswahl eines „stärksten Kandidaten“ |
    | A6 | Prompt über `KoPrompts.get()` mit Guardrails | IVP und HVP getrennt benannt; Aussagen zu Optionsprämien nur auf IVP-Basis |
    | A7 | **Unterscheidbare Fehlerzustände** statt Fallback | Fehlende Strategie-ID, unbekannte Strategie-ID, fehlender Strategie-Score und fehlende Gate-Information ergeben je einen eigenen, sichtbaren Fehlerzustand; ein fehlender Score (nicht vorhanden/`null`) ist von einem gültigen Score 0 unterscheidbar; nie leere Liste, nie Momentum-Fallback |
    | A8 | Konsistente Übergabe | Kandidat, Strategie-ID, Strategie-Score und Gate werden gemeinsam übergeben und gemeinsam ausgegeben |
    | A9 | **Deterministische Kandidatenauswahl vor dem KI-Aufruf** | Die vollständige Auswahl erfolgt vor dem KI-Aufruf deterministisch im Code: Strategiezuordnung und Gate-Prüfung, Mindestschwellen und Rangfolge, Begrenzung auf die vorgesehene Kandidatenzahl, definierte und reproduzierbare Gleichstandsauflösung. Kandidatenmenge und Reihenfolge sind für den KI-Aufruf verbindlich: Die KI darf keine Kandidaten hinzufügen, entfernen, ersetzen oder umsortieren und keine Strategie-, Score- oder Gate-Zuordnung verändern; sie erläutert nur die festgelegte Auswahl. Ist kein Kandidat qualifiziert, bleibt `NO_QUALIFIED_OPPORTUNITY` das Ergebnis; keine Ersatzempfehlung durch die KI |

    **Abnahmetests (vor Merge):**
    - Snapshot 01.12.2026: Für die grüne Strategie Mean Reversion erscheinen die Spitzenkandidaten des MR-Leaderboards; es erscheint **kein** Titel aus einem nicht grünen Leaderboard.
    - Jeder angezeigte Kandidat stammt nachweislich aus dem Leaderboard seiner angezeigten Strategie, und deren Gate ist grün (automatisch geprüft, nicht stichprobenartig).
    - Künstlicher Fall ohne Kandidaten über der Mindestschwelle → `NO_QUALIFIED_OPPORTUNITY`.
    - Künstliche Fälle für A7 (fehlende Strategie-ID, unbekannte Strategie-ID, fehlender Score, gültiger Score 0, fehlendes Gate) → je der eigene Fehlerzustand bzw. bei Score 0 regulärer Wert.
    - A9: Die im Code festgelegte Kandidatenmenge und Reihenfolge stimmen mit der angezeigten Ausgabe überein; mehrere KI-Läufe mit identischen Eingabedaten verändern die Auswahl nicht.

    **Nicht Teil dieses Auftrags (Runde 2 läuft):** Scoring (inkl. Deckelung von Composite- und MR-Score), Gates, Master-Shortlist im Aggregator, die Regime-Zuordnung über Teilstrings in `build_leaderboards()` („PANIC“ trifft auch POST_PANIC_REVERSION), Track Record und historische Opportunity-Daten. Diese Befunde werden als eigene Folgepunkte nach Runde 2 behandelt.

    | Schritt | Berechtigung |
    |---|---|
    | №80 als Dokumentation auf Prüf-Branch | erteilt (01.12.2026) |
    | №80 unabhängig reviewen | danach |
    | `index.html` in `axel-scanner` ändern | separater Auftrag, gezielter Schreibzugriff |
    | Merge bzw. Deployment | erst nach Review und ausdrücklicher Freigabe |

    *Verwandt mit: №72 (Score-Sättigung), №77 (B5 Semantik POST_PANIC_REVERSION), Single-Source-of-Truth-Umbau `runAlphaLbKI()` (06.09.2026), IVP-Integration (07.09.2026), Leitlinie „Beweisbarkeit vor neuen Features“ (24.09.2026).*

81. **Strategie-Ausgaben: Gate-Kontext und Belegpflicht (neu 01.12.2026)**

    **Status:** PRÜFAUFTRAG · nur Dokumentation · **keine Implementierung** · eigener Branch, eigener Diff, eigene Abnahme · Prompt- und Textänderungen (`ko-prompts.js` in `ko-modules`, ggf. `index.html` in `axel-scanner`) nur als separater Implementierungsauftrag nach Review dieses Eintrags und ausdrücklicher Freigabe durch Axel; Merge/Deployment erst danach
    **Abgrenzung zu №80:** №80 regelt, **wer ausgewählt werden darf** (Auswahl- und Freigabelogik von „Beste Chancen“). №81 regelt, **was die KI über einen ausgewählten Titel behaupten darf** (inhaltliche Korrektheit und Belegbarkeit der Strategie-Ausgaben). Beide hängen zusammen, haben aber unterschiedliche Prüfgegenstände und Abnahmekriterien. №81 baut auf dem geprüften Stand von №80 auf, nicht auf einem parallelen Zweig (Merge-Reihenfolge №79 → №80 → №81).
    **Anlass:** Öffentliche KI-Ausgabe „Momentum/SEPA-Setups“ (`long_minervini`, Top-15) vom 01.12.2026; Reviewer-Analyse und Code-Prüfung am selben Tag. Prüfgrundlage: ausgelieferter Prompt `ko-modules@e82508a/ko-prompts.js` (von `index.html` v516 geladen), `calc_vcp()` in `ko-aggregator/market_aggregator.py`, Snapshot `uiq-archive` `data/snapshots/2026-12-01_04.json.gz`.

    **Befunde (belegt):**
    1. **Gate-Kontext fehlt.** Die Ausgabe nennt den Markov-2.0-Filter (SHORT_OK, Indexebene) korrekt, erhält aber den Gate-Status der Strategie selbst nicht. In `ko-prompts.js` wird eine Strategie-Ampel nur im Morning-Briefing-Prompt verlangt (Z. 3287 ff.); die Strategie-Prompts bekommen keinen Gate-Status. Ein SEPA-Score von 100 steht damit ohne Freigabeebene im Text.
    2. **„Bestätigte VCP-Muster“ ohne Volumenbeleg.** `calc_vcp()` (Z. 2167 ff.) erkennt ein VCP allein über Preisverengung und Trend. `vcpVolContraction` (Volumen der letzten Kontraktion zum 20-Tage-Schnitt; im Code < 0,6 = „stark getrocknet“) wird berechnet, ist aber keine Bedingung. Bei den drei genannten Titeln lag der Wert zwischen 0,94 und 1,19, also ohne Austrocknen des Volumens.
    3. **„Ausbruchsvolumen“ ohne Ausbruch.** `vcpBreakoutVol` ist das Volumenverhältnis des letzten Tages. UIQ berechnet weder einen Pivot noch ein Ausbruchsereignis. Der Kasten „Strategieprinzip“ (`principleText`, Z. 5965) definiert den Einstieg aber über den Pivot „mit ansteigendem Volumen“ und verlangt ein Akkumulationsmuster. Der Kasten setzt also Kriterien, die UIQ nicht prüft, und die Ausgabe bestätigt sie scheinbar mit Feldern, die etwas anderes messen; ein ausgewiesener rückläufiger OBV wurde nicht als Widerspruch zum Akkumulationskriterium benannt.
    4. **52W-Hoch und EMA50 vermischt.** Der Trade-off-Abschnitt verknüpft den Abstand zum 52-Wochen-Hoch mit einem „Rücksetzer zum EMA50“ (Anknüpfung an „idealerweise beim ersten Rücksetzer zum EMA50“ in `principleText`); der zweite Satz des Abschnitts ist ohne Aussage. Die EMA50-Abstände (+4,6 % bis +7,3 %) lagen vor und wurden nicht verwendet.
    5. **Kennzahlen ohne öffentlich nachvollziehbare Quelle.** Die Zahlen zu Stop-Loss, realisiertem Durchschnittsverlust und -gewinn, Chance-Risiko-Verhältnis und Trefferquote sind fester Text in `principleText` und werden öffentlich mit „(Minervini)“ ausgegeben. Werk und Fundstelle stehen nur im internen Code-Kommentar (Z. 5956). Die Namensnennung ersetzt den Beleg nicht.
    6. **Rangfolge bei Gleichstand (Ergänzung zur Prüfung im Review).** Die Ausgabe nennt die drei Titel in Abschnitt 3 und 9 in unterschiedlicher Reihenfolge und spricht in Abschnitt 3 und 7 von „höchstem Strategy Fit“ bzw. „höchster Übereinstimmung“, obwohl weitere Titel denselben gedeckelten SEPA-Score 100 hatten. `principleText` enthält bereits die Regel, gleichauf liegende Titel als „Top-Kohorte“ zu bezeichnen; sie wird nur teilweise eingehalten. Ursache der Sättigung selbst: siehe №72/№80, nicht Gegenstand dieses Eintrags.
    7. **Score-Ebenen vermischt (Ergänzung zur Prüfung im Review).** „Grade A+“ (Composite-Score, rein technisch) und „SEPA 100“ (Strategie-Score) werden nebeneinander als gleichartige Belege angeführt.

    **Korrekt dargestellt:** Regime-Kontext (SIDE, Stickiness unter 50 % als instabil, Markov-σ an der Schwelle, SHORT_OK als Indexfilter) und die Überdehnung eines Titels (RSI, Overheat-Score, Bollinger-Position).

    **Arbeitspakete:**

    | Nr. | Prüfgegenstand | Abnahmekriterium |
    |---|---|---|
    | P1 | Gate-Kontext | Strategie-Gate und Markov-Filter werden dem Prompt explizit übergeben und getrennt dargestellt. Drei Ebenen werden eindeutig benannt: **Markov-2.0-Filter** (Indexebene, z. B. SHORT_OK), **Strategie-Gate** (Freigabestatus der jeweiligen Strategie), **Strategie-Score** (z. B. SEPA-Score: technische Eignung des Einzeltitels). Gate-Status und Kandidaten stammen aus derselben Datenbasis (demselben Snapshot); ein abweichender Stand wird als Fehlerzustand ausgewiesen, nicht kombiniert |
    | P2 | VCP | Sprachliche Beleggrenze, keine Änderung an Scoring oder `calc_vcp()`: (a) **von UIQ erkannte Preisverengung** – durch die vorhandene Berechnung belegbar und so zu benennen; (b) **Volumen-Austrocknung** – getrennt auszuweisen und nur anhand der Daten (`vcpVolContraction`) zu beurteilen; (c) **bestätigtes klassisches VCP** – darf nicht allein aus dem UIQ-Preisverengungssignal abgeleitet werden |
    | P3 | Ausbruch/Pivot | Kein bestätigter Ausbruch ohne berechneten Pivot und nachgewiesenes Ausbruchsereignis; Kriterien im Kasten „Strategieprinzip“, die UIQ nicht berechnet, werden als nicht geprüft gekennzeichnet |
    | P4 | 52W / EMA50 | Keine Gleichsetzung der beiden Größen; explizite Guardrail für Abstand zum Hoch, EMA50 und Pivot |
    | P5 | Quellen und Kennzahlen | Aussagen zu Stop-Loss, Rendite und Chance-Risiko-Verhältnis verweisen auf eine öffentlich nachvollziehbare Quelle (Werk, Fundstelle) oder werden als nicht öffentlich belegt gekennzeichnet |
    | P6 | Gleichstand und Score-Ebenen (zur Entscheidung im Review) | Bei gleichem Strategie-Score keine Rangfolge und kein „höchster Fit“, durchgängig „Top-Kohorte“; Composite- und Strategie-Score getrennt benannt |

    **Schutzregeln:**
    - **Keine Scheingenauigkeit:** Fehlende Daten dürfen nicht durch sprachlich überzeugende Aussagen ersetzt werden.
    - **Keine nachträgliche Umdeutung:** Ein hoher SEPA-Score darf nicht als Strategie-Freigabe oder konkrete Einstiegsempfehlung erscheinen.
    - **Keine stillschweigende Erweiterung:** Literaturverzeichnis und Quellenfreigabe sind eigene Voraussetzungen. Solange das öffentliche Verzeichnis fehlt, darf ein interner Code-Kommentar nicht als öffentliche Quellenangabe ausgegeben werden.

    **Abnahme (vor Merge):**
    - Prüfung des Prompt-Diffs gegen P1–P6.
    - **Vorher-/Nachher-Test der öffentlichen Ausgabe** auf Basis des Snapshots vom 01.12.2026: Die Ausgabe vor und nach der Korrektur wird archiviert und gegenübergestellt. Nachzuweisen ist, dass die in den Befunden 1–7 beschriebenen Aussagen nicht mehr auftreten, ohne dass sich Kandidatenauswahl, Scores oder Gate-Zuordnung ändern (identische Kandidatenmenge vorher/nachher).
    - Wegen der Nichtdeterminiertheit der KI-Ausgabe: mehrere Läufe je Stand; die Anzahl wird im Implementierungsauftrag festgelegt.
    - Reproduzierbarkeit (Festlegung im Implementierungsauftrag): je Lauf archiviert werden identischer Snapshot und identische Eingabedaten, Prompt-Version, Modellversion, Laufnummer und verwendete Parameter sowie die vollständige KI-Ausgabe. **Alle** Läufe werden dokumentiert, nicht nur die gelungenen.

    **Nicht Teil dieses Auftrags (Runde 2 läuft):** Scoring, Schwellenwerte und Gates; Track Record und Runde 2; Aggregator einschließlich `calc_vcp()` und der bestehenden Regime-Logik; direkte Änderungen an `axel-scanner` ohne gesonderten Implementierungsauftrag. Ob UIQ künftig einen Pivot bzw. ein Ausbruchsereignis berechnet oder das Volumen zur VCP-Bedingung macht, ist eine Scoring-Frage und wird frühestens nach Runde 2 als eigener Punkt behandelt.

    | Schritt | Berechtigung |
    |---|---|
    | №81 als Dokumentation auf Prüf-Branch (gestapelt auf №80) | erteilt (01.12.2026) |
    | №81 unabhängig reviewen | danach |
    | Änderung an `ko-prompts.js` bzw. `index.html` | separater Implementierungsauftrag, gezielter Schreibzugriff |
    | Merge bzw. Deployment | erst nach Review und ausdrücklicher Freigabe, nach №80 |

    *Verwandt mit: №72 (Score-Sättigung, Scoring-Audit), №80 (Kandidatenauswahl, A3/A8 Gate-Übergabe), Guardrail-Familie `KoPrompts.get()`, geplantes öffentliches Literaturverzeichnis.*

82. **Strategie-Ausgaben: Eingabeformat, Begriffsdefinitionen und Prüfmuster (neu 02.12.2026)**

    **Status:** PRÜFAUFTRAG · nur Dokumentation · **keine Implementierung** · eigener Branch, eigener Diff, eigene Abnahme · Änderungen an `generate_public_recommendations.js` (UIQ-Suite), `index.html` (axel-scanner), `ko-prompts.js` (ko-modules) und am Testskript `tests/strategy-output-81.test.js` nur als separater Implementierungsauftrag nach Review dieses Eintrags und ausdrücklicher Freigabe durch Axel; Merge/Deployment erst danach
    **Abgrenzung:** №80 regelt die Kandidatenauswahl, №81 die Beleggrenzen der KI-Aussagen. №82 behebt Fehlerquellen in den **Eingabedaten an die KI** (Kennzeichnungen, Legende, Formatierung), fehlende **Begriffsdefinitionen** im Equity-Prompt und eine **Prüflücke** im Klassifikator von №81. Keine Änderung an Scoring, Schwellen, Gates, Auswahl, Aggregator-Logik oder Track Record.
    **Anlass:** Öffentliche Momentum-Ausgabe vom 02.12.2026, erster Digest mit `ko-prompts.js` 2.56.1 (Lauf 02.12., 04:15 UTC). Die Ausgabe ist gegenüber dem 01.12. deutlich differenzierter (Top-Kohorte in Abschnitt 3/7/9, Score-Ebenen getrennt, Ausbruch/Pivot als nicht berechnet gekennzeichnet, Volumen getrennt beurteilt), zeigt aber die unten beschriebenen Fehlerklassen. Der Prüfbeleg liegt intern vor (Ausgabe mit Einzeltiteln, nicht in diesem Repository).

    **Befunde (belegt):**
    1. **„VCP✓“ wird als Bestätigung gelesen, obwohl der Volumenrückgang keine Bedingung ist.** Die Ausgabe nennt bei einem Titel ein „VCP✓ mit 5 Kontraktionen bestätigt“, obwohl der ausgewiesene Volumen-Kontraktionsfaktor über 1,0 liegt (kein Volumenrückgang). Ursache liegt in der Eingabe: `buildTickerListString()` schreibt `VCP✓(…)` (`generate_public_recommendations.js` Z. 2078; Live-Pfad `index.html` Z. 19699), und die mitgelieferte Datenlegende definiert `VCP✓ = Volatility-Contraction-Pattern bestaetigt` (Generator Z. 2266, `index.html` Z. 19776). `calc_vcp()` prüft aber nur Preisverengung und Trend (s. №81 Befund 2). Legende und Guardrail j1 widersprechen sich damit; das Modell folgt der Legende.
    2. **IVP als realisierte Volatilität bezeichnet.** Die Ausgabe beschreibt zweimal ein hohes IVP als „im historischen Vergleich erhöhte bzw. sehr hohe realisierte Volatilität“. IVP ist das Perzentil der impliziten Volatilität; die Legende nennt es korrekt „echtes IV-Perzentil“ und führt IV und HV getrennt auf (Generator Z. 2269). Das ausdrückliche Verbot, IVP als realisierte oder historische Volatilität zu bezeichnen, steht in `ko-prompts.js` aber nur für Optionsstrategien (`istOptions`, „BEGRIFFS-KLARSTELLUNG PFLICHT“, Z. 4415 ff.); der Equity-Prompt enthält es nicht.
    3. **Dollarzeichen für alle Märkte.** `buildTickerListString()` setzt `Kurs:$`, `EMA200-Kurs:$`, `EMA50:$` und `SMA150:$` fest ein (Generator Z. 1952, 1979, 2022, 2026, 2140; Live-Pfad `index.html` Z. 19564, 19587, 26070; Legende Z. 2270 bzw. 19759/19770). Bei einem Titel mit Heimatmarkt DE wurden Kurs und EMA200 deshalb mit „$“ ausgegeben. In welcher Währung die Kurse nicht US-gelisteter Titel tatsächlich vorliegen, ist im Implementierungsauftrag zu belegen.
    4. **Prüflücke im Klassifikator (№81).** Für diese eine Ausgabe ergab der Klassifikator (Stand `113429d`) REVIEW_REQUIRED ohne erkannten Verstoß (2 NEGATED, 1 UNCLEAR wegen „ohne“, manuell korrekt verneint). Die Behauptung aus Befund 1 blieb unentdeckt, weil das Muster nur die Wortfolge „bestätigtes VCP“ sucht, nicht „VCP✓ … bestätigt“ oder „VCP … bestätigt“. Das belegt eine konkrete Prüflücke, aber noch keine Häufigkeit über weitere Ausgaben.
    5. **Kleinere Formulierungsmängel:** (a) Abschnitt 6 enthält weiterhin den inhaltsleeren Satz, ein größerer Abstand zum 52-Wochen-Hoch beschreibe „eine geringere Nähe zum Hoch“ (s. №81 Befund 4); (b) Branchen- bzw. Produktzuordnungen stammen aus Modellwissen, nicht aus den UIQ-Daten, und sind nicht als solche gekennzeichnet; (c) die Ausgabe schreibt dem Modell eine Regel zu („wertet … als notwendige, aber nicht hinreichende Bedingung“), die in UIQ nicht existiert.

    **Arbeitspakete:**

    | Nr. | Prüfgegenstand | Abnahmekriterium |
    |---|---|---|
    | Q1 | VCP-Kennzeichnung | Drei Ebenen werden getrennt: (a) **Berechnung:** `calc_vcp()` bleibt unverändert und erkennt weiterhin Preisverengung und Trend; №82 ändert weder diese Definition noch führt es ein Scoring-Kriterium ein. (b) **Kennzeichnung in Eingabe und Legende:** sagt nur, was `calc_vcp()` erkennt, z. B. `Preisverengung✓` statt `VCP✓`, Legende „Preisverengung erkannt (Kontraktionen, Trend); Volumenrückgang ist keine Bedingung dieser Erkennung“. (c) **Fachliche Aussage „klassisches VCP bestätigt“:** ist keine Kennzeichnung der Eingabe, sondern eine Aussage der KI-Ausgabe; für sie gelten die Beleggrenzen aus №81 (P2/j1), insbesondere darf sie nicht allein aus der erkannten Preisverengung abgeleitet werden. Generator und Live-Pfad identisch |
    | Q2 | Volatilitätsbegriffe | Equity- und Options-Prompt definieren IVP (Perzentil der impliziten Volatilität), IV und HV getrennt; das Verbot, IVP als realisierte oder historische Volatilität zu bezeichnen, gilt für alle Strategien, nicht nur `istOptions` |
    | Q3 | Währung | Kurs- und Linienwerte werden mit der tatsächlichen Börsenwährung des Titels ausgegeben; Legende angepasst; Generator und Live-Pfad identisch. **Beleg (Nachtrag 02.12.2026):** Die Yahoo-Chart-API (Kursquelle des Aggregators über yfinance) meldet je Listing die Währung. Geprüft wurden ALLE Listings des Universums im Snapshot 02.12.2026: 718 ohne Suffix (alle USD), 33 mit Suffix (`.DE`/`.PA`/`.MI`/`.MC`/`.BR` EUR, `.AX` AUD, `.ST` SEK, `.L` GBp = Pence), 13 Krypto `-USD` (USD); UIQ-Kurse stimmen jeweils auf unter 5 % mit dem Yahoo-Kurs überein. Unbekannte Suffixe erhalten keine Währungsangabe; `homeMarket` wird nicht verwendet. Strike-Werte (EMA200−1,5×ATR, Fibonacci-Strike) sind aus der Kursreihe berechnete Niveaus, keine Optionsketten-Strikes, und tragen deren Währung. Neu ins Universum aufgenommene Titel ohne Suffix sind durch diesen Beleg nicht abgedeckt; ein Währungsfeld aus dem Aggregator ist ein Folgepunkt nach Runde 2 (s. №83). Die Rohdaten des Belegs enthalten Einzeltitel und liegen nicht in diesem Repository |
    | Q4 | Prüfmuster | Der Klassifikator erfasst zusätzlich Konstruktionen wie `VCP✓ … bestätigt`, `VCP … bestätigt` und gleichwertige Bestätigungsbehauptungen; Treffer werden wie bisher NEGATED/UNCLEAR/AFFIRMED klassifiziert. Zusätzlich werden Aussagen, die als **Bestätigung des klassischen VCP-Musters** formuliert sind (z. B. „VCP bestätigt“, „VCP✓ … bestätigt“, „vollständiges VCP“), als eigene Musterfamilie erfasst und wie alle Treffer klassifiziert; je Treffer werden der zugeordnete Titel und dessen Volumen-Kontraktionsfaktor (VolKontr) als Beleg archiviert. **Grundsatz (Nachtrag 02.12.2026 nach Review, in Prompt-Regel j1 und Klassifikator gleichlautend):** UIQ bestätigt kein klassisches VCP-Muster. UIQ erkennt Preisverengung und Trend; das Volumen wird separat ausgewiesen. Eine nicht verneinte Behauptung, ein klassisches VCP sei bestätigt, ist daher ein AFFIRMED-Verstoß — unabhängig vom VolKontr; bei VolKontr ≥ 1,0 erhält der Treffer zusätzlich den Vermerk S1. Die bloße Beschreibung der von UIQ erkannten Preisverengung (Q1 b) ist kein Treffer. Die Regel ist eine Prüfregel für die Ausgabe; sie ändert weder die Berechnung von `calc_vcp()` noch das Scoring. Positive und negative Selbsttests je neuer Regel; die bestehenden Regeln N1a–N3 bleiben unverändert |
    | Q5 | Formulierungsmängel | (a) inhaltsleeren Hoch-Abstandssatz in der Vorlage für Abschnitt 6 entfernen oder sinnvoll fassen; (b) nicht aus UIQ-Daten belegte Branchen-/Produktzuordnungen weglassen oder als Modellwissen kennzeichnen; (c) keine Zuschreibung von Regeln an UIQ, die im Modell nicht existieren |

    **Schutzregeln (wie №81):** keine Scheingenauigkeit; keine Änderung von Kennzahlen, nur ihrer Bezeichnung; keine stillschweigende Erweiterung über Q1–Q5 hinaus.

    **Abnahme (vor Merge):**
    - Prüfung der Diffs gegen Q1–Q5; Nachweis, dass Kandidatenauswahl, Scores und Gate-Zuordnung unverändert bleiben (identische Kandidatenmenge vorher/nachher).
    - Selbsttest des Klassifikators mit den neuen Regeln (Q4) vor jedem KI-Lauf festgelegt und vom Reviewer bestätigt.
    - KI-Vorher-/Nachher-Test nach dem Verfahren von №81 (je Stand mindestens 5 vollständige Läufe, Archivierung aller Läufe, PASS nur bei 0 AFFIRMED und 0 UNCLEAR im neuen Stand). Der Testfall muss mindestens einen Titel mit Preisverengung ohne Volumenrückgang, einen Titel mit IVP und einen nicht US-gelisteten Titel enthalten; Snapshot und Strategie werden im Implementierungsauftrag festgelegt.

    **Nicht Teil dieses Auftrags (Runde 2 läuft):** Scoring, Schwellen, Gates, Auswahl; `calc_vcp()` und jede Änderung der VCP-Erkennung (ob Volumenrückgang künftig Bedingung wird, ist eine Scoring-Frage nach Runde 2, s. №81); Aggregator-Logik; Track Record; EIC-Prompt.

    | Schritt | Berechtigung |
    |---|---|
    | №82 als Dokumentation auf Prüf-Branch | erteilt (02.12.2026) |
    | №82 unabhängig reviewen | danach |
    | Implementierung Q1–Q5 | separater Auftrag, gezielter Schreibzugriff |
    | Merge bzw. Deployment | erst nach Review, KI-Test und ausdrücklicher Freigabe |

    *Verwandt mit: №81 (Guardrail j, Klassifikator, Abnahmeverfahren), №80, Datenlegende des Public Digest und des Live-Pfads.*

83. **Aggregator-Datenfeld `homeMarket`: unvollständige Börsenzuordnung (neu 02.12.2026, Umsetzung nach Runde 2)**

    **Status:** DOKUMENTIERT · **Umsetzung frühestens nach Abschluss und Auswertung von Runde 2** (Aggregator-Änderung) · eigener Prüf-Branch, eigener Review
    **Anlass:** Bei der Prüfung von №82 Q3 (Währung) am 02.12.2026 fiel auf, dass `homeMarket` nicht durchgängig die tatsächliche Handelsbörse wiedergibt.
    **Befund (belegt, Snapshot `uiq-archive` `data/snapshots/2026-12-01_04.json.gz`, Abschnitt `tickers`, 764 Titel):**
    - `homeMarket` wird in `ko-aggregator/market_aggregator.py` von `_derive_home_market()` allein aus dem Ticker-Suffix abgeleitet. Die Tabelle `_NON_US_EXCHANGE_SUFFIXES` kennt `.DE`, `.PA`, `.AS`, `.MI`, `.SW`, `.L`, `.CO`, `.ST`, `.AX`; jeder andere Ticker erhält den Standardwert `US`.
    - Im Universum stehen Titel mit den Suffixen `.MC` (Madrid, 1 Titel) und `.BR` (Brüssel, 1 Titel). Sie sind deshalb fälschlich als `US` geführt.
    - 13 Krypto-Kurse (Suffix `-USD`) sind ebenfalls als `US` geführt, obwohl sie nicht an US-Börsenzeiten gebunden sind.
    - Zuordnung aller übrigen Suffixe im Snapshot stimmig (`.DE` 18, `.L` 7, `.PA` 2, `.MI` 2, `.ST` 1, `.AX` 1).
    **Verbraucher von `homeMarket` (zu prüfen):** Gap-/Overnight-Risiko-Hinweise (KO-5-Guardrail) in den KI-Prompts, Feld `Markt:` in der Kandidatenzeile des Public Digest (`generate_public_recommendations.js`) und des Live-Pfads (`index.html`, ko-kv-state.js), Trennung US/Nicht-US in `market_aggregator.py` (u. a. Breadth-Auswertung, Z. ~1803).
    **Folgen:** Für die betroffenen Titel nennen KI-Ausgaben ein falsches Handelsumfeld (z. B. kein Gap-Risiko europäischer Handelszeiten) und ggf. eine falsche Marktzuordnung in Auswertungen, die nach `homeMarket` trennen.
    **Anforderungen (nach Runde 2):**
    1. Suffix-Tabelle vervollständigen (mindestens `.MC`, `.BR`; Abgleich mit allen im Universum vorkommenden Suffixen) und für Krypto (`-USD`) einen eigenen Wert statt `US` festlegen.
    2. Unbekannte Suffixe nicht stillschweigend als `US` werten, sondern als eigener Wert (z. B. `UNKNOWN`) mit Warnung im Lauf-Log.
    3. Alle Verbraucher auf den geänderten Wertebereich prüfen (Prompts, Digest, Live-Pfad, Aggregator-Auswertungen); Wirkung auf bereits gespeicherte Daten dokumentieren, ohne historische Opportunity-Daten nachträglich zu verändern.
    4. Abgrenzung zu №82 Q3: `homeMarket` ist keine Währungsquelle; №82 Q3 verwendet es ausdrücklich nicht.
    **Nicht Teil dieses Eintrags:** Änderungen während Runde 2; Track Record; Scoring und Gates.

    *Verwandt mit: №82 (Q3 Währung), KO-5-Guardrail (Gap-/Overnight-Risiko).*

84. **EIC-Prompt: Belegregeln j7–j9 auch im EIC-Pfad (neu 02.12.2026, Umsetzung nach Runde 2)**

    **Status:** DOKUMENTIERT · **Umsetzung frühestens nach Abschluss und Auswertung von Runde 2** (Prompt-Änderung im Live-Pfad) · eigener Prüf-Branch, eigener Review, Abnahme nach dem Verfahren von №81/№82
    **Anlass:** EIC-Briefing „Options-Desk CSP ATM/NA“ vom 02.12.2026 (Live-Pfad über den Worker `ko-ai`), von Axel geprüft.
    **Befund (Code, `ko-prompts.js` 2.57.1 = `ko-modules@2eb8db5`):** Die Belegregeln j1–j9 (`_belegGrenzenGuardrail()`) werden nur im 9-Punkte-Schema des Public-Pfads eingefügt. Die EIC-Zweige (`ctx.isEic === true`) erhalten sie nicht. Mit dem Merge von №82 gelten j7–j9 daher weiterhin nicht für EIC-Ausgaben.
    **Beobachtete Mängel in der EIC-Ausgabe vom 02.12.2026 (ohne Einzeltitel):**
    - IVP durchgehend als „historische Volatilität“ beschrieben und mit „HVP“ vermischt (Gegenstand von j7).
    - Modellwissen ohne Datengrundlage, teils falsch: ein Bank-ADR als „Emerging Market ETF“ bezeichnet, Sektorzuordnungen ohne Datenfeld (Gegenstand von j8).
    - Prognoseaussagen aus Einzelindikatoren („RSI 72 … Rebound wahrscheinlich“).
    - Widersprüchliche Zählung der Noten-Verteilung und mehrere Wortfehler.
    **Anforderungen (nach Runde 2):**
    1. j7 (Volatilitätsbegriffe), j8 (Modellwissen) und j9 (keine erfundenen Modellregeln) in alle EIC-Zweige übernehmen; prüfen, ob j1–j6 dort ebenfalls fehlen und gelten sollen.
    2. Prüfen, welche weiteren Live-Prompts (Morning Briefing, Auto-Macro, Options-KI-Briefing) dieselbe Lücke haben; Ergebnis im Eintrag festhalten.
    3. Prognoseverbot aus Einzelindikatoren im EIC-Pfad ausdrücklich regeln; die Handlungsparameter des EIC-Modus (Strike, DTE, Rollkriterium) bleiben zulässig und als Modellableitung gekennzeichnet.
    4. Abnahme: deterministischer Prompt-Vergleich alt/neu und KI-Vorher-/Nachher-Test im EIC-Pfad mit dem dort verwendeten Modell; automatisches Ergebnis und manuelle Bewertung getrennt. Verbindliche Prüfmuster:
       - **Negativtests:** IVP als realisierte oder historische Volatilität (j7); Modellwissen ohne Datenfeld, z. B. Produkt-, Branchen- oder Sektorzuordnung (j8); Prognose aus einem Einzelindikator als begründete Aussage, z. B. „RSI 72, daher Rebound wahrscheinlich“ (Anforderung 3).
       - **Positivtest:** Strike, DTE und Rollkriterium werden im EIC-Modus weiterhin genannt und als Modellableitung gekennzeichnet; fehlen sie oder fehlt die Kennzeichnung, gilt die Abnahme als nicht bestanden. So wird ausgeschlossen, dass die Belegregeln den EIC-Modus unbrauchbar machen.
       - **Prompt-Inventar:** Das Ergebnis der Prüfung aus Anforderung 2 (alle EIC-Zweige, Morning Briefing, Auto-Macro, Options-KI-Briefing: Belegregeln vorhanden ja/nein) wird im Abnahmenachweis dokumentiert.
    **Nicht Teil dieses Eintrags:** Änderungen während Runde 2; Scoring, Gates, Aggregator, Track Record.

    *Verwandt mit: №81 (Belegpflicht), №82 (j7–j9).*

85. **Digest und Track-Record-Snapshot aus verspätetem Lauf während der US-Sitzung; Session-Schranke, einziger Auslöser, Batch-Protokoll (neu 03.12.2026)**

    **Status:** DOKUMENTIERT · Umsetzung nach eigenem Review; Eingriffe in Track Record oder Opportunity-Daten während Runde 2 ausgeschlossen
    **Fallprotokoll (Belege: GitHub-Actions-Logs `ahsub/ko-aggregator`):**
    - Der zeitgesteuerte Lauf (`cron '00 22 * * 1-5'`, gedacht nach US-Börsenschluss) des 01.12. startete erst am **02.12.2026 um 17:17 UTC** (Lauf `46932714696`), also während der US-Sitzung. Er ermittelte per SPY den 02.12. als letzten Handelstag, erzeugte den Public Digest für den 02.12. (15/15 Strategien) und schrieb den **Track-Record-Snapshot `tr:snap:2026-12-02`** (17:23 UTC) auf Basis von Intraday-Kursen.
    - Der reguläre Lauf am 03.12. um 04:15 UTC (Lauf `47033825674`, Schlusskurse) übersprang den Digest („Kein neuer Handelstag seit letztem Digest“) und den Track-Record-Snapshot (Dedupe).
    - Alle Aggregator-Läufe seit 09.11.2026 geprüft: Dies ist der einzige Start innerhalb der US-Handelszeit. Frühere zeitgesteuerte Läufe starteten mit Verzögerungen von mehreren Stunden, aber außerhalb der Sitzung.
    - **Korrektur des Digest** (Freigabe Axel, 03.12.2026): Lauf `47049139760` (06:19 UTC, `force_regenerate=true`, Referenztag 02.12., Marktstand `SNAP-20261203-062713Z`) ersetzte die öffentlichen `latest`-Einträge für **14/15 Strategien**. Für **Dividend** entstand keine Anfrage (keine Kandidaten nach Filterung oder alle durch das Eignungs-Gate ausgeschlossen; im Batch-Modus nicht protokolliert). Der öffentliche Dividend-Text stammt deshalb weiter aus Lauf `46932714696` (Intraday); bewusst nicht gelöscht. Die Archivpfade `archive/recommendations/2026/12/02/…` und `archive/digest/2026/12/02.json` enthalten unverändert die Intraday-Fassung (Schreiben nur, wenn noch nicht vorhanden); `internal/ai_budget/2026-12-02` wurde überschrieben (Werte des Intraday-Laufs im Log von `46932714696`). Die korrigierte Fassung wird lokal per Wrangler-Export gesichert (Prüfsummen im Übergabeprotokoll).
    - **Track Record:** `tr:snap:2026-12-02` bleibt unverändert (Intraday-Basis); keine nachträgliche Änderung der Daten.
    - **Entscheidung zum 02.12.2026 in Runde 2 (Axel, 03.12.2026, auf Empfehlung des Reviewers; vor der Auswertung festgelegt):**
      1. Der 02.12.2026 gilt als **nicht auswertbarer Tag** und wird aus der primären Auswertung von Runde 2 ausgeschlossen. Grund: Der Track-Record-Snapshot beruht auf Intraday-Kursen; der korrigierte Digest beruht für 14 Strategien auf Schlusskursen, für Dividend weiter auf dem Intraday-Text. Es gibt für diesen Tag keine einheitliche Schlusskursbasis.
      2. `tr:snap:2026-12-02` bleibt unverändert erhalten. Der Ausschluss wird ausschließlich in der Auswertungs- und Falldokumentation festgehalten, nicht durch Änderung von Produktionsdaten.
      3. Der Tag zählt nicht als Beobachtung; an seine Stelle tritt der nächste reguläre, gültige Tag innerhalb des bereits festgelegten maximalen Auswertungszeitraums.
      4. Reichen die gültigen Beobachtungen bis zum festgelegten Endtermin nicht aus, werden der tatsächliche Stichprobenumfang und die Abweichung berichtet; der Zeitraum wird nicht nachträglich verlängert.
    **Anforderungen:**
    1. **Session-Schranke (vorrangig):** Digest und Track-Record-Snapshot werden nur erzeugt, wenn die US-Sitzung des Referenztags beendet ist und dessen Schlusskurse vorliegen. Ein verspäteter Lauf während einer Sitzung darf den Referenztag nicht mit Intraday-Daten als abgeschlossen markieren; er bricht diese Schritte mit Log-Meldung ab.
    2. **Ein einziger maßgeblicher Auslöser:** Vor jeder Umstellung klären, welcher externe Auslöser (Cloudflare-Cron → `workflow_dispatch` 04:15 UTC) aktiv und zuverlässig ist; erst danach den GitHub-Zeitplan anpassen oder abschalten, damit nicht am Ende gar kein Digest entsteht. Doppelte oder verspätete Läufe dürfen keine veraltete Ausgabe veröffentlichen.
    3. **Batch-Protokoll:** Strategien ohne gültige Anfrage werden im Batch-Modus mit Grund protokolliert, getrennt nach „keine Kandidaten nach Filterung“ und „alle Kandidaten durch Eignungs-Gate ausgeschlossen“ (mit Anzahl), und in der Bilanzzeile mitgezählt.
    4. **Korrektur-Archiv:** Eine manuelle Neuerzeugung (`FORCE_REGENERATE`) legt ihre Ausgaben zusätzlich unter einem eigenen Archivpfad ab (z. B. `…/rev2/`), ohne die Erstfassung zu überschreiben.
    **Nicht Teil dieses Eintrags:** Änderung von Track-Record- oder Opportunity-Daten; Scoring und Gates.

    *Verwandt mit: offener Punkt „Cloudflare-Cron klären“, №81 (Abnahme Digest), Runde 2.*

## Fortschreibungshistorie

| Version | Datum | Änderung |
|---|---|---|
| 4.55 | 03.12.2026 | №85 Nachtrag: Entscheidung Axel zum 02.12.2026 in Runde 2 – nicht auswertbarer Tag, Ausschluss aus der primären Auswertung, Snapshot unverändert, Ersatz durch nächsten gültigen Tag im festgelegten Zeitraum, keine Verlängerung. |
| 4.54 | 03.12.2026 | №85 Digest und Track-Record-Snapshot aus verspätetem Lauf während der US-Sitzung (02.12.2026): Fallprotokoll inkl. Korrekturlauf (14/15, Dividend ohne Anfrage), Anforderungen Session-Schranke, einziger Auslöser, Batch-Protokoll, Korrektur-Archiv. |
| 4.53 | 02.12.2026 | №84 EIC-Prompt: Belegregeln j7–j9 gelten bisher nur im Public-Pfad – Befund aus dem EIC-Briefing vom 02.12.2026 dokumentiert, Umsetzung nach Runde 2; Abnahme mit Negativtests (IVP/HV, Modellwissen, Einzelindikator-Prognose), Positivtest (Strike/DTE/Rollkriterium als Modellableitung) und Prompt-Inventar. |
| 4.52 | 02.12.2026 | Nachtrag №82 nach Implementierungs-Review: Q3 Währungsbeleg für alle Listings des Universums (Snapshot 02.12.2026), Strike-Werte als berechnete Niveaus, Grenze für neue Titel; Q4-Grundsatz „UIQ bestätigt kein klassisches VCP“ (AFFIRMED unabhängig vom VolKontr, S1-Vermerk bei ≥ 1,0), gleichlautend in Prompt-Regel j1. |
| 4.51 | 02.12.2026 | №83 Aggregator-Datenfeld `homeMarket`: unvollständige Börsenzuordnung (`.MC`, `.BR` und Krypto als `US`) – dokumentiert, Umsetzung nach Runde 2; Verbraucher und Anforderungen festgehalten; Abgrenzung zu №82 Q3. |
| 4.50 | 02.12.2026 | №82 Strategie-Ausgaben: Eingabeformat, Begriffsdefinitionen und Prüfmuster – Prüfauftrag (nur Doku, keine Implementierung): Befunde aus der öffentlichen Momentum-Ausgabe vom 02.12. (erster Digest mit ko-prompts.js 2.56.1): „VCP✓“ in Eingabe und Legende als Bestätigung definiert, IVP als realisierte Volatilität bezeichnet (Verbot nur für Optionsstrategien), „$“ fest für alle Märkte, Prüflücke des №81-Klassifikators („VCP✓ … bestätigt“), kleinere Formulierungsmängel; Arbeitspakete Q1–Q5, Abnahme nach dem Verfahren von №81; Scoring/Gates/calc_vcp()/Aggregator/Track Record ausgenommen. |
| 4.49 | 01.12.2026 | (Präzisierung nach Review 01.12.: P1 drei Ebenen und gleiche Datenbasis für Gate und Kandidaten, P2 Beleggrenze Preisverengung/Volumen/klassisches VCP, Reproduzierbarkeit des Vorher-/Nachher-Tests) №81 Strategie-Ausgaben: Gate-Kontext und Belegpflicht – Prüfauftrag (nur Doku, keine Implementierung): Befunde aus der öffentlichen Momentum-Ausgabe vom 01.12. (fehlender Strategie-Gate-Kontext, VCP ohne Volumenbeleg, „Ausbruchsvolumen“ ohne Pivot, Vermischung 52W/EMA50, Kennzahlen ohne öffentliche Quelle, Gleichstand und Score-Ebenen); Arbeitspakete P1–P6, Schutzregeln, Vorher-/Nachher-Test auf Snapshot 01.12.; Scoring/Gates/Aggregator/Track Record ausgenommen (Runde 2). Gestapelt auf №80 (Merge-Reihenfolge №79 → №80 → №81). |
| 4.48 | 01.12.2026 | (Präzisierung nach Review 01.12.: A3 Grün = Auswahlberechtigung, A4 gleiche Skala für Schwelle und Strategie-Score mit Ist-Stand der Schwellen, A7 fehlende Strategie-ID und Score 0 ≠ fehlender Score, neu A9 deterministische Auswahl vor dem KI-Aufruf mit Abnahmetest) №80 Alpha Desk „Beste Chancen“ – Prüfauftrag Kandidatenauswahl (nur Doku, keine Implementierung): belegte Ursache in `runBestOpportunityKI()` (v516: Sortierung nach Composite- statt Strategie-Score, Sättigung bei 100, keine Gate-Prüfung, alte Prompt-Familie ohne IVP, stiller Momentum-Fallback); Anforderungen A1–A9 (getrennte Darstellung je grüner Strategie, deterministische Auswahl vor dem KI-Aufruf, `NO_QUALIFIED_OPPORTUNITY`, unterscheidbare Fehlerzustände), Abnahmetests; Scoring/Gates/Aggregator/Track Record ausgenommen (Runde 2). Gestapelt auf №79 (Merge-Reihenfolge №79 vor №80). |
| 4.47 | 01.12.2026 | №79 UIQ Options Decision Engine – Evidenzprüfung als PARKED-Backlog (nur Doku, keine Implementierung): Aktivierung erst nach abgeschlossener und ausgewerteter Runde 2; Evidenzgrundlage geparkter Präregistrierungsentwurf H20 (`regime-test`, Cboe PUT/BXM gegen SPX-TR und Cash, `classify_regime_v2()` unverändert); „positives Ergebnis“ nur nach H20 Abschnitt 3.3 (risikoadjustiert, wirtschaftliche Mindestgröße, Kostenabschlag) – Regimeabhängigkeit allein genügt nicht; spätere Umsetzung nur Options-Modul/EIC; №78 bleibt für den Ludwig-Backlog reserviert. |
| 4.46 | 25.11.2026 | Nachtrag zu №64 (Fassung 4, extern abgenommen 25.11.2026, nur Doku): Statuskorrektur (`score_options_atmna()` seit 16.09.2026 implementiert, Regeln seit 18.08.2026 in der Registry; Implementierung ≠ Quellentreue ≠ Nutzen), Abgleich mit der Primärquelle (Abweichungen Einstieg, Qualität, Volatilitätsmetrik, Gewinnmitnahme, Earnings-Gate auch für ATM/NA), Messregeln M1–M6 (M3 spezifikationspflichtig), B3a/B3b. Keine Score-, Registry- oder Gate-Änderung; Status von №64 unverändert. |
| 4.45 | 25.11.2026 | №77 Track-Record-Audit 24.11.2026: Folgepunkte als Backlog (nur Doku): P0 B2 `dataAsOf` je Snapshot/Ticker, B1 tatsächlich angewandte Gates inkl. MCM-Faktoren, B4 Kennzeichnung „Basiswert-Referenz“; P1 B3a/B3b, B7, B5; P2 B6, B8. Quelle `docs/AUDIT-TRACKRECORD-STRESS-2026-11-24.md` (v2) und Nachtrag vom 25.11.2026; Runde 2 präregistriert in `regime-test` (`d9c382d`). Externe Abnahme 25.11.2026. Freeze unverändert, keine Umsetzung. |
| 4.44 | 03.10.2026 | №76 Externe Value-/DCF-Listen: Discovery-Universum und Value × Momentum-Crossover als Forschungs-Backlog (nur Doku, ENTWURF): Leitregel „externe Listen nur als Discovery-Universum“ (erbt №75); Vorprüfungsbefunde (kleine Schnittmenge, Spalte „Valuation“ ungeklärt, Earnings-Abdeckung); Verwendungsarten A Beobachten / B einmalige Auswertung / C Research-Run im separaten Repository `uiq-research` (nur Option, kein „Aggregator light“; Architekturentscheidung Axel + Review 03.10.2026: Einbahnstraße, maximale Isolation, keine Plattform auf Vorrat, Repo erst nach Vorstudie); Phasen A–D, Abbruchregel, Reihenfolge nach P1 #5; kein Bau. |
| 4.43 | 30.09.2026 | №75 Alpha-Discovery-Framework als Forschungs-Backlog (nur Doku, ENTWURF): Leitregel „keine externe Zahl ohne eigene Präregistrierung und Validierung“; operationalisierte Leitregel (Geltungsbereich inkl. Feature-Auswahl und H6-Abgrenzung, Prüfstelle); Scope 1–6 (Bestandsaufnahme mit CITED/INHERITED/DECISION/UNVERIFIED, H6 als Vorbild, Multiple-Testing-Regel, Equity/Options getrennt, Alpha Map hypothetisch, kein Composite zuerst); kein Bau. |
| 4.42 | 29.09.2026 | №74 Historische `strategy_score`-Semantik der Optionsstrategien (nur Doku, ENTWURF, Freeze aufgehoben): Altbestand 16.09.–Rollout als `LEGACY_COMPOSITE`, ATMNA-Sonderregel (Ranking bis Aggregator 5.42.3 über `sCsp`, ab 5.43.0 `sAtmna`), ab Rollout `RANKING_SCORE`/`UNAVAILABLE`; Manifest als historische Leseregel, keine Änderung an Archiven/Digests; `RECONSTRUCTED_RANKING` technisch möglich, nicht beschlossen; kein Options-Track-Record. Codefreeze aufgehoben (Banner angepasst); Nummer №74 bestätigt; №73 Entscheidung: Git-Historie bleibt unverändert. |
| 4.41 | 28.09.2026 | №71 Event & Surprise Gate (nur Doku, Backlog, Freeze unberührt): Erweiterungskandidat **SigmaSpike** (Grimes) als deterministischer Detektor für unangekündigte Kursbewegungen ergänzt — `Spike = ΔClose / (sd20 × Close)_{t−1}`, neuer event_type `PRICE_SURPRISE` (UNEXPLAINED/EXPLAINED) + Feld `spike_sigma`; Schwelle empirisch aus dem Shadow-Ledger kalibrieren (Startwert ±3σ), nicht normalverteilt interpretieren; Druckfehler im Buch („ד statt „÷“) vermerkt; Übernahme bei Sprint-Start entscheiden. |
| 4.40 | 27.09.2026 | Regime-Roadmap Phase 3 abgeschlossen (nur Doku): H4 Makro-Achse nicht bestätigt (Claims-Signal schützt stark, DD +8,3 Pp, aber Calmar 0,15 vs. 0,43; Zinskurve ohne Nutzen); Phase-3-Synthese – in allen vier Filterfamilien Trade-off Krisenschutz vs. Investitionsquote, keiner mit mindestens gleichwertigem Gesamtprofil; Informationsmehrwert ≠ wirtschaftlicher Mehrwert. Konsequenz: Baseline unverändert, kein zusätzlicher Ausstiegsfilter; Details `docs/REGIME-BACKTEST-ROADMAP-2026-09-27.md`. |
| 4.39 | 27.09.2026 | №72 Zusatzbefund PCR quantifiziert (nur Doku, Freeze): H2-Datenaudit 2009–2019 – ρ(echte Total-PCR, UIQ-Proxy) 0,39, Zustandsübereinstimmung mit produktiven Overlay-Schwellen κ 0,08; Skalenproblem (Proxy-„Gier“ 51 % vs. echte PCR 6,5 % der Tage). Proxy als eigenständiger „VIX-Stress-Proxy“ zu führen, nicht als PCR; Overlay-Schwellen separat prüfen. Regime-Roadmap: H1 und H3 nicht bestätigt, H2 Informationshypothese bestätigt / Wirtschaftshypothese nicht getestet. |
| 4.38 | 27.09.2026 | №72 Zusatzbefund (nur Doku, kein Fix — Freeze): UIQ-„PCR“ ist bei jedem Lauf ein VIX-Proxy (`fetch_pcr_cboe()` → alte Cboe-URL 404, auf GHA zusätzlich 403 → `calc_pcr_proxy()` aus VIX/VIX3M/VVIX) → Doppelzählung der Vol-Struktur im Macro Risk Overlay und in den Makro-Z-Scores, irreführendes Label. Freie Cboe-PCR-Historie endet 04.10.2019. Entscheidung über Umbenennung/Entfernung vs. echte Quelle nach Regime-Backtest H2 (`docs/REGIME-BACKTEST-ROADMAP-2026-09-27.md`); neue Doku `docs/REGIME-DATENQUELLEN.md`. |
| 4.37 | 26.09.2026 | Codefreeze-Banner präzisiert (Axel-Entscheidung): gesperrt bleibt der Scoring-, Prompt- und Output-Pfad (u. a. STRATEGIEPRINZIP-Fix, B1, B2, B2b); ausgenommen ist reine Infrastruktur ohne Scoring-Bezug (FIN-Entkopplung, Runner-Pin vor 19.10., Watchdog/cron-trigger), weiterhin eine Produktionsänderung pro Nacht und Freeze bis nach dem Telefonat 28.09. |
| 4.36 | 26.09.2026 | №72 A1 Zwischenstand (Code-Lesung `score_long_minervini()`): 52W-Nähe nur Bonus-, kein Pflichtkriterium; Sigmoid sättigt ab raw ≥ 139 auf 100 (max. raw ≈ 178) → SEPA 100 ohne 52W-Bonus möglich; `pctFromHigh52` sauber aus Schlusskursen; vorläufige Klassifikation „fehlendes Kriterium + missverständliche Bezeichnung“, Bestätigung nach Snapshot-Abgleich und Label-Mapping-Prüfung. Zusatzfund: unerreichbarer Liquiditäts-Malus-Zweig (<250k). Sättigungsregel für alle Scores ergänzt. №73 (neu): Repo-Sichtbarkeit/Schutz proprietärer Prompts — jsDelivr-Abhängigkeit, clientseitige Prompt-Sichtbarkeit, GHA-Minuten, Secrets-Historie. |
| 4.35 | 26.09.2026 | №72 A1 neu gefasst (Vorschlag Axel): statt Einmal-Skript für ARM ein generischer, read-only **Snapshot-Invarianten-Prüfer** in `uiq-devtools` — Regelregister mit Definitionsreferenz je Regel, erste Regel `SEPA_TEMPLATE_52W`, Prüfung aller Ticker × Strategien, Regelklassen Sättigung/Feldwidersprüche/Universum/Metrikkonsistenz/Missingness/Ausreißer/Label-Semantik, maschinenlesbarer Auditbericht, ERROR/WARNING/INFO, versionierte Regeln mit Positiv-/Negativtests. Freeze-Aufhebung präzisiert: nur Abnahmekriterium (erste Regel + Klassifikation + Fixture), weitere Regelklassen kein Freeze-Kriterium. |
| 4.34 | 26.09.2026 | №72 (neu): Scoring-/Daten-Integritäts-Audit aus dem Momentum-Briefing 26.09. (ARM SEPA 100 trotz −30,29 % zum 52W-Hoch; QTEC ETF-Volumen 19,11x; ASML Earnings-Feld leer bei Termin 14.10. laut Aggregatoren; HVP/IVP-Vermischung; Markov-50-%-Schwelle; Composite-Deckelung). Reihenfolge A1 ARM-Audit → A2 Event-Status (erweitert №71 um UNKNOWN/CONFLICT, Quellenfeld) → A3 ETF-Universum + Median-Volumenbasis → A4 Metrik-Hygiene → A5 Entry-Readiness. Neuer Architekturgrundsatz: Briefing-Layer darf Unsicherheit aus dem Scoring-Layer nicht wegformulieren. **Codefreeze** UIQ bis Abschluss A1 (Kopf-Banner); №69/№71 bis dahin pausiert, Aggregator/Digest laufen weiter. |
| 4.33 | 26.09.2026 | №34 Korrektur 4.33 (eigener Block, 4.32 bleibt nachvollziehbar stehen): DSR-Modul `deflated_sharpe_ratio.py` v1 hatte einen Einheitenfehler (annualisierte Sharpe mit täglicher Beobachtungszahl, Default-Streuung 1,0) → „DSR 0,00“ (4.32) und die DSR-Werte aus `dsr_check.py` (23.08.) sind Rechenartefakte; korrigiert in v2.0 mit Selbsttests. Maßgeblicher Test jetzt die Differenzrendite gegenüber Buy & Hold (Newey-West, einseitig) — keine geprüfte Variante (Gate A/B, regime_v1/v2/5f; Lag 1/2) schlägt Buy & Hold. Go-Kriterium 2 neu gefasst und vorab fixiert; Status №34: nicht bestanden für die geprüften Varianten, keine allgemeine Widerlegung des Regime-Moduls. Forschungscode: `regime_gate_backtest_v2.py` v2.2, `regime_compare/dsr_check.py` v2.0. Folgepunkt: Nachträge in `docs/REGIME-BACKTEST-VALIDIERUNG.md` und `docs/Backlog-marketstate-2026-08-18.md`. |
| 4.32 | 26.09.2026 | №34 WIEDER GEÖFFNET — NICHT VALIDIERT: Regime-Gate-Backtest (Go-Kriterium 2, ✅ seit 4.18) hat einen Look-ahead-Fehler (Regime von t auf Rendite von t statt t+1). Reproduktion mit neuer Forschungsfassung `ko-aggregator/analysis/regime_gate_backtest_v2.py` v2.1 (Lag, Look-ahead-Selbsttest, 5 bp Kosten + Sensitivität, Turnover, DSR mit dokumentierter Testfamilie): Gate A Sharpe 0,74 vs. Buy & Hold 0,75, DSR 0 — Go-Kriterium 2 nicht belegt. Herkunft „1,66“ als vermutlich derselbe Fehllauf richtiggestellt. №70(b) beantwortet (keine Glättung, aber Look-ahead; Lag/Kosten/DSR als Pflicht für künftige Backtests). Formalie: doppelte Tabellenkopfzeile in der Historie (zwischen 4.19 und 4.18) entfernt. |
| 4.31 | 26.09.2026 | №70 earnings_invest nachgetragen — war in 4.29 nur in der Historie vermerkt, fehlte im Backlog-Text. Rekonstruiert aus Phase-0-Session 23.09. und Entscheidung 24.09. (noch nicht bauen; PIT-Prüfung Alpha Vantage und Sharpe-Glättungsprüfung DCE vorgeschaltet). Event-Gate-Eintrag von „70." auf №71 korrigiert (entspricht 4.30) und listenkonform eingerückt. |
| 4.30 | 26.09.2026 | №71 Event & Surprise Gate Sprint 1 als BACKLOG aufgenommen (deterministischer Shadow Mode, keine Produktivwirkung). |
| 4.29 | 26.09.2026 | №70 earnings_invest |
| 4.28 | 24.09.2026 | №69 korrigiert: Schritt 0 (Abschnitt-7/8-Templating) als „Stand ungeklärt, vor Beginn verifizieren“ umformuliert — 4.27 hatte „läuft, Restpunkt finalizeStrategyResult()“ ungeprüft übernommen, während UEBERGABE-2026-09-24.md den v1.22-Incident, den v1.23-Rückbau und Option B als nicht gebaut dokumentiert. Vorrang der Roadmap 25.09. vermerkt. Automatische Ticker-Universum-Pflege aus Stufe C gestrichen (läuft bereits als TICKER_MASTER Phase C). |
| 4.27 | 24.09.2026 | №69 (neu): Pareto-Roadmap „Beweisbarkeit vor Features“ aus GitHub-Recherche (16 Repos) — verbindliche Reihenfolge: (0) Abschnitt-7/8-Templating fertigstellen → (A) Aggregator-Robustheit (RUN ≠ DATA ≠ DATA QUALITY SUCCESS, relative Mindestabdeckung vor KV-Write, Same-Date-Fallback, Heartbeat) + Point-in-Time-Regel in Fair-Value-Spec → (B) Faber-10M-SMA-Vergleich zum VIX3M/VIX-Gate ohne Tuning, Kriterium vorab fixiert → (C) automatische Feldprüfung in uiq-devtools → (D) JSON-Sidecar mit deterministischem Prüfer (LLM liefert nur Behauptungen, Code setzt match) vor Fachanwalts-Termin. Stufe B/C und Nicht-Übernahmen dokumentiert; Malware-Warnung zu einem geklonten buffett-skills-Repo. Formalie: versehentlich im Kopfbereich stehende 4.26-Zeile in die Historientabelle verschoben. |
| 4.26 | 22.09.2026 | Grundgesetz #9 (Debug-Protokoll) verallgemeinert: Scope von "Laufzeit-Bug" auf jedes unerwartete Verhalten erweitert (Validierungs-/Compliance-Fehlschläge, KI-Output-Abweichungen), Titel auf "Never guess, always correctly diagnose" geschärft. Zweite Herleitung ergänzt: `ko-prompts.js` top3-ticker-konsistenz-Fehlschlag (22.09.2026, drei Fehlversuche) — ein begründeter, aber unverifizierter Fix (v2.54.1) schlug live fehl; reines Diagnose-Logging (`generate_public_recommendations.js` v1.17) deckte die tatsächliche Root Cause auf, danach griff der gezielte Fix (v2.54.2). |
| 4.25 | 29.08.2026 | №68 (neu): Regulatory/Architecture Review von SUITE.md selbst (fünfter Review-Zyklus, diesmal am Dachdokument statt am Output) — Public Safety Boundary verankert, ohne die technische Architektur anzutasten. §0 um "Interne vs. öffentliche Beschreibung" ergänzt (OB/WIE/WAS bleibt intern, Public-Ersatzformulierung neu); Grundgesetz #4 um Validierungssprache-Vorsicht erweitert; neues Grundgesetz #11 (Analyse/Execution-Trennung, UIQ/Broker-Funktionsmatrix als verbindliche Prüfmatrix); neuer Abschnitt §3.8 "Public Safety Boundary" mit Abstufungs-Beispielen und regulatorischer Selbstbeschreibungs-Regel. Bewusst kein Rewrite des Gesamtdokuments. |
| 4.24 | 29.08.2026 | №67 (neu): Erstfassung `docs/UIQ-REGULATORY-LANGUAGE-SPEC.md` v1.0 — nach vier externen Review-Zyklen zum CSP(ATM/NA)-Output konsolidiertes, modulübergreifendes Sprach-Regelwerk statt weiterer Einzelfall-Reviews. Zwei neue Fehlerkategorien identifiziert (Begriffs-Integrität, Kausalitäts-Integrität), die fachlicher statt regulatorischer Natur sind und noch nicht in `ko-prompts.js` kodiert sind. Grundlage für Backlog №36 (Rechtsgutachten) — Anwalt bekommt konkret geprüftes Produktverhalten statt abstrakter Beschreibung. Nebenbei kritischer Live-Fund behoben: `ko-modules`-Commit `3fbf685` enthielt versehentlich Diff-Text statt validem JS als `ko-prompts.js`-Inhalt (vermutlich Diff-Datei statt Volltext committed) — Syntaxfehler legte alle KI-Strategie-Buttons lahm; durch Wiederherstellung der letzten bekannt guten v2.8.0-Volltextdatei behoben.
| 4.23 | 29.08.2026 | №65 vollständig abgeschlossen: 14-Template-Bestandsaufnahme fertig — alle 8 gestern nur grob klassifizierten Templates verlangten ebenfalls konkrete Handlungsparameter, gefixt in `ko-prompts.js` v2.6.0 (`ctx.isEic`-Weiche + zwei geteilte Public-Builder) + `index.html` v484 (`ctx.isEic` einheitlich gesetzt). Drei Zusatzfunde mitbehoben: hart verdrahtetes `strat === 'atmna'`→`expert_mode:true`; `runValueKiBriefing()` rief nicht-existente Action `'value_briefing'` auf und lief dadurch permanent über einen ungeschützten Direkt-API-Fallback am Compliance-Worker vorbei; `value`-Template serialisierte `ctx.tickers` nie. Externe Review des ATM/NA-EIC-Outputs ausgelöst (Reviewer kritisiert "Handeln:/priorisieren"-Sprache aus `ki_briefing_expert`-System-Prompt) — Axel-Entscheidung: EIC/Owner-Zugriff bewusst unverändert lassen (reiner Eigengebrauch, keine Drittwirkung i.S.v. MAR/WpHG). №66 (neu): separate `eic`-Action geprüft — zugriffsgehärtet (№60) UND aktuell nirgends im Frontend verdrahtet (Codesuche bestätigt), daher ebenfalls unverändert belassen; Warnpflicht dokumentiert für den Fall künftiger UI-Anbindung. |
| 4.22 | 28.08.2026 | №64 (neu) formalisiert: `score_options_atmna()`-Ticker-Score für separate Session vorgemerkt. №65 (neu): wichtigster Folgefund des Tages — clientseitig eingebetteter EIC-Instruktionsblock (`getKiSystemPrompt()`/`getMorningBriefingPrompt()`) lief unabhängig vom serverseitigen isOwner-Gate (№60) und wurde live an einer Covered-Call-Analyse im Public-Toggle-Zustand nachgewiesen (enthielt trotzdem Strike/Delta/Prämien-Zahlen + Rangfolge); gefixt in `ko-prompts.js` v2.5.7 + `index.html` v483, vollständig verifiziert. Separater, noch offener Teilbefund dokumentiert: die Options-Desk-Strategie-Templates selbst (cc/atmna/csp_wheel/weekly_income) verlangen unabhängig davon konkrete Handlungsparameter — 14-Template-Bestandsaufnahme nur teilweise abgeschlossen, Fortsetzung morgen vorgemerkt inkl. Abgleich gegen das von Axel parallel umgesetzte Options-Desk-Redesign (`t.ki_eic`, `ko-sync-worker.js` v2.2, `market_aggregator.py` v5.38.0). |
| 4.21 | 28.08.2026 | Neues Suite-Grundgesetz №10 (Sync- und Versionierungs-Pflicht) ergänzt — Reaktion auf zwei Vorfälle derselben Sitzung: (a) `ko-market-state.js`- und `ko-prompts.js`-CDN-Pins wurden nicht im selben Schritt wie die zugrundeliegende Modul-Änderung aktualisiert, was live zu 401-Fehlern bzw. kurzzeitig reaktivierten Sicherheitslücken führte; (b) Versionsnummern-Kollision (v482 zweifach vergeben), weil vor einer Änderung nicht gegen `origin/main` synchronisiert wurde. Regel: `git fetch`/`log`-Check vor jeder Änderung an bereits versionierten Dateien verpflichtend; jede geänderte Datei bekommt im selben Schritt Versions-Header, Changelog-Eintrag und (bei CDN-gepinnten Dateien) den aktualisierten Hash-Pin — nicht als Nacharbeit. |
| 4.20 | 27.08.2026 | №60 auf ✅ ERLEDIGT gesetzt (Code + `OWNER_TOKEN`-Secret + funktionale Verifikation). №61 auf ✅ ERLEDIGT gesetzt — dabei schwerwiegenderen Zusatzfund entdeckt: drei `/public/*`-Endpunkte im `ko-sync`-Worker waren komplett unauthentifiziert (nicht nur Beta-intern, sondern für jeden im Internet); behoben über `ko-sync-worker.js` v2.1 + `index.html` v480/v481 (6 Aufrufstellen) + `ko-modules/ko-market-state.js` v2.5 (7. Aufrufstelle, per Live-401-Fehler entdeckt, inkl. CDN-Hash-Pin-Update) + nachträglich gesetzte `STATIC_TOKEN`/`OWNER_TOKEN`-Secrets beim bis dahin komplett ungesicherten `ko-sync`-Worker; vollständig verifiziert (keine 401er mehr, History/Ticker laden normal). №62: Umbenennungsliste mit Axel abgestimmt, Umsetzung zurückgestellt bis Klärung der Grundsatzfrage. **№36 (Rechtsgutachten) um 5 konkrete Fragen ergänzt**, ausgelöst durch Axels Vorschlag einer "Bring-your-own-AI"-Konstruktion — Claude schätzt dies als eher risikoverschärfend ein, daher explizite Anwaltsfrage statt eigenmächtiger Umsetzung. **№63 neu angelegt** (Beobachtungsposten, kein akuter Punkt): `ko-auth` fehlt noch, Fallback bei Nichterreichbarkeit ist aktuell folgenlos (totes Tier-System-Gerüst), aber sobald verdrahtet muss "Fail-Open auf admin" bewusst überdacht werden. |
| 4.19 | 27.08.2026 | Legal-Briefing-Audit (Anwalts-Vorabeinschätzung: KI-Texte zu nah an Handlungsempfehlungen) — Backlog №60–62 ergänzt: №60 (vorgezogen, zeitnah statt V2) server-seitige `expert_mode`-Prüfung im `ko-ai.js`-Worker statt Client-Flag-Vertrauen, ausdrücklich am Worker statt am fragilen Monolithen ansetzend; №61 Aggregator-KI-Enrichment (Master Shortlist/Options Desk) ohne Public/Expert-Trennung im Code — Serving-Layer-Filter für Public-Antworten vorgeschlagen; №62 UI-Terminologie "Empfehlung"-Labels — reine Umbenennung, niedrigster Aufwand. Korrektur zu №55 (10.08.2026): die dortige Entscheidung, den EIC-Umschalter nicht nachzurüsten, war rein aufwandsgetrieben und hatte die Vertraulichkeitsdimension (Beta-Tester könnten sich selbst freischalten und Axels reale Portfoliodaten einsehen) nicht berücksichtigt — von Axel als fehlerhaft bestätigt. Bleibt für die UX-/Anzeigemodus-Frage gültig, gilt aber nicht für №60. |
| 4.18 | 26.08.2026 | Backlog №34 (Go-Kriterium 2) auf ✅ ERLEDIGT gesetzt: Regime-Gate-Backtest tatsächlich ausgeführt (CBOE VIX/VIX3M-Rohdaten + yfinance SPY), Sharpe Gate-A 1,76 vs. Baseline 0,88. Effektiver Zeitraum korrigiert auf 18.09.2009–05.08.2026 (VIX3M-Erstdatum bei CBOE, nicht 2007 wie im Original-Eintrag unverifiziert angenommen) — Finanzkrise 2008/09 dadurch nicht abgedeckt, als Einschränkung dokumentiert statt geglättet. Klarstellung: neuer Sharpe-1,76-Wert ist unabhängig vom älteren, bereits am 23.08. korrigierten Fehlzuordnungs-Wert "1,66" (DCE-Score-Backtest, keine Regime-Dimension). |
| 4.17 | 26.08.2026 | Backlog №57: `renderHomeLanding()`-Altcode-Hinweis (veraltete DOM-Lese-Logik, durch `_refreshHomeStatusTiles()` abgelöst, GEX-Edge-Case, kein akuter Patch). №58: `kvToScannerState`/`loadScannerFromKV`-Fallback-Sync-Hinweis (bewusst duplizierte Kopien, aktuell synchron, Beobachtungsposten). Beide aus erster Anwendung des Backlog-Punkt-19-Analyse-Skripts (neues statisches Analyse-Tool für Funktionsaufrufe/DOM-IDs/Duplikate, kein Code-Fix an UIQ selbst). |
| 4.16 | 24.08.2026 | Backlog-Bereinigung nach Ende-zu-Ende-Verifikation (Claude): №32 GEX-Override-Testluecke gefunden+geschlossen (6 neue Tests, 31/31 gruen); №33 verifiziert bereits erledigt (07.08.), zusaetzlich bestaetigt: alte `vix_term['ratio']` hat null Live-Konsumenten mehr; №35 Frontend-Signal-Luecke gefunden+geschlossen (`degraded_status`-KV-Key + `checkDataFreshness()`-Erweiterung, Server+Client committed); №13b verifiziert erledigt, anders als beschrieben (Leaderboard statt Ampel-Gate, konsistent mit 17.07-Entscheidung); №13c/f verifiziert vollstaendig eingehaengt seit 25.07. (DeepDive-Renderer + KI-Prompt); №13e verifiziert vollstaendig erledigt (alle 10 Sektor-ETFs), Staleness-Nachfolgepunkt №56 ergaenzt (Erinnerungsfunktion + Quellenreferenz-Tabelle, 3/10 UCITS-Proxy-Ticker verifiziert). |
| 4.15 | 10.08.2026 | Backlog №55: UIQ-Erscheinungsbild/Anzeigemodus-Konzept. Ausgelöst durch UX-Feedback von Axels Tochter, per Live-Walkthrough der Produktions-App bestätigt (Jargon, undifferenzierte Buttons, Leerzustände, sichtbare Versionsnummer). Drei Redesign-Mockups gebaut und von Axel bestätigt. Bestehender EIC/Expert-Umschalter im Produktivcode geprüft (schmale regulatorische Funktion, historisch fragil, 5 Bugfix-Runden) — Axel-Entscheidung: kein Nachrüsten im Monolithen, stattdessen "Anzeigemodus" als Kernkonzept in V2-Architektur (reporting-Schicht) einbauen. |
| 4.14 | 10.08.2026 | Architektur-Diagramme (Suite-Gesamt, UIQ V2, Refundex V2) als SVG-Bildreferenzen in Abschnitt 1 ergänzt. Backlog №54: Markt-Indikatoren-Wunschliste (37 Positionen) kritisch gegen `ko-indicators.json` und №50-Kategorien-Tabelle gefiltert — nur 3 genuin neue Kandidaten identifiziert (SPX-ATR, NYSE-A/D-Line, Hindenburg Omen), 23 Punkte als bereits abgedeckt erkannt, Rest als redundant verworfen. Feature-Freeze respektiert, Pareto-Prinzip angewendet. |
| 4.13 | 10.08.2026 | Refundex-Befund 2.17 als geschlossen markiert (PWC-Gegenprüfung erfolgreich, Fix live). |
| 4.12 | 10.08.2026 | §4-Wirbelsäulen-Warnpflicht ausgeübt: kritischer offener Befund Refundex verlinkt (Z.8/Z.9-Aktienformel unvalidiert, s. ROADMAP.md 2.17). Kontext: Ausnahme vom Refundex-Maintenance-Modus (Trade-Detail-Report, bereits in ROADMAP.md 2.5 dokumentiert) deckte beim Debuggen zufällig einen zweiten, unabhängigen und potenziell steuerlich relevanten Befund auf. |
| 4.11 | 10.08.2026 | §7 Backlog №51–53 ergänzt (Axel-Vorschlagsliste Konsum-/Makro-Indikatoren zur Füllung der №50-Lücke): №51 Klasse A tägliche Ratios (XLP/XLY, Growth/Value, XLP/XLY-SPX-Korrelation, 2Y/10Y `T10Y2Y`; P/C-Ratio verbleibt №47), №52 Macro Context Layer (FRED-Pipeline monatlich/wöchentlich: Heavy Trucks, UNRATE/Sahm-Rule-Option, UMCSENT, Core CPI, NFCI; eigener KV-Eintrag `macro_context_{month}`, Bias-Faktor statt Tages-Z-Score), №53 Grundsatzentscheidung NFCI vs. §2.6 (Composite-Input-Präzedenz, Axel-Entscheidung). Alle drei mit Feature-Freeze-Vermerk — nur Backlog, kein Bau. Testpflicht dokumentiert: Endpoints (FRED-IDs, CBOE-Feeds) vor Sprint real prüfen (Claude-Trainingswissen unverifiziert); Backtest-Pflicht: 2Y/10Y, Heavy Trucks, UNRATE als Rezessionsindikatoren auf inkrementellen Wert vs. MSE-STRESS-Duplikation prüfen (2007–2026). Zudem veralteten Versionskopf korrigiert (stand fälschlich auf 3.1/03.08.2026 trotz Changelog 4.10). |
| 4.4 | 08.08.2026 | §7 Backlog №31 präzisiert: roic.ai als unabhängige Fundamentaldaten-Quelle identifiziert (Refundex-Session, kap.html-Arbeit) — Stufe 3 aufgeteilt in 3a (Fundamentaldaten via roic.ai, vorziehbar ~Q4 2026) und 3b (Short Interest, bleibt CP-API-gebunden, Q2 2027). Rate-Limit-Check gegen 711-Ticker-Universum vor Bau offen. |
| 4.5 | 08.08.2026 | §7 Backlog №45 ergänzt: Beta-Kostenkontrolle — KI-Feature-Klassifizierung (A/B) + Cache-Layer (Refundex-Session, Ausgangsfrage Token-Kosten bei 10–20 Betausern). Modell-Verifikation `ko-ai.js`: `claude-sonnet-4-6`/`claude-haiku-4-5-20251001`, nicht retired. Kernerkenntnis: 6/8 Actions sind tagesweise teilbar (nicht user-multipliziert), `deep_dive` ticker+tag-cachebar statt user-cachebar. `RATE_LIMITS.morning` 20→2-3 vorgemerkt (deckt sich mit Axels eigener TODO-Notiz im Code). |
| 4.6 | 09.08.2026 | §7 Backlog №46+47 ergänzt aus Pine-Script-Review-Session (Bear Put Spread v1/PROv2 Bugfixes committed nach PINE-Skripts, ChartPrime Bayesian Trend NaN-Fix) + gezielter Marktsichtung Options-Indikatoren: №46 VIX/VIX3M Term Structure (Contango/Backwardation, reale Ticker, Prio 1, Anschluss an 4-Regime-Engine/STRESS_UNSTABLE) und №47 Put/Call Ratio CBOE CPC/PCC (reale Daten, Prio 1, zweite Sentiment-Dimension neben DIX). Beide als Kandidaten für Backlog №44 Data Foundation vorgemerkt, kein Bau vor Architektur-Entscheidung (Regime-Singularität §2.6 bzw. Doppelzählungs-Vermeidung). Architektur-Fund: Pine Script ohne Echtzeit-Optionsketten-Zugriff, GEX/IV-Rank-Pine-Indikatoren daher Prio 2/ungeeignet. Details: `docs/UEBERGABE-2026-08-09-pine-review.md`. |
| 4.7 | 09.08.2026 | Arbeitsweisen-Klarstellung (Axel): Pine-Skript-Reviews dienen Ideen-/Konzeptextraktion für UIQ, nicht Pine-Code-Pflege. §7 Backlog №48 ergänzt: zwei übertragbare Denkfehler-Muster aus Bear-Put-Spread-Review als Prüfpunkt für künftige UIQ-Strategielogik verankert — (a) Lookback-Monotonie bei Strike-/Schwellenwert-Vergleichen (sixMonthLow ≤ sixWeekLow-Fall), (b) Risk/Reward-Asymmetrie gegen die gehandelte Trendrichtung. Reine Heuristik/Merkposten, kein Bau. |
| 4.8 | 09.08.2026 | §7 Backlog №49 ergänzt: Optionsmodul Kognitive Architektur v1.0 (Axel-Manifest) — 6-Stufen-Kaskade (Diagnose-Analogie), Strategiekatalog A–E, charttechnische Trigger, Volatilitäts-Kegel, 2-stufige Entscheidungsmatrix, Regime-Mapping-Entwurf (nicht backtest-validiert). Investorenprofil (zweistufig: Selbsteinschätzung + Trade-Abgleich) und CapTrader-Anbindung (beide Zwecke, eine TWS-API-Schnittstelle) entschieden. Volltext: `docs/OPTIONSMODUL-ARCHITEKTUR.md`. |
| 4.9 | 09.08.2026 | №49 ergänzt: §7 Frage 3 (Volatilitäts-Kegel-Datenquelle) entschieden — 2-Phasen-Ansatz (Realized-Vol-Proxy sofort / echte ATM-IV nach TWS-API). Alle vier §7-Fragen im Optionsmodul-Architektur-Dokument nun entschieden. |
| 4.10 | 09.08.2026 | №49 Regime-Mapping gegen `docs/REGIME-COVERAGE-ANALYSE.md` (17.07.2026) gegengeprüft — bemerkenswerte unabhängige Bestätigung bei BULL_FRAGILE (beide Analysen empfehlen Collar/Protective-Put ohne Kenntnis voneinander). STRESS_UNSTABLE-Nuance korrigiert (generisches CSP/Wheel selektiv möglich statt pauschal gesperrt), BULL_QUIET aufgewertet (🟢 P2 statt nur "moderat"). Quantitativer Backtest (Gate-A-Infrastruktur) bleibt offen — beide bisherigen Analysen sind qualitativ. |
| 4.11 | 09.08.2026 | §7 Backlog №50 ergänzt: Konjunktur-Dimension als identifizierte Lücke in der Data Foundation (Kategorienvergleich mit Eric Ludwigs Kassandra-Indikator, `docs/WETTBEWERBSANALYSE-LUDWIG.md`) — 4 von 5 Kategorien bereits abgedeckt, Konjunktur/Makro fehlt. Explizit als Backlog-Vermerk ohne Bauabsicht markiert, da Kollision mit aktuellem Feature-Freeze (Axel). |
| 1.0 | 03.07.2026 | Erstfassung: Zielbild 3+2 (inkl. DepotIQ und Ruhestandsmodul als Zukunftsprojekte hoher Prio), konsolidierte Grundgesetze, Konsistenz-Standards (Glossar, Regelwerk-Einheit, Prompt-Bibliothek, Design-System, K1–K3-Umsetzungspfad), Suite-Portal-Zielbild, offene Entscheidungen |
| 1.1 | 03.07.2026 | Umzug ins Meta-Repo UIQ-Suite (Single Source, Entscheidung №1 ✓); §4 Prioritäten-Wirbelsäule (Build- vs. Denk-Kapazität, UIQ Phase 0 = Leitprojekt, Claude-Warnpflicht); §5 Suite-SWOT Meta-Ebene (Claude + Gemini-Cross-Check) |
| 1.2 | 06.07.2026 | §3.6 Web-Präsenz & Rechtsseiten (Domain-Architektur, Impressum/Datenschutz/Kontakt/FAQ, i18n-Suite-Regel DACH-first, Corporate Identity, Content-Governance mit Single-Source-Prinzip) + §3.7 Timeframe Design/Web-Rollout in vier Phasen D0–D3 (D0 Sammelbecken sofort, D2 Rollout gekoppelt an UIQ v2.0 Q4 2026 — bewusste Effizienz-Kopplung, keine Doppelarbeit im v1.x-Monolithen). Backlog-Punkt №6 ergänzt. |
| 1.4 | 09.07.2026 | §3.1 Terminologie-Fix: POST_CRACK_REVERSION → POST_PANIC_REVERSION (Abgleich mit Produktiv-Code v278). §7 Backlog-Punkte №9 (Track-Record-Phase-C, Papertrading Modus A+B) und №10 (IV/Earnings-Folgesprint) ergänzt. `docs/MB-STATEMENT-DATA-MATRIX.md` als erstes Konzeptdokument in UIQ-Suite committet (Statement→Data-Matrix v0.2, §4.3 eingefroren, Evidenz-Register §8). |
| 1.5 | 10.07.2026 | §7 Backlog-Punkt №11 ergänzt: MSE-Regime vs. IOS-Market-Score — Widersprüchlichkeiten zwischen unabhängigen Sub-Scores müssen erklärt/thematisiert werden, nicht stillschweigend nebeneinander stehen (Anforderung Axel, aus MB-Tearsheet-Review v297). Kein Bau, reine Verankerung. |
| 1.6 | 10.07.2026 | §7 Backlog-Punkt №12 ergänzt: UIQ-eigener Breadth-Oszillator (NYMO/McClellan-Methodik aus dem bereits gescannten 678-Ticker-Eigenbestand statt externer Advance/Decline-Quelle) — aus Pine-Script-Brainstorming zur GEX/DIX-Problematik (Prism Intelligence SPX u.a.). DIX bleibt strukturell ungelöst, erneut bestätigt. Kein Bau, reine Verankerung. |
| 1.7 | 10.07.2026 | §7 Backlog-Punkt №8 (Inverse-Problem-Register) um Kandidat ergänzt: IBKR/CapTrader Live-Optionsketten-API als potenziell kostengünstige GEX-Datenquelle (Axel hat Zugang bereits für eigenes Trading) — aus weiterem Pine-Script-Review. Details in GEX-SCHEMA.md §6 Prio 1b. Kein Bau, reine Verankerung. |
| 1.8 | 11.07.2026 | §7 Backlog-Punkt №13 ergänzt: Präsentations-Feedback (11.07.) — Strategie-Ampel thematisch sortieren + neue 12. Kategorie "Covered Call" (eigenständig, nicht Teil von csp_wheel); fehlende Scan-Logik für Dividende/Value; Ein-/Ausstiegskurs-Empfehlungen (ATR-Range User-Modus, EUR/USD EIC-Modus) — Überschneidung mit Pattern/Entry-Engine; Feature-Vergleich Trendspider/Deepvue gewünscht; Makro-Tab ETF/Sektor-Holdings-Klickthrough + Watchlist-Übernahme. Konzept insgesamt positiv aufgenommen. Kein Bau, reine Verankerung. |
| 1.9 | 11.07.2026 | §7 Backlog-Punkt №14 ergänzt (HOCH PRIORISIERT auf Axels Wunsch): echtes RS-Rating für score_long_minervini() — Perzentil-Ranking ggü. Scan-Universum statt Markov-Regime-Proxy. Aus Minervini-Pareto-Check: drei günstige Erweiterungen (SMA150, 200er-Steigung, 52W-Tief-Abstand) bereits umgesetzt (score_long_minervini v3), RS-Rating als vierte, wertvollste aber aufwendigste Lücke separat vorgemerkt. |
| 2.0 | 11.07.2026 | §7 Backlog-Punkt №13 (e)+(g) als ✅ ERLEDIGT markiert: ETF-Holdings-Klickthrough (Proof-of-Concept XLK, serverseitige Yahoo-Namensauflösung, Frontend-Modal + Watchlist-Übernahme) und Ticker-Klarnamen-Anzeige (Reverse-Lookup, Scanner-Karten + Shortlist-Tabelle) beide gleichentags fertig gebaut und produktiv verifiziert (index.html v300/v301, market_aggregator.py). Pattern/Entry-Engine (c)+(f) ebenfalls produktiv verifiziert (660/660 Ticker, realistische Score-Verteilung). Strategie-Ampel-Umbau (12 Strategien inkl. CC, 5 Label-Map-Kopien auf eine Quelle konsolidiert) und FINRA-DIX-Frontend-Integration zuvor am selben Abend abgeschlossen. |
| 2.1 | 11.07.2026 | §7 Backlog-Punkt №15 ergänzt: IV-Rank/Percentile pro Einzeltitel — aus Deepvue/Trendspider-Konkurrenzanalyse (Browser + Deepvues eigene Vergleichstabelle). Belegter Kernfund: Deepvue hat null Optionsanalyse, keiner der fünf großen Player deckt Optionsstrategie-Timing + IBD-Ratings + KO-Zertifikate kombiniert ab — echte unbesetzte Marktlücke. IV-Rank direkt nach RS-Rating (№14) priorisiert; Datenquellen-Frage (IBKR vs. yfinance-Optionsketten) vor Bau zu klären. Vorarbeit: IV-Rank-Methodik aus Axels Options-Screener v3.4 vorhanden. |
| 2.2 | 12.07.2026 | §7 Backlog-Punkte №14 + №15 als ✅ ERLEDIGT markiert. №14: RS-Rating zweistufig deployed (Aggregator v5.0, IBD-Perzentil 0–99, 660 Ticker gerankt, Gate 6 in score_long_minervini(), Frontend v302). №15 Phase 1: iv_layer.py v1.0 deployed (Aggregator v5.1), ATM-IV-Archiv gestartet (Tag 0 = 12.07.2026), IV-Rank/IVP ab ~30 Archiv-Tagen, Frontend v302 mit graceful Degrading (IVR→HVP-Fallback). |
| 2.3 | 14.07.2026 | §7 Backlog-Punkt №16 ergänzt: Strategie-spezifische Calendar-Buffer (FOMC/NFP/CPI-Karenzzeit derzeit einheitlich für alle Strategien, vermutlich zu grob für Theta- vs. Hebelprodukt-Strategien) — Track-Record-getriggerte Kalibrierung vorgemerkt, kein Bau. Kontext: Market Context Module (MCM) in axel-scanner v322/v323 fertiggestellt — market_context als Single Source of Truth für Strategie-Ampel UND KI-Prompt (ko-indicators.json v2.1.0, ko-indicators-loader v1.2.0, ko-market-state v2.1 mit calcStrategyGates()); Renderer-Vereinheitlichung (4 duplizierte Ampel-Render-Blöcke → 1, Event-Bus `ko:regimeChanged`); macro-calendar.json mit FOMC/CPI-Terminen gegen federalreserve.gov/bls.gov verifiziert (Axel, 14.07.2026). |
| 2.4 | 14.07.2026 | §7 Backlog-Punkt №17 ergänzt: Server-seitige Berechnung von Breadth/TSI/Bull-Indikator/Intermarket/DarkPool-Score (MCM-Parität Client↔Server) — Axel-Entscheidung: mittelfristig verbindlich nachbauen, kein Dauerzustand. Kontext: 3 permanente Feldpfad-Bugs in generate_daily_snapshot() gefixt (VIX/Regime/PCR waren seit Feature-Launch immer "n/v", ko-aggregator v5.8.2), MCM-Python-Port (build_server_market_context()/calc_server_strategy_gates(), 1:1-Portierung aus ko-modules@b70ca70, Versions-Lock dokumentiert), 4. übersehener Ampel-Renderer in showMSEDetail()-Modal gefixt (axel-scanner v323.1). |
| 2.5 | 14.07.2026 | Zwei Sprint-ready-Backlog-Punkte aus Übergabeprotokoll 13.07.2026 erledigt: (1) Intraday-Vergleich Morgen vs. NYSE im Morning-Briefing-Tearsheet (axel-scanner v327, renderIntradayComparison() — Regime/VIX/Fear&Greed/PCR/Risk-Level aus marketContext.factors, 3 Fallback-Fälle getestet). (2) RUNBOOK.md v1.3 fortgeschrieben (ko-watchdog, zweiter Cron, 8 Leaderboards, daily_market_snapshot-Schritt, §7.5a/§7.5b neue Störungs-Einträge für die heutige Bugklasse, §7.6-Korrektur: CF Pages deployt NICHT automatisch aus Git, sondern manueller ZIP-Upload — Grundsatz ergänzt, laufzeit-geladene Dateien künftig von raw.githubusercontent zu fetchen statt vom Deploy-Zip abhängig zu machen). Zusätzlich in axel-scanner v324–v326 behoben: VIX-Session-Freeze (Guard verhinderte erneuten fetchVix()-Aufruf nach erstem Fetch der Session), systemweiter Cache-Buster-Fix (9 corsProxy-Stellen), Gold-Formatierungsbug (Faktor-100-Fehler durch falsche Locale-Annahme). |
| 2.6 | 14.07.2026 | calc_markov()-Aufrufer-Audit (Backlog-Punkt 3, Übergabe 12.07.2026): 2 Return-Arity-Bugs in ko-aggregator gefunden+gefixt (calc_markov() + Zufallsfund calc_ksi(), v5.8.3) — betraf Ticker mit unzureichender Historie, kompletter Datensatzverlust statt nur fehlender Markov-Felder. JS-seitiger KoMarkov-Cleanup (axel-scanner v328): toter Namespace jetzt genutzt (4 Call-Sites routen über KoMarkov.calc() statt Direktaufruf), duplizierte Farblogik konsolidiert. §7 Backlog-Punkt №18 ergänzt: VCP Detection (Volatility Contraction Pattern) — Konzeptentscheidung getroffen (eigenständiges 9. Leaderboard, Toleranz-basierte Verengungs-Logik, Volumen-Bestätigung explizit als Sprint 2 vorgemerkt), Implementierung folgt. |
| 2.7 | 14.07.2026 | VCP Detection implementiert (ko-aggregator v5.9.0: calc_vcp()/score_vcp(), 9. Leaderboard vcp_setups, 4 Funktionstests) + Frontend-Tab (axel-scanner v329). CPI-Termine gegengecheckt (vollständig, kein Fix nötig). help.html v328 fortgeschrieben (war seit 13.07. veraltet — MCM/VCP-Sektion neu, Aggregator-Beschreibung korrigiert: zweimal täglich statt einmal, v5.9.0 statt v5.8.1, daily_market_snapshot_us + zweiter ko-watchdog-Cron ergänzt). §7 Backlog-Punkt №19 ergänzt: Systematischer Dead-Code-/Konsistenz-Audit für index.html — Axel-Initiative nach fundreichem Session-Tag (mehrere Zufallsfunde: 4 duplizierte Renderer, toter KoMarkov-Code, 9 fehlende Cache-Buster, 2 Return-Arity-Bugs). Dreistufiger Ansatz vorgeschlagen: automatisierte Dead-Code-Erkennung (Skript, nächste Session) → systematischer Modul-Audit (calc_markov()-Muster ausweiten) → ES6-Modul-Migration (langfristig, Multi-Wochen-Projekt). Ehrlich kommuniziert: keine Vollständigkeitsgarantie möglich bei dieser Codegröße, aber faktenbasierte Fundlisten statt Bauchgefühl erreichbar. |
| 2.8 | 14.07.2026 | Backlog-Punkt №19 ergänzt um Gemini-Vollmigrationsvorschlag (Vite-Toolchain, ES6 state/api/components-Trennung, Pub/Sub-Store, HTML-Partials) — als Diskussionsbeitrag eingeordnet, KEIN Beschluss. Claude-Bewertung: technisch korrekt, aber teuerste/riskanteste Variante für ein Problem unbekannter Größe, zusätzliches Timing-Risiko mitten in UIQ Phase 0 (Track-Record-Uhr seit 02.07.). Reihenfolge bleibt: erst Audit-Fakten, dann Entscheidung über Reaktionsumfang; Vollmigration falls je gewünscht als eigene STRATEGIE.md-Entscheidung mit Zeitrahmen, nicht parallel zu Phase 0. Pub/Sub-Store-Idee isoliert als potenziell inkrementell übernehmbar vermerkt (ohne Build-Step), da informell bereits ähnlich existent (window._lastMseResult + Custom Event ko:regimeChanged aus v323 desselben Tages). |
| 3.0 | 21.07.2026 | MCM-Parität Sprint abgeschlossen: Backlog №17 ✅ ERLEDIGT (ko-aggregator v5.13.0: 4 neue Server-Faktoren ndx_breadth/intermarket_score/treasury_stress/bull_indicator in build_server_market_context(), hist_data via master["_hist_data"] injiziert). Bugfix parseFloat x/100 (ko-indicators-loader v1.3.2, split('/')[0] vor Regex — intermarket_score/bull_indicator wurden fälschlich als RISK statt CAUTION klassifiziert, axel-scanner v386). KIMI-Analyse-Reflexion: drei destillierbare Backlog-Items aus KIMI-TypeScript-Proposal ergänzt (№20 dataQuality-Flag, №21 regimeConfidence, №22 sizingMultiplier) — alle anderen KIMI-Vorschläge bewusst nicht übernommen (falsche Architektur-Voraussetzungen, nicht verfügbare Datenquellen, Phase-3-Relevanz). |
| 2.9 | 15.07.2026 | Dead-Code-/Konsistenz-Audit (Backlog №19) durchgeführt und Priorität 1-3 umgesetzt. Analyse-Skript gebaut: 557 Funktionsdefinitionen, 47 DOM-ID-Referenzen, 343 Duplikat-Fenster geprüft. Kritischster Fund: calcMarkovRegime()-Familie war komplett inline in index.html dupliziert (byte-identisch zur CDN-Version aus ko-markov.js) — die CDN-Version lief dadurch nie, klassisches Multiple-Sources-of-Truth-Risiko, wie von Gemini vorhergesagt, hier konkret nachgewiesen. Behoben (axel-scanner v330/v331, ko-modules@02644b8): Markov-Duplikat entfernt, totes updateRegimeCockpit()-Legacy-Widget entfernt (sparte einen unnötigen API-Call pro Morning Briefing), m-oil→m-oil2-Namensdrift korrigiert (WTI-Ölpreis war immer "—"), 27 tote Funktionen + 2 ungenutzte Exports entfernt (~560 Nettozeilen), Intermarket-Auto-Load-Gate in autoMakro() ergänzt (KI bekam sonst stillschweigend Platzhalter-Daten). Priorität 4 (rein kosmetische Restfunde, niedrige Dringlichkeit) im Backlog-Eintrag dokumentiert für spätere Gelegenheit. |
| 3.0 | 16.07.2026 | **Funnel-Strategie als verbindlicher Architektur-Grundsatz verankert** (Zielbild-Abschnitt §1, ergänzt Grundgesetz #1). Auslöser: Axel-Klarstellung zur Modul-Integrationsfrage (UIQ↔Refundex↔Premium-Options-Datenfluss). Kernaussage: UIQ ist bewusst broker-unabhängiger, breiter Einstiegspunkt ("Tipp-Geber für gute Trades" auch für Nicht-IBKR-Kunden) — Refundex/Premium Options sind der IBKR-spezifische Mehrwert-Hebel über Flex-Query-Integration, der einen Anreiz fürs Bleiben/Wechseln zu IBKR/CapTrader/Lynx schafft. Datenfluss-Konsequenz: Flex Query ist die autoritative externe Quelle fürs Trade-/Steuerbezogene, kein UIQ→Refundex-Export nötig oder gewünscht (ursprünglich von Claude vorgeschlagen, von Axel korrigiert). Verbindliche Architektur-Regel: UIQ darf niemals eine harte Flex-Query-/IBKR-Abhängigkeit fürs Kerngeschäft bekommen — jede broker-spezifische Tiefe (echtes Positions-Tracking, Broker-Anbindung) gehört ausschließlich in Refundex/Premium Options. Schärft die Phasengrenze Entscheiden/Bewirtschaften: UIQs Options Desk bleibt bei broker-agnostischen Strategie-Vorschlägen, Premium Options übernimmt den realen Positions-Lebenszyklus. Neue Claude-Pflicht: aktiv warnen, falls künftige UIQ-Erweiterungen in Richtung echter Positionsführung/Broker-Anbindung driften. |
| 1.3 | 08.07.2026 | Backlog-Punkte №7 (Options-Radar/Doktor — Flex-Query als Live-Risiko-Kanal, PO-Entparkungs-Kern-Feature, Suite-Kohärenz UIQ↔PO↔Refundex) und №8 (Inverse-Problem-Register — offenes Sammelregister für Flex-Query-basierte Fragen, die wir noch nicht gestellt haben) ergänzt. Beide 08.07.2026 nach Nachgespräch zum UX-Review. Kein Bau, reine Verankerung. |
| 3.2 | 01.08.2026 | **Session 01.08.2026 — DE-Modus + MCM-Parität + 3 Bugfixes.** (1) §7 Backlog-Punkt №25 (DE-Modus) als ✅ ERLEDIGT: TRADEGATE_MAP +18 verifizierte Einträge (BRKB→BRY, KO→CCC3, PG→PGG, PM→PM1, C→CIT, CSCO→CSC0, T→RHAT, TMUS→T1MU, CMCSA→CBC3, SPGI→SPG1, BX→BXD, ABNB→AB9, LULU→LUL, BIIB→BII, MO→PHM1, WM→WM2, CI→CI1, GD→GD1); TG-Premarket-Preset auf IWV-Top-100 erweitert (vorher nur TRADEGATE_MAP-Keys); Symbole live im Browser verifiziert (getTradegateSym-Test, alle 5 korrekt). (2) §7 Backlog-Punkt №17 (MCM-Parität) vollständig geschlossen: `net_liquidity` als letzter fehlender Faktor in `_MCM_SIGNAL_RULES` + `build_server_market_context()` ergänzt (ko-aggregator v5.20.0); alle 10 Kern-Faktoren + 3 Calendar-Faktoren jetzt Server↔Client-parität. Die 4 ursprünglich fehlenden Faktoren (ndx_breadth, intermarket_score, treasury_stress, bull_indicator) waren bereits seit v5.13.0 (21.07.) implementiert — nur net_liquidity fehlte noch. (3) Bugfix-Sprint: ko-trackrecord.js `export{}`-SyntaxError (v418); autoSyncOnStart 401 fehlender Auth-Header (v419); updateScoreDivergenceDisplay `divs.slice()` self-reference TypeError (v420). Frontend jetzt v420, Aggregator v5.20.0. |
| 3.1 | 30.07.2026 | §7 Backlog-Punkte №23+24 als ✅ ERLEDIGT markiert: (1) ko-prompts-registry Sprint 2 — alle KI-Call-Prompts aus index.html externalisiert (`getIntermarketPrompt`, `getOversoldPrompt`, `getMetaAnalysisPrompt`), ko-prompts.js v2.4.0, axel-scanner v414. (2) ko-indicators-registry Sprint — `STRATEGY_TO_LB` + `_lbToStrat` als Single Source of Truth in ko-prompts.js v2.5.0 (`lbKey`-Felder + `getLbKey`/`stratFromLb`/`getStratToLbMap`), axel-scanner v415. IWV Holdings CSV aktualisiert (Stand 24.07.2026, `ahsub/ko-aggregator/data/iwv_holdings.csv`). Bestandsaufnahme-Methodik bestätigt: Scope-Analyse vor Bau verhinderte nutzlosen DOM-Read-Umbau und lenkte auf das tatsächliche Modularisierungsproblem. |
| 3.5 | 05.08.2026 | **Session 05.08.2026 — Morning Briefing Coaching-Ton + Aufräum + Architektur-Entscheidung Journal.** (1) ko-prompts v2.6.0: `_getMorningPrompt` EIC auf Coaching-Sprache (Mentor-Stil, Metrik-Erklärungspflicht, Handlungshaltung je Abschnitt) umgestellt; Public-Modus: Erklär-Pflicht pro Messwert, TOP-KANDIDATEN-Begründungspflicht. API unverändert. (2) ko-ai Worker v1.9: erstmals versioniert in `workers/ko-ai.js` (SPOF §7 behoben); `max_tokens` morning 2000→3000, deep_dive 800→2500, eic 1200→2000 (Abbrüche durch Coaching-Ton v2.6 behoben). (3) help.html auf v451/Aggregator v5.28 aktualisiert: neue Sektion „Aktuelle Indikatoren v5.9–v5.28" (RS-Rank, DD, AVWAP, OB, TVA, IV-Rank, Earnings, DCE, DE-Modus, Coaching-KI, Modularisierung). (4) Backlog #26 TVA Sprint A als ✅ ERLEDIGT markiert. (5) Backlog #19 Prio-4-Restfunde vollständig bereinigt (v452): ki-dropdown-wrap 3 tote getElementById-Aufrufe, overheat-text/sektor-overheat-content OR-Fallback vereinfacht. (6) **Architektur-Entscheidung Journal-Modul**: #28 aus UIQ-Backlog herausgelöst → Refundex. DSS §0-Filtertest: Journal ist Positions-Bewirtschaftung, nicht Entscheidungs-Tool; Flex-Query-Anbindung macht es in Refundex wertvoller (P&L automatisch statt manuell). Frontend v452, ko-prompts v2.6.0 @610192d. |
| 3.6 | 07.08.2026 | §7 Backlog-Punkt №29
| 3.7 | 07.08.2026 | §7 Backlog-Punkt №30
| 3.8 | 07.08.2026 | `docs/VALIDIERUNG_META_SIGNAL.md`
| 3.9 | 07.08.2026 | §7 Backlog №31
| 4.0 | 07.08.2026 | Externe SWOT-Analyse
| 4.1 | 07.08.2026 | Backtest
| 4.2 | 07.08.2026 | Backlog №37
| 4.3 | 07.08.2026 | Backlog №38: Counterfactual Performance Engine (Was-wäre-wenn, 3 Ebenen, Trigger Q1 2027) |: OptionsCoach + OptionsDoktor — KI Options-Coaching, Lernmuster-Engine, Alleinstellungsmerkmal DACH | 2007–2026 ausgeführt: Go-Kriterium 2 ✅ ERFÜLLT (Sharpe 1,66 vs 0,63, MaxDD -23% vs -55%, Gate schützt 4/5 Krisen) | (Claude Mythos Preview) → `docs/SWOT_2026_08_07.md` v1.0; 6 Go/No-Go-Kriterien definiert; 7 Pareto-Empfehlungen; Backlog №32–36 ergänzt |: IBKR CP API — Fundamentals, Options-Chains, Earnings-Kalender, globale Indizes; Hybrid-Strategie Option C; Abgrenzung Flex Web Service vs. CP API | v1.0 erstellt: 4 Validierungsebenen (Vector-Returns, Makro-Lead-Time, Brier-Score, HMM-A/B), Entscheidungsmatrix, Zeitplan bis Feb. 2027; №29-Verweis ergänzt (regimeContext in tr:snap) | ergänzt: Makro-Regime-Trendanalyse + Meta-Signal-Architektur (5 Dimensionen: Makro/Mikro/Vektor/Breite/Universum → Meta-Signal als HMM-Input-Vektor) | ergänzt: MSE Regime-History-Flag (Übergangsvektor RECOVERING/DETERIORATING/STABLE aus mse_history) + NEUTRAL als 5. Regime — Konzeptanalyse, Datenbasis bereits vorhanden (mse_history KV), Implementierung Track-Record-getriggert (~01.10.2026). |
| 3.4 | 03.08.2026 | **Session 03.08.2026 — TVA Sprint A + DSS-Leitprinzip.** **(1)** TVA Sprint A abgeschlossen (Aggregator v5.25.0, Run #183 ✅, 711/711 Ticker): `calc_std_trend_score()` → `trendScore` (−100..+100, EMA-Stack×ADX-Konviktion); `calc_confluence_score()` → `confluenceScore` (0–100, 5 Faktoren: Trend/Momentum/Volumen/AVWAP/OB); Sigmoid in `score_short_breakdown()` (`sellProbability`, TVA f_sellProbability); AVWAP-Gate 9 in `score_long_minervini()` (`distToAvwapPct` als Support-Distanz, +15 Punkte in AVWAP-Zone). **(2) DSS-Leitprinzip als §0 in SUITE.md verankert** (verbindlich, schlägt alle anderen Abschnitte): UIQ ist ein diagnostisches Entscheidungssystem — Ob → Wie → Was (Reihenfolge ist Architektur, nicht Konvention). Filtertest für jede neue Idee: Hilft es zu entscheiden ob/wie/was gehandelt werden soll? Wenn nein: kommt nicht ins Produkt. UIQ-Erfolgsmaßstab explizit als Schutz-Versprechen, nicht Rendite-Versprechen. **(3) ML_KONZEPT.md v1.0** angelegt (`ahsub/UIQ-Suite/docs/ML_KONZEPT.md`): BN/HMM/NN als Signal-Kalibrierung im DSS-Framework, 3-Phasen-Plan (BN-Analyse Sept. 2026, MCM-HMM Okt. 2026, NN frühestens Q1 2027), Datenbasis-Constraints, Ausschlussliste. TVA_MATHLIB_ANALYSE.md um ML-Konzept-Abschnitt erweitert. Kernbotschaft: UIQ wird nicht besser durch mehr Metriken — Ziel ist Reduktion auf unabhängige Signale bei steigender Entscheidungsqualität. |
| 3.3 | 02.08.2026 | **Session 02.08.2026 — IOS-Konzept-Integration + Order Blocks + DE-Modus.** Aggregator v5.24.0, Frontend v408. **(1)** RS-Rank Score (`compute_rs_rank_score()`, v5.21.0): 6 Bedingungen analog IOS Institutional Momentum Engine, Dual-Benchmark SPY+IWM, 703/711 Ticker live. Frontend: Badge + DeepDive rs001–rs006. **(2)** Distribution Days (`compute_distribution_days()`, v5.21.0): O'Neil/IBD 25T-Lookback, SPY 7 / QQQ 9 DD = DANGER (02.08.2026), Tearsheet-Warnblock. **(3)** Anchored VWAP (`compute_anchored_vwap()`, v5.22.0): EWMA nach Zeiierman, Anker = 52W-Tief, α=1−e^(−ln(2)/20), ETF/Krypto-gefiltert (v5.23.0). Frontend: Badge ⚡🔥⚓⚠ + DeepDive-Block + KI-Prompt. **(4)** Minervini Sigmoid (v5.23.0): TVA MathLibrary `f_buyProbability`-Konzept, `s=100/(1+e^(−0.06×(raw−50)))`. **(5)** Order Block Detector (`compute_orderblocks()`, v5.24.0): Hybrid Zeiierman+BigBeluga+Flux, 17 KV-Felder, 507/711 Ticker live, 12 CSP-Confluence-Kandidaten (AVWAP+OB). **(6)** DE-Modus: TG-Delta-Badge `🇩🇪 TG +1.23%` (grün/rot), TRADEGATE_MAP +25 Einträge (IWV Top-100 ~96% abgedeckt). **(7) TVA MathLibrary Sprint A vorgemerkt** (Backlog №26, s.u.): `f_stdTrendScore`, `f_marketRegime`, `f_chopIndex`, `f_sellProbability` — Referenzdokument in `docs/TVA_MATHLIB_ANALYSE.md`, Python-Port-Snippets vorhanden. Sofort umsetzbar sobald Zeit. |
