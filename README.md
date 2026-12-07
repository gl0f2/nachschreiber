## Programmausgabe

```text
Nachschreiber 0.8.7
===================

✓ Schoolmanager-Lehrkräfte insgesamt: 189
✓ Mit regulärem Unterricht A/B:       101
✓ Mit SchoolPublisher-Karteikarte:    93
✓ Manuell ausgeschlossen:             6
✓ Manuell zusätzlich aufgenommen:     0
✓ Im aktuellen Aufsichtspool:         87

Manuell ausgeschlossen:
  BURK     Claudia Burkhardt [schulleitung_befreit]
  FZ       Simon Fezer [schulleitung]
  KNL      Matthias Kunle [schulleitung]
  NOC      Matthieu Nocher [kv_kraefte]
  Oes      Kira Oesterle [referendare]
  TRB      Vanessa Traub [kv_kraefte]
✓ Nachschreibetermine:                56
✓ Zu besetzende Aufsichtseinsätze:    82

✓ Dienstag einsetzbar: 60
✓ Freitag einsetzbar:  59
✓ Prüfliste: \\iserv.mpg-nt.de\home\PythonProjekte\Nachschreiber-Verwaltung\output\einsatzmoeglichkeiten.csv

✓ Vorjahres-Einsätze eingelesen: 90
✓ Aktuelle Lehrkräfte mit Vorjahreszuordnung: 71
✓ Neu oder nicht automatisch zugeordnet:      16

Plansperre
----------
✓ Bestehender veröffentlichter Plan wird unverändert verwendet.
  Keine Neuberechnung der Einteilung.
  Neue Planung nur mit: python src\main.py --neu-planen

Planänderungen
---------------
✓ Termin entfällt: 2026-12-08
✓ Termin entfällt: 2027-05-07
✓ Termin entfällt: 2027-07-16
✓ Termin entfällt: 2027-07-20
✓ Termin entfällt: 2027-07-23
✓ Termin entfällt: 2027-07-27

✓ Tausch: ABR 2027-07-02 ↔ FRI 2027-02-05
✓ Tausch: BÜ 2026-11-20 ↔ SHI 2027-05-11
✓ Tausch: BÜ 2027-07-09 ↔ ZEU 2027-03-23
✓ Tausch: ABR 2026-11-03 ↔ SBE 2026-11-06
✓ Tausch: FY 2026-12-18 ↔ ANT 2026-12-04
✓ Tausch: WM 2026-11-27 ↔ SAß 2027-03-19

✓ Ersetzung: REUT → LSCHM am 2027-03-05
✓ Ersetzung: KATZ → SAIT am 2026-12-01

✓ Intern ausgeplant: REUT, VOM

✓ Fairness-Gutschrift: HEN (entfallener Termin 2026-12-08)
✓ Fairness-Gutschrift: SCHO (entfallener Termin 2027-05-07)
✓ Fairness-Gutschrift: KLP (entfallener Termin 2027-07-16)
✓ Fairness-Gutschrift: SBE (entfallener Termin 2027-07-16)
✓ Fairness-Gutschrift: KATZ (entfallener Termin 2027-07-20)
✓ Fairness-Gutschrift: WM (entfallener Termin 2027-07-23)
✓ Fairness-Gutschrift: ANT (entfallener Termin 2027-07-23)
✓ Fairness-Gutschrift: FÖL (entfallener Termin 2027-07-27)
  Interne Gründe und Fairness-Gutschriften werden nicht veröffentlicht.

Datumsgenaue Planungsdiagnose
-----------------------------
Pool insgesamt:                 87
Mindestens einmal eingesetzt:   72
Nicht eingesetzt:               15
Mehrfach eingesetzt:            9
Dreimal oder öfter eingesetzt:  0

Nicht eingesetzte / freigestellte Lehrkräfte und Zahl konkreter möglicher Termine:
  ASCHM    Andreas Schmid                 | Di  0 | Fr  0
  BES      Monika Besemer                 | Di 16 | Fr 13
  GEI      Wieland Greiner-Ude            | Di  0 | Fr  0
  GRK      Sabine Garke                   | Di 30 | Fr 26
  HAG      Benjamin Hagelstein            | Di 30 | Fr 13
  HEN      Dorothea Henning               | Di 30 | Fr 26
  KATZ     Maren Katz                     | Di 30 | Fr  0
  KOCH     Marius Koch                    | Di  0 | Fr  0
  MAI      Oliver Maile                   | Di 30 | Fr 26
  MH       Andrea Mayer-Haas              | Di  0 | Fr  0
  OTT      Annette Ott                    | Di  0 | Fr  0
  PLAN     Kristina Planer                | Di  0 | Fr  0
  REUT     Sebastian Reutter              | Di 30 | Fr 26
  RTH      Sina Rietheimer                | Di  0 | Fr  0
  SCHO     Christine Schork               | Di 16 | Fr 26
  VOM      Mechthild Vollmer              | Di 30 | Fr 26

Mehrfach eingesetzte Lehrkräfte:
  ABR      Mario Aschenbrenner            2x
  ASK      Lydia Askani                   2x
  BÜ       Jasmin Büchele                 2x
  FEHL     Peter Fehling                  2x
  GND      Heidi Grandy                   2x
  LAS      Klaus Laski                    2x
  REY      Corinna Reyhing-Kreppenhofer   2x
  SAIT     Johanna Saitz                  2x
  TRZ      Janina Terzi                   2x

Einsätze mit 5 oder mehr Stunden Wartezeit: 7
  2027-01-12 Di B  PHI      Claudia Philippsen (6 Std.)
  2027-02-02 Di A  BE       Nicola Becker (5 Std.)
  2027-03-02 Di A  MÜL      Anika Müller (5 Std.)
  2027-04-23 Fr B  WA       Stephan Walter (5 Std.)
  2027-06-04 Fr B  MO       Ulrike Maiero (6 Std.)
  2027-06-08 Di A  DB       Claudia Daub (6 Std.)
  2027-06-18 Fr B  HÜ       Sarah Hütten (5 Std.)

✓ Eingefrorener Grundplan: \\iserv.mpg-nt.de\home\PythonProjekte\Nachschreiber-Verwaltung\data\plan.json
✓ Aktueller Plan:           \\iserv.mpg-nt.de\home\PythonProjekte\Nachschreiber-Verwaltung\data\plan_aktuell.json
✓ HTML: \\iserv.mpg-nt.de\home\PythonProjekte\Nachschreiber-Verwaltung\output\nachschreiber.html
✓ PDF-Aushang: \\iserv.mpg-nt.de\home\PythonProjekte\Nachschreiber-Verwaltung\output\nachschreiber_aushang.pdf
