# Projektstatus – Revision 7V-5-1 (Stand: siehe Datum letzter Commit)

## Kontext

Alexander ist Produktionsleiter bei einem automotive-zertifizierten
(IATF 16949) Kunststoff-Spritzguss-Unternehmen (Kienbacher). Er überarbeitet
gemeinsam mit Claude die QM-Verfahrensanweisung „Auftragsabwicklung in der
Produktion" (Dok. 7V-5-1, Version k → l), um sie an den aktuellen
Organisationszustand anzupassen und die IATF-16949-Konformität sicherzustellen.

## Methodik / Vorgehen

- **Organisierendes Prinzip: AKV** (Aufgaben / Kompetenzen / Verantwortung)
  - **Verantwortung** = wofür wird die Person am Ergebnis gemessen (Rechenschaft)
  - **Aufgaben** = was ist regelmäßig zu tun (Tätigkeiten)
  - **Kompetenzen/Befugnisse** = was darf eigenständig entschieden/angeordnet werden
  - Ein Punkt kann in mehreren Spalten stehen (z. B. wenn dieselbe Person entscheidet
    UND operativ mitwirkt – siehe Beispiel „ungeplante Kapazitätsmaßnahmen").
- **Zusätzliche Themenfelder** (nicht als eigene Matrix-Spalte, sondern als inhaltliche
  Ergänzung *innerhalb* der drei AKV-Spalten – **Option B**, siehe Entscheidung):
  - **Führung**: klassische Personalführung (Zielvereinbarung, Feedback, Entwicklung,
    Konfliktmanagement, Vorbildfunktion) – gilt für alle Führungsrollen
  - **Außensicht**: nur bei der Rolle **Produktionsleiter** – Repräsentation,
    Schnittstelle nach außen/oben. Bei nachgelagerten Rollen (z. B. Schichtführer) NICHT relevant.
  - **Sicherheit**: Arbeitssicherheit, gesetzliche Pflichten (z. B. ASchG)
  - **Umwelt**: Umweltbewusstsein, Ressourcenschonung
- **Vorgehensweise in der Diskussion**: sehr langsam, Punkt für Punkt aus der
  bestehenden Liste (Version k), nichts überspringen, Rückfragen stellen statt
  raten, unternehmensspezifische Begriffe klären bevor sie ins Dokument kommen.
- Alexander ergänzt nach dem gemeinsamen Grobentwurf noch weitere
  unternehmensspezifische Details selbst.
- **Grundsatz: Keine namentliche Nennung von Stelleninhabern.** Ein
  QM-Dokument beschreibt Rollen/Funktionen, nicht Personen – auch wenn
  eine Position aktuell eindeutig einer bestimmten Person zugeordnet
  ist (z. B. zur Klärung im Organigramm), wird das im Dokument nicht
  namentlich festgehalten.
- **Grundsatz: Keine variablen, organisatorischen Detailangaben im
  Dokument** (z. B. Anzahl Mitarbeiter/Teamgröße, prozentuale
  Aufteilung von Ressourcen auf Rollen, konkrete Kennzahlen-Zielwerte
  wie OEE/MTBF/MTTR-Sollwerte). Solche Angaben ändern sich erfahrungs-
  gemäß häufig und würden bei jeder Änderung eine Dokumentrevision
  erfordern. Das Dokument ist als Prozess-/Verfahrensanweisung zu
  schreiben (Abläufe, Rollen, AKV, Prozesse, Input-/Output-Faktoren),
  orientiert an IATF 16949/ISO 9001 und
  Prozessmanagement-Grundmodellen (Turtle-Diagramm, Ishikawa/
  Fischgrät). Die **Kompetenz**, bestimmte Kennzahlen/Zielwerte
  festzulegen, bleibt im Dokument (AKV-Aussage); die **konkreten
  Zahlenwerte selbst** nicht.
- **Grundsatz: Bei jeder Rollenzuordnung in Verfahrensbeschreibungen
  (7.5.4) müssen alle bereits bestehenden Rollen gegengeprüft werden**
  (nicht nur die naheliegendste), um Widersprüche zu bereits
  bestehenden AKV-Inhalten zu vermeiden. Konkreter Fund: "Einsteller/
  Rüster" wurde zunächst fälschlich als Widerspruch zu
  `SCHICHTFUEHRER.md` eingeschätzt, bis die Gegenprüfung aller Rollen
  zeigte, dass es sich um eine neue, unterstellte Fachrolle handelt
  (siehe `EINSTELLER_RUESTER.md`).
- **Grundsatz: Alte Rollen-Abkürzungen/-namen aus Version k nie
  automatisch durch eine umbenannte Nachfolgerolle ersetzen.** Da oft
  mehrere Nachfolgerollen infrage kommen (z. B. "AV" könnte Digitale
  Prozessentwicklung & Lean Management, Produktionsplanung und
  -steuerung, oder Prozesstechnik und Bemusterung sein), muss vor jeder
  Ersetzung nachgefragt werden, welche Rolle inhaltlich tatsächlich
  gemeint ist.
- **Grundsatz: Pro eigenständigem Verfahren exakt eine Anweisung, nie
  eine unbestimmte Mehrzahl.** Gehören mehrere Tätigkeiten zum selben
  Verfahren, bekommen sie eine gemeinsame Anweisung; nur inhaltlich
  wirklich getrennte Verfahren bekommen jeweils eine eigene. Dieses
  Prinzip gilt für alle Verweise auf (noch zu schaffende oder
  bestehende) weitere Anweisungen im gesamten Dokument.
- **Grundsatz: Jede Rolle muss für sich allein lesbar und vollständig
  sein.** Verweise der Art „siehe Rolle X" sind nur zwischen Rollen
  zulässig, die strukturell eine gemeinsame Basis teilen (z. B. die
  Teamleitungen untereinander über `FUEHRUNG_HAUPTPROZESS.md`/
  `FUEHRUNG_UNTERSTUETZUNGSPROZESSE.md`). Für alle anderen Rollen
  (z. B. PQB ist keine Teamleitungsfunktion) muss der eigene AKV-Anteil
  eines gemeinsamen Prozesses (z. B. Sperrentscheidung) **vollständig
  in der eigenen Rollenbeschreibung ausformuliert** werden, auch wenn
  eine andere Rolle denselben Prozess aus ihrer Sicht ebenfalls
  beschreibt.
- **Arbeitsregel SharePoint-Sync (Token-/Zeit-Effizienz):** Inhaltliche
  Arbeit läuft laufend in den `notes/*.md`-Dateien (günstig, reiner Text);
  `scripts/build.js` und das Word-Dokument in `working/*.docx` werden
  NICHT automatisch nach jeder einzelnen Ergänzung neu generiert. Ein
  Neu-Generieren von `working/*.docx` sowie ein Re-Upload zum SharePoint
  (Ordner „Claude Dateien") erfolgen nur auf explizite Anfrage von
  Alexander („ändere das DOC am SharePoint" o. ä.) — Grund: der Upload
  einer Binärdatei (.docx) erfordert eine vollständige Base64-Übertragung
  des gesamten Dateiinhalts und ist dadurch pro Vorgang token-/zeitintensiv,
  unabhängig vom Umfang der einzelnen inhaltlichen Änderung.

## Bearbeitungsstand

| Rolle (Dok. 7.5.3.x) | Status |
|---|---|
| 1 Produktionsleiter | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–14 + Vertretung), siehe `PRODUKTIONSLEITER.md` — noch nicht in `working/*.docx` eingearbeitet |
| 2 Schichtführer → **Teamleitung Spritzguss-Produktion (Schichtführer)** (Umbenennung zur eindeutigen Klarstellung, analog zu den anderen Teamleitungsfunktionen) | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–8), siehe `SCHICHTFUEHRER.md` — noch nicht in `working/*.docx` eingearbeitet |
| 3 Maschinenpersonal (Werker) → **Werker** (Sammelbegriff für Maschinenpersonal, Montage- und Endfertigungspersonal) | ✅ Inhaltlich fertig abgestimmt (Themenblock 1, gilt identisch für alle drei Bereiche), siehe `WERKER.md` |
| 4 Fertigung Montage → **Teamleitung Montage** | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–4), siehe `MONTAGE.md` |
| 5 Boxenbauer | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–2), siehe `BOXENBAUER.md` |
| 6 Produktionslogistiker | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–3), siehe `PRODUKTIONSLOGISTIKER.md` |
| 7 Produktionsplanung → **Produktionsplanung und -steuerung** (Umbenennung) | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–4), siehe `PRODUKTIONSPLANUNG.md` |
| 8 Arbeitsvorbereitung → **Digitale Prozessentwicklung & Lean Management** (Umbenennung + inhaltliche Neuausrichtung) | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–6), siehe `DIGITALE_PROZESSENTWICKLUNG.md` |
| 9 Qualitätsprüfer/in (PQB) | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–5), siehe `PQB.md` (Verhältnis zu neuer Rolle „QS" bereits geklärt, siehe OFFENE_ROLLEN.md) |
| 10 Lager (Materialvorbereitung) → **Teamleitung Lager** | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–7), siehe `LAGER.md` |
| 11 Alle Mitarbeiter | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–5), siehe `ALLE_MITARBEITER.md` |
| **NEU: Produktionskoordination (Organisation/Personal)** | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–2), siehe `PRODUKTIONSKOORDINATION.md` |
| **NEU: Prozesstechnik und Bemusterung** | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–4), siehe `PROZESSTECHNIK_BEMUSTERUNG.md` |
| **NEU: QS (Qualitätssicherung Produktion)** | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–5), siehe `QS.md` |
| **NEU: Endfertigung** (Bereich, geführt durch Teamleitung Endfertigung = Produktionskoordination) | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–2), siehe `ENDFERTIGUNG.md` |
| **NEU: Automatisierung** | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–4), siehe `AUTOMATISIERUNG.md` |
| **NEU: Einsteller/Rüster** | ✅ Inhaltlich fertig abgestimmt (Themenblöcke 1–2), siehe `EINSTELLER_RUESTER.md` |
| **NEU: Teamleitung Instandhaltung** | ✅ inhaltlich fertig abgestimmt (IATF 16949 §8.5.1.5), siehe `INSTANDHALTUNG.md` |
| **NEU: Teamleitung Werkzeugbau** | ✅ inhaltlich fertig abgestimmt (IATF 16949 §8.5.1.6/§8.5.3.1), siehe `WERKZEUGBAU.md` |

Details zu den neuen/umbenannten Rollen: siehe `OFFENE_ROLLEN.md`.

### Gruppierung der Führungsrollen (Teamleiter)

Um Doppelungen zu vermeiden, werden die Teamleitungsfunktionen nicht einzeln
und unabhängig voneinander ausgearbeitet, sondern in zwei Gruppen mit
jeweils gemeinsamer AKV-Basis (Turtle-Diagramm-Logik: Hauptprozess = Input-
Bereitstellung/Transformation/Output-Versand; Unterstützungsprozess =
Ressourcen-Bereitstellung „Mit was"):

- **Hauptprozess** (`FUEHRUNG_HAUPTPROZESS.md`): Teamleitung Lager,
  Teamleitung Spritzguss-Produktion (Schichtführer), Teamleitung Montage,
  Teamleitung Endfertigung
- **Unterstützungsprozesse** (`FUEHRUNG_UNTERSTUETZUNGSPROZESSE.md`):
  Teamleitung Instandhaltung, Teamleitung Werkzeugbau

Reihenfolge: gemeinsame AKV-Basis Hauptprozess ✅ erarbeitet (abgeleitet aus
Schichtführer), danach Montage/Endfertigung/Lager, danach die Gruppe
Unterstützungsprozesse.

## Nächster konkreter Schritt

Rolle **Produktionsleiter** ist inhaltlich vollständig abgestimmt
(Themenblöcke 1–14 + Abschnitt „Vertretung", siehe PRODUKTIONSLEITER.md).

**Teamleitung Spritzguss-Produktion (Schichtführer)** ist inhaltlich
vollständig abgestimmt: allgemeine AKV-Punkte in `FUEHRUNG_HAUPTPROZESS.md`
(Themenblöcke A–H) verallgemeinert, `SCHICHTFUEHRER.md` enthält nur noch
die Spritzguss-spezifischen Ausprägungen (Themenblöcke 1, 6, 8) sowie die
schichtspezifische Besonderheit Schichtübergabe (Themenblock 9).

Beide Rollen noch nicht in `working/*.docx` eingearbeitet.

**Teamleitung Montage** ist inhaltlich vollständig abgestimmt (Themenblöcke
1–4, siehe `MONTAGE.md`); Themenblock C in `FUEHRUNG_HAUPTPROZESS.md`
wurde um die Rückmeldung fehlerhafter Kaufteile ergänzt.

**Teamleitung Endfertigung** ist inhaltlich vollständig abgestimmt
(Themenblöcke 1–2, siehe `ENDFERTIGUNG.md`).

**Teamleitung Lager** ist inhaltlich vollständig abgestimmt (Themenblöcke
1–7, siehe `LAGER.md`) — damit ist die Gruppe **Führungsrollen im
Hauptprozess** vollständig abgearbeitet.

Gruppe **Unterstützungsprozesse**: **Teamleitung Werkzeugbau** ist
inhaltlich fertig abgestimmt, inkl. Umgang mit Kundenwerkzeugen gemäß
IATF 16949 §8.5.3.1 (Kennzeichnung, FOSS-Dokumentation,
Fremdzugriffsschutz, Kundeninformation bei Verlust/Beschädigung/
Nichteignung, Kostenfreigabe bei Schusszahl-Erreichung — siehe
`WERKZEUGBAU.md`). **Teamleitung Instandhaltung** ist ebenfalls
inhaltlich fertig abgestimmt, inkl. Ersatzteilhaltung und Abgrenzung zu
Fremdfirmen gemäß IATF 16949 §8.5.1.5 (siehe `INSTANDHALTUNG.md`). Damit
ist die Gruppe **Unterstützungsprozesse** vollständig abgearbeitet.

**Produktionskoordination** (Personalunion mit Teamleitung Endfertigung,
Vertretung des Produktionsleiters Bereich Organisation/Personal) ist
inhaltlich fertig abgestimmt (siehe `PRODUKTIONSKOORDINATION.md`).

**Maschinenpersonal (Werker)** ist inhaltlich fertig abgestimmt (siehe
`WERKER.md`).

Alexander hat entschieden, zunächst die übrigen **einfacheren Rollen ohne
Vertretungsbezug** durchzugehen: Boxenbauer, Produktionslogistiker,
Produktionsplanung, Digitale Prozessentwicklung & Lean Management, PQB,
Alle Mitarbeiter, Automatisierung. Danach folgen **Prozesstechnik und
Bemusterung** sowie **QS (Qualitätssicherung Produktion)** (Teil der
Vertretungsstruktur des Produktionsleiters, siehe `OFFENE_ROLLEN.md`).

**Boxenbauer** ist inhaltlich fertig abgestimmt (siehe `BOXENBAUER.md`).

**Produktionslogistiker** ist inhaltlich fertig abgestimmt (siehe
`PRODUKTIONSLOGISTIKER.md`).

**Produktionsplanung und -steuerung** ist inhaltlich fertig abgestimmt
(siehe `PRODUKTIONSPLANUNG.md`).

**Digitale Prozessentwicklung & Lean Management** ist inhaltlich fertig
abgestimmt (siehe `DIGITALE_PROZESSENTWICKLUNG.md`).

**Qualitätsprüfer/in (PQB)** und **Alle Mitarbeiter** sind inhaltlich
fertig abgestimmt (siehe `PQB.md`, `ALLE_MITARBEITER.md`).

**Automatisierung** ist inhaltlich fertig abgestimmt (siehe
`AUTOMATISIERUNG.md`). Damit sind alle "einfacheren Rollen ohne
Vertretungsbezug" abgearbeitet.

**Prozesstechnik und Bemusterung** und **QS (Qualitätssicherung
Produktion)** sind inhaltlich fertig abgestimmt (siehe
`PROZESSTECHNIK_BEMUSTERUNG.md`, `QS.md`). Damit ist jede identifizierte
Rolle aus `OFFENE_ROLLEN.md` mindestens im Erstentwurf ausgearbeitet —
**alle Rollen des Dokuments haben jetzt einen inhaltlichen Stand.**

**Verbleibende offene Punkte:**
- `WERKZEUGBAU.md`: ✅ vollständig abgeschlossen (Rollenstruktur,
  Werkzeug-/Betriebsmittelmanagement inkl. Wartungsstrategie via
  Soll-/Ist-Schusszahlen und LCST/Betriebsmittelstatus-Sperrmechanismus,
  Umgang mit Kundenwerkzeugen)
- `INSTANDHALTUNG.md`: ✅ vollständig abgeschlossen (Ersatzteilhaltung
  inkl. Kleinmateriallager/FOSS-Bestandsführung, Abgrenzung zu
  Fremdfirmen bei Infrastrukturthemen, Dokumentation via FOSS-
  Objektstammdaten mit zyklischen Wartungszeitpunkten) — Teamgröße und
  konkrete Kennzahlen-/Fristen-Zahlenwerte bewusst NICHT Teil des
  Dokuments, siehe Methodik-Grundsatz unten
- `PRODUKTIONSKOORDINATION.md`: ✅ vollständig abgeschlossen (Alexander
  hat bestätigt, dass es beim bisherigen Stand bleibt)

**Damit sind alle betriebsspezifischen Ergänzungspunkte
(Werkzeugbau, Instandhaltung, Produktionskoordination) abgeschlossen —
jede Rolle des Dokuments hat jetzt einen vollständig abgestimmten
inhaltlichen Stand.**

- **Gliederung ergänzt um drei neue Abschnitte** (ISO 9001/IATF-konforme
  Standardgliederung einer Verfahrensanweisung; Änderungshistorie
  bewusst weggelassen):
  - ✅ **Mitgeltende Unterlagen** — fertig, siehe
    `MITGELTENDE_UNTERLAGEN.md` (generische Formulierung nach
    Prozesskategorie: Kern-/Führungs-/Unterstützungsprozesse, keine
    konkreten Dokumentnummern)
  - ✅ **Aufzeichnungen (Records)** — fertig, siehe
    `AUFZEICHNUNGEN.md`
  - ✅ **Begriffe/Abkürzungen** — fertig, siehe
    `BEGRIFFE_ABKUERZUNGEN.md`. Auswahlkriterium: firmenspezifisch
    oder dokumentspezifische Verwechslungsgefahr/Zuspitzung (z. B. PT
    vs. Prozesstechnik und Bemusterung; QMB/QS/PQB-Abgrenzung) —
    allgemeingültige, fachüblich bekannte Abkürzungen ohne
    dokumentspezifische Zuspitzung (z. B. ASchG, AKV) bewusst
    ausgeschlossen
- `scripts/build.js`/`working/*.docx`: ✅ komplett auf aktuellen
  Notizen-Stand neu aufgebaut (alle 19 Rollen, 7.5.1/7.5.2/7.5.4, drei
  neue Abschnitte) — siehe Meilenstein „Markup-Review" unten für den
  seither laufenden Korrekturdurchgang
- **Meilenstein „Markup-Review" (Alexander liest das generierte
  working/*.docx selbst durch und markiert/schickt Korrekturen
  einzeln):** ✅ Durchgang laut Alexander abgeschlossen
  ("Ich glaube wir sind durch"). Dabei u. a. korrigiert:
  - mehrfach dieselbe falsche QMB-Zuordnung (keine Korrespondenzfunktion
    auf Schicht-/Team-Ebene) in Produktionsleiter Themenblock 5,
    Themenblock J, QS Themenblock 4, OFFENE_ROLLEN.md
  - Teamleitung Lager: organisatorisch dem Abteilungsleiter SCM/Logistik
    unterstellt, nicht dem Produktionsleiter (Ausnahme in Themenblock D
    und Teamleiter-Begriffsdefinition ergänzt)
  - Produktionskoordination fälschlich als eigene Teamleitungsfunktion
    bezeichnet (Endfertigung) korrigiert
  - Werkzeugbau: fehlerhafte/falsch zugeordnete Punkte entfernt
    (Rüst-/Werkzeugwechselprozesse gehört zu Einsteller/Rüster,
    Dokumentation von Werkzeugänderungen gehört zu Produkt-/
    Projekttechnik), Kundenwerkzeug-Kennzeichnung um RFID/NFC/QR-Codes
    ergänzt, Kundeninformation bei Schäden korrigiert (läuft über
    Produkt-/Projekttechnik, nicht direkt durch Werkzeugbau)
  - interne Meta-Hinweise (Verweis auf notes/*.md, ENTWURF-Zwischenstand-
    Fußzeile) aus dem Dokumentinhalt entfernt — ein freigegebenes
    QM-Dokument stellt eine gültige Vorgabe dar, keinen Zwischenstand
  - 7.5.4-Einleitung erstmals reviewt: undefinierter Begriff
    „Produktdatenblätter" und nicht existierender Flow-Chart-Verweis
    entfernt
  - 7.5.4.1.1 Grobplanung: neue Rolle **Logistikplanung** eingeführt
    (eigene Planungsfunktion innerhalb SCM/Logistik, prüft
    Kundenbestellungen auf terminliche Machbarkeit vor FOSS-Übergabe)
  - diverse überfüllte Aufzählungspunkte gegliedert (Instandhaltung
    Ersatzteilhaltung, Werkzeugbau Verschleißteile-Management),
    Formulierungen präzisiert, exakte App-Menülabels entfernt
  - gesamtes Dokument auf Blocksatz umgestellt
  - Produktionslogistiker: Stammdatenpflege-Mitwirkung ergänzt
- Ein zweiter Durchgang über alle Rollen (Review/Konsistenzprüfung,
  Formulierungen) ist mit diesem Markup-Review-Durchgang erfolgt
- **Review des bisher unveränderten Original-Rohtexts** (7.5.1 Ziel,
  7.5.2 Geltungsbereich, 7.5.4 Verfahren) — **✅ vollständig
  abgeschlossen.** 7.5.1/7.5.2 siehe `ZIEL_GELTUNGSBEREICH.md` (inkl.
  Vorgänger-/Nachfolgeprozess-Herleitung); 7.5.4.1.1–7.5.4.6 siehe
  `VERFAHREN_7_5_4.md`. Dabei u. a. "Interner Reklamationskoordinator"
  aufgelöst (keine eigene Rolle, Ablauf über QMB→Produktionsleiter mit
  QS-Unterstützung bei extern relevanten Reklamationen geklärt) und
  neue Rolle **Einsteller/Rüster** entdeckt und ausgearbeitet (siehe
  `EINSTELLER_RUESTER.md`). Damit hat jetzt **jeder Abschnitt des
  gesamten Dokuments** (7.5.1–7.5.4, alle Rollen in 7.5.3, plus die
  drei neuen Abschnitte Mitgeltende Unterlagen/Aufzeichnungen/Begriffe)
  einen überarbeiteten, abgestimmten Stand. Im Zuge von 7.5.4.4 neue Rolle **Einsteller/
  Rüster** entdeckt und ausgearbeitet (siehe `EINSTELLER_RUESTER.md`) —
  Fachpersonal unterstellt der Teamleitung Spritzguss-Produktion,
  zuständig für Werkzeugeinbau/-transport und Grundeinstellung. Enthält u. a. veraltete
  Begriffe, eine nie besprochene Rolle ("interner
  Reklamationskoordinator") und alte interne Dokumentcodes
  ("7A-51-3", "6A-32-1")
- **Künftig zu schaffende Anweisungen (außerhalb dieses Dokuments,
  jeweils genau eine pro Verfahren):**
  - Anweisung zur Feinplanung (inkl. Personaleinsatzplanung/
    Mitarbeiterqualifikationsmatrix-Abgleich) — siehe
    `VERFAHREN_7_5_4.md`, 7.5.4.2

## Abgeleitete Dokumente: Stellen-/Rollenbeschreibungen (PQB, QS)

Eigener Arbeitsstrang, parallel zur Verfahrensanweisung 7V-5-1 entstanden
(~30 Commits), bisher **nicht** in diesem Status vermerkt gewesen — hiermit
nachgetragen.

- **Grundsatz (von Alexander festgelegt): Stellen-/Rollenbeschreibungen sind
  abgeleitete Dokumente aus der Verfahrensanweisung 7V-5-1 und dürfen
  inhaltlich/strukturell nicht mit ihr vermischt werden.** Sie bleiben
  eigenständige Dokumente in `working/*.docx`, werden nicht Teil von
  `7V-5-1_Auftragsabwicklung_Produktion_ENTWURF.docx` und nicht über
  `scripts/build.js` mitgeneriert. Jedes der vier Dokumente markiert sich
  selbst entsprechend als „Arbeitsentwurf — noch nicht Teil der
  Verfahrensanweisung 7V-5-1".
- **Zwei Dokumenttypen pro Rolle**, auf Basis der jeweiligen `notes/*.md`:
  - **Rollenbeschreibung** = druckfertige Arbeitsliste (Grundsätzliches,
    Aufgaben, Verantwortlichkeit/Kompetenz) ohne Qualifikationsteil
  - **Stellenbeschreibung** = dieselbe inhaltliche Basis, zusätzlich um
    Qualifikationen/Kompetenzen/Mindestanforderungen ergänzt
- **Stand je Rolle:**
  - **QS**: ✅ Stellenbeschreibung — Qualifikationen/Kompetenzen/
    Mindestanforderungen von Alexander bestätigt (inkl. Ergänzung „Kenntnis
    aller Bauteile"). Rollenbeschreibung als separate, druckbare Arbeitsliste
    erstellt und schrittweise um ~20 Einzelpunkte „von AIDA" ergänzt
    (u. a. Rückstellmusterkontrolle, Qualifikationsmatrix/MA-Schulungen,
    Sperrlager-Kontrolle, Buchungscode-Kontrolle, Schichtlogbuch-Kontrolle);
    nach Refactor der `QS.md`-Basis neu generiert.
  - **PQB**: 🔶 Rollen- und Stellenbeschreibung erstellt (Basis: `PQB.md`),
    bisher **keine** gesonderte Bestätigung/Review durch Alexander
    dokumentiert (im Unterschied zu QS) — bei Bedarf gegenprüfen.
- Dateien: `working/QS_Rollenbeschreibung_Arbeitsentwurf.docx`,
  `working/QS_Stellenbeschreibung_Arbeitsentwurf.docx`,
  `working/PQB_Rollenbeschreibung_Arbeitsentwurf.docx`,
  `working/PQB_Stellenbeschreibung_Arbeitsentwurf.docx`
- **Offen:** ob/wie dieser Arbeitsstrang auf weitere Rollen ausgeweitet wird,
  ist noch nicht entschieden.

## Bereits geklärte, generelle Struktur-Entscheidungen

- **QS-Korrespondenzstruktur** (korrigiert — **QMB hat keine
  Korrespondenzfunktion auf Schicht-/Team-Ebene**, dieser frühere Ansatz
  wurde im Markup-Review mehrfach als Fehler identifiziert und
  durchgängig bereinigt, siehe Meilenstein unten):
  - Schicht-/Team-Ebene: Teamleitung ↔ **PQB**
  - Gesamtheitliche Ebene: Produktionsleitung ↔ **QS (Qualitätssicherung Produktion)**
  - Ablauf bei Korrekturmaßnahmen: QS stellt Bedarf fest → Produktionsleitung
    entscheidet über konkrete Maßnahme → QS prüft Wirksamkeit und gibt frei
    (z. B. Entsperren von Teilen/Prozessen). Damit ist ein Vier-Augen-Prinzip
    zwischen Produktions- und Qualitätsseite auf beiden Ebenen etabliert.
  - **QMB** hat in diesem internen Ablauf keine Rolle — vertritt
    ausschließlich extern (Kunden, Lieferanten, Netzwerkpartner) und
    tritt intern nur über den Produktionsleiter in Erscheinung
    (8D-Beauftragung bei externer Reklamationsrelevanz, siehe
    PRODUKTIONSLEITER.md Themenblock 5/8)
- **Dreiteilige Vertretungsstruktur des Produktionsleiters** (siehe OFFENE_ROLLEN.md
  für Details der einzelnen Vertretungsfunktionen):
  1. Organisation/Personal → Produktionskoordination
  2. Technik → Prozesstechnik und Bemusterung
  3. Qualität → QS Produktion (bewusst AUSSERHALB der Produktionsabteilung
     angesiedelt — 4-Augen-Prinzip)

### Organisationsteam (Stabsfunktionen des Produktionsleiters)

Stabsfunktionen, die dem Produktionsleiter zuarbeiten (im Unterschied zu
den operativen Teamleitungen im Haupt-/Unterstützungsprozess), gegliedert
in zwei Ebenen:

- **Ebene A – Vertretungsfunktionen** (mit Eskalations-/
  Entscheidungsbefugnis bei Abwesenheit des Produktionsleiters; entspricht
  der dreiteiligen Vertretungsstruktur):
  - Produktionskoordination (Organisation/Personal)
  - Prozesstechnik und Bemusterung (Technik)
  - QS – Qualitätssicherung Produktion (Qualität); **Besonderheit:** Der
    Produktionsleiter hat **keine Weisungsbefugnis gegenüber QS**
    (bewusst organisatorisch außerhalb der Produktionsabteilung
    angesiedelt, 4-Augen-Prinzip; QS ist organisatorisch der
    Qualitätsabteilung zugeordnet). Umgekehrt hat QS **fachliche
    Weisungsbefugnis gegenüber dem Produktionsleiter in Q-Themen**
    (spätestens über den QMB durchsetzbar). **QMB ist eine
    Abteilungsleiter-Funktion, gleichrangig mit dem Produktionsleiter**
    (nicht nur eine Stabsstelle).
- **Ebene B – unterstützende Fachfunktionen** (keine formale
  Vertretungsbefugnis):
  - **Produktionsplanung und -steuerung** — Sonderstellung: funktional
    allen anderen vorgelagert, zeitliche Taktgeber-Funktion ("Gehirn der
    Produktion"); niemand führt etwas zeitlich unabhängig von dieser
    Instanz durch, auch relevant für Personalkapazitäten
  - Digitale Prozessentwicklung & Lean Management

**Automatisierung** gehört NICHT zum Organisationsteam, sondern
konzeptionell zur Gruppe Unterstützungsprozesse (neben Werkzeugbau,
Instandhaltung) — ähnliche Logik der Ressourcen-/Technikbereitstellung;
zusätzlich enge Vernetzung mit Prozesstechnik und Bemusterung bei
Neuprojekten/Änderungen (technisch prozessgestaltend).

## Weitere Notizen

- `ABGLEICH_7V-3-1_N_UND_BEGRIFFE.md`: von Alexander bestätigte Begriffe (12.11.2026), offene Unstimmigkeiten zwischen 7V-5-1 und 7V-3-1 Vers. N, Checkliste „Übernahme in die Serie“.
- `working/IMH_-_6_Vers._N_Aenderungen_Bruehl.docx` und `working/6V-1-1_Vers_F_Aenderungen_Bruehl.docx` (Ausgangsfassungen in `source/`, Skripte `scripts/imh6_aendern.py`, `scripts/6v11_aendern.py`): Änderungen mit Änderungsverfolgung zur jährlichen Unterweisung über gefährliche Arbeitsstoffe und PSA (ASchG § 14) und zur PSA-Ausgabe, Stand 11.11.2026, zur Freigabe bei der LTG HRM. Entstanden im Projekt Unterweisung Gefahrstoffe/PSA (privates Repo `Kienbacher-intern`). Offen: Beide Entwürfe weisen Planung (Fälligkeit in BMD PI) und Dokumentation der LTG HRM zu; inzwischen legen die unterweisenden Führungskräfte die Formulare selbst in DocuWare ab und HR ist nicht beteiligt. Klärung derzeit zurückgestellt.
- **Freigabefassungen (16.11.2026)** für Karl Heinz Sixtl: `working/IMH-6_Management_der_Ressourcen_Vers_O.docx` und `working/6V-1-1_Kompetenz_Schulung_und_Bewusstsein_Vers_G_inkl._Cyber_Security.docx`. Alle Änderungen übernommen (ohne Kennzeichnung), Kommentar und gelbe Markierungen entfernt, Version N→O bzw. F→G, Datum 16.11.2026. Formfehler behoben: IMH 6 Gesamtseitenzahl war fest „6“ (jetzt Feld), Inhaltsverzeichnis an die Überschriften angeglichen (u. a. „6.6“→„6.8 Mitgeltende Dokumente“, 6.3.5 ergänzt), Überschrift „4.6“→„6.3.5“, „DocuWare“ einheitlich; 6V-1-1 „Engage“ im Flussdiagramm entfernt, Kopfzeile „Management der Ressourcen“, „B.)/C.)“→„B)/C)“, Überschrift 6.2.4 c) „Bewusstseinsbildung“ (statt „Bewusstseinsergänzung“); Dateiname nach bisherigem Muster. „Erstellt/geändert“ bleibt HRM (Änderung im Auftrag). Skripte: `scripts/freigabefassung.py`, `scripts/formfehler.py`.
- **Nachbesserung Freigabefassungen (17.11.2026):** Seitliche Striche (gezeichnete Linien als Änderungsmarkierung) in beiden Dokumenten entfernt (IMH 6: 9, 6V-1-1: 20). IMH 6: gehäufte Leerabsätze auf höchstens einen reduziert, Leerabsätze vor Seitenumbrüchen entfernt; dadurch keine leere Seite mehr nach dem Inhaltsverzeichnis, jetzt 11 Seiten. Text unverändert (geprüft). Das Notfall-Diagramm (6.3.3) passt nicht mehr auf Seite 6 und beginnt deshalb auf Seite 7. Skript: `scripts/striche_und_abstaende.py`.
- `WARTUNG_INSTANDHALTUNG.md` (30.11.2026): neues Thema Wartung und Instandhaltung inkl. kritischer Infrastruktur, Sensoren (Prüfmittel bleiben im Q-Bereich). Normzuordnung ISO 9001/IATF 16949, betroffene Dokumente, Vorschlag neue VA. Versionsabgleich mit der gültigen Dokumentenliste Rev. Q (`N:\QM-System`) am 30.11.2026 erledigt: IMH 7 gilt in Vers. S, der 6-/4-Augen-Widerspruch ist dort behoben, übrige Befunde bleiben. Nächster Schritt: Ausgangsfassungen nach `source/`, dann Prozessänderungen mit Alexander klären.
- **Freigabestand IMH 6 / 6V-1-1 (geprüft 30.11.2026):** IMH 6 wurde mit dem Inhalt der Repo-Fassung `working/IMH-6_Management_der_Ressourcen_Vers_O.docx` veröffentlicht, aber ohne neue Version. **Gültig ist IMH 6 Vers. N vom 16.11.2026** (11 Seiten, so auch in der Dokumentenliste Rev. Q). Ein Wortvergleich mit dem PDF auf `N:\QM-System\QMH-ungültige Fassung Übergabe DW` zeigt keinen inhaltlichen Unterschied, nur Fußzeile N statt O. Die vorherige Vers. N vom 06.11.2026 (`source/IMH_-_6_Vers._N_.docx`, 6 Seiten) ist damit überholt. Die nächste Revision von IMH 6 bekommt den Buchstaben O. 6V-1-1 ist als Vers. G (16.11.2026) freigegeben.
- `VA_BETRIEBSMITTEL.md` (02.12.2026): Festlegung mit Alexander, eine VA für Bereitstellung und Instandhaltung aller Betriebsmittel (Maschinen, Anlagen, Infrastruktur, Werkzeuge) in drei Teilen; 7V-5-2 wird zurückgezogen, neue Werkzeuge gehören in die Serienvorbereitung. Gliederung mit Normbezug, Bestand und offenen Fragen je Abschnitt angelegt, Klärung läuft Punkt für Punkt.
