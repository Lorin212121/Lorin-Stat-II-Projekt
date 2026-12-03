# Lorin-Stat-II-Projekt

Ein Projekt von Lorin Büchel im Modul "STAT02" der HSLU

# Ziel des Projekts:

Analyse von Fahrdaten von Zügen, um den Einfluss verschiedener Faktoren auf die Pünktlichkeit von Zügen an den 10 grössten Schweizer Bahnhöfen im Jahr 2025 zu ermitteln. Das Projekt soll folgende Fragen beantworten:

1. Welche der Faktoren Bahnhof, Zugtyp, Tageszeit und Wochentag haben den grössten Einfluss auf die Abfahrtsverspätung an den 10 grössten Schweizer Bahnhöfen?
2. Welcher der 10 grössten Schweizer Bahnhöfe weist unter Berücksichtigung von Zugtyp, Tageszeit und Wochentag die grösste durchschnittliche Abfahrtsverspätung auf? 


Beantwortet werden diese Fragen mit multipler linearer Regression. Die Prädiktoren sind der Abfahrtsbahnhof, der Zugtyp (IC, IR, RE, R, S, und Internationale Züge), die Tageszeit und der Wochentag. Die Zielvariable ist die Abfahrtsverspätung in Minuten. Untersucht werden alle Abfahrten an den 10 Bahnhöfen, unabhängig davon, ob der Zug dort startet oder durchfährt. 

# Daten:

Grundlage sind die Ist-Daten des Schweizer öffentlichen Verkehrs für das Jahr 2025, bezogen aus dem Archiv von opentransportdata.swiss (https://archive.opentransportdata.swiss/actual_data_archive.htm#2025). Sie enthalten für jeden Halt jeder Fahrt die geplante und die tatsächliche Ankunfts- und Abfahrtszeit.

# Vorgehen:

1. Datenaufbereitung: Die Tagesdateien werden gefiltert auf Züge mit Abfahrt an einem der 10 untersuchten Bahnhöfe. Ausgefallene Züge, Durchfahrten ohne Halt und Abfahrten ohne gemessene Zeit (Status ≠ REAL) werden entfernt. Behalten werden Bahnhof, Datum, Zugtyp sowie geplante und tatsächliche Abfahrtszeit. Daraus werden die Abfahrtsverspätung in Minuten, der Wochentag (aus dem Datum) und die Tageszeit (Stunde der geplanten Abfahrt) berechnet. Alle Abfahrten werden in einem gemeinsamen Datensatz gespeichert.
2. Power-Analyse: Mit einer Power-Analyse wird geprüft, ob die Stichprobengrösse pro Bahnhof ausreicht, um einen relevanten Unterschied der Verspätung zwischen den Bahnhöfen signifikant nachzuweisen. Da an grossen Bahnhöfen täglich mehrere hundert bis über tausend Züge abfahren, wird ein ausreichend grosses n erwartet.
3. Signifikanzniveau und Power definieren: Verwendet werden das Signifikanzniveau α = 0.05 und eine angestrebte Power von 1 − β = 0.80, entsprechend den üblichen Konventionen nach Cohen (1988).
4. Analyse: Die Fragestellungen werden mit multipler linearer Regression (OLS) in Python (statsmodels) beantwortet: Verspätung ~ Bahnhof + Zugtyp + Tageszeit + Wochentag, alle als Dummy-Variablen. Für Frage 1 wird der Zuwachs des adjustierten R² pro Faktor verglichen, für Frage 2 die Bahnhofskoeffizienten. Dargestellt werden Koeffizienten mit Konfidenzintervallen, adjustiertes R² und eine Residuenanalyse. Wegen der grossen Stichprobe wird vor allem die Effektgrösse interpretiert. Die Ergebnisse werden in einem separaten PDF-Bericht festgehalten.

# Bahnhöfe:

Aus der Datenseite der SBB lesen wir die 10 grössten Bahnhöfe nach Passagieren im Jahr 2025:

| Rang | Bahnhof            | UIC     | Kanton | DTV     | DWV     | DNWV    | Bemerkung                                            |
|-----:|--------------------|---------|--------|--------:|--------:|--------:|------------------------------------------------------|
| 1    | Zürich HB          | 8503000 | ZH     | 449'800 | 480'900 | 380'600 | inkl. ZLOE, ZMUS und ZUSZ                            |
| 2    | Bern               | 8507000 | BE     | 177'000 | 191'700 | 144'300 | ohne RBS                                             |
| 3    | Luzern             | 8505000 | LU     | 108'800 | 114'900 |  95'400 |                                                      |
| 4    | Winterthur         | 8506000 | ZH     | 103'800 | 116'400 |  75'800 |                                                      |
| 5    | Basel SBB          | 8500010 | BS     | 103'800 | 112'100 |  85'600 | Ein-/Aussteigende ins/aus dem Ausland nur teilweise erfasst |
| 6    | Lausanne           | 8501120 | VD     |  97'500 | 107'700 |  75'000 |                                                      |
| 7    | Zürich Oerlikon    | 8503006 | ZH     |  86'200 |  99'900 |  55'700 |                                                      |
| 8    | Genève             | 8501008 | GE     |  83'100 |  92'900 |  61'400 | Ein-/Aussteigende ins/aus dem Ausland nur teilweise erfasst |
| 9    | Olten              | 8500218 | SO     |  81'600 |  86'700 |  70'500 |                                                      |
| 10   | Zürich Stadelhofen | 8503003 | ZH     |  75'200 |  86'700 |  49'500 |                                                      |

DTV = durchschnittlicher täglicher Verkehr (alle Tage), DWV = Werktage (Mo–Fr), DNWV = Nicht-Werktage (Sa, So, Feiertage); Personen pro Tag (Ein-, Aus- und Umsteigende).

# Warum Abfahrts- statt Ankunftsverspätung?

Untersucht wird die Abfahrtsverspätung, weil sie abbildet, was Reisende an den untersuchten Bahnhöfen direkt erleben. Bei Zügen, die an einem der Bahnhöfe starten, hängt sie fast nur von den Abläufen vor Ort ab. Bei durchfahrenden Zügen enthält sie zwar auch Verspätungen, die unterwegs entstanden sind, insgesamt ist sie aber weniger von der übrigen Strecke abhängig als die Ankunftsverspätung. Zu beachten ist, dass die offizielle Pünktlichkeitsstatistik der SBB auf der Ankunft beruht (pünktlich = weniger als 3 Minuten Verspätung). Die Resultate dieser Arbeit sind darum nicht direkt mit den SBB-Pünktlichkeitswerten vergleichbar.

# Literaturverzeichnis:
Cohen, J. (1988). Statistical power analysis for the behavioral sciences (2nd ed.). Routledge. https://doi.org/10.4324/9780203771587
SBB Open Data, Datensatz «Passagierfrequenz», Jahr 2025, abgerufen am 27.11.2026 von https://data.sbb.ch/explore/dataset/passagierfrequenz/table/?disjunctive.kt_ct_cantone&disjunctive.isb_gi&refine.jahr_annee_anno=2025&sort=dtv_tjm_tgm