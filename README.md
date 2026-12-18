# Lorin-Stat-II-Projekt

Ein Projekt von Lorin Büchel im Modul "STAT02" der HSLU

# Ziel des Projekts:

Analyse von Fahrdaten von Zügen, um den Einfluss verschiedener Faktoren auf die Pünktlichkeit von Zügen an den 10 grössten Schweizer Bahnhöfen im Jahr 2025 zu ermitteln. Das Projekt soll folgende Fragen beantworten:

1. Welcher der Faktoren Bahnhof, Zugtyp, Tageszeit und Wochentag hat den grössten Einfluss auf die Abfahrtsverspätung an den 10 grössten Schweizer Bahnhöfen?
2. Welche dieser 10 Bahnhöfe weisen unter Berücksichtigung der übrigen Prädiktoren eine signifikant grössere Abfahrtsverspätung auf als der Durchschnitt aller Bahnhöfe?

Beantwortet werden diese Fragen mit einem verallgemeinerten linearen Modell (Gamma-GLM mit Log-Link). Eine multiple lineare Regression (OLS) dient als Vergleichsmodell. Die Prädiktoren sind der Abfahrtsbahnhof, der Zugtyp (IC, IR, RE, R, S, und Internationale Züge), die Tageszeit und der Wochentag. Die Zielvariable ist die Abfahrtsverspätung in Minuten. Untersucht werden alle Abfahrten an den 10 Bahnhöfen, unabhängig davon, ob der Zug dort startet oder bereits von einem anderen Bahnhof kommt. 

# Relevanz und Eingrenzung:

Pünktlichkeit ist eines der wichtigsten Qualitätsmerkmale des öffentlichen Verkehrs. An den grossen Bahnhöfen steigen täglich Hunderttausende Personen ein, aus und um (Zürich HB allein rund 450'000 pro Tag, siehe Tabelle unten). Schon kleine Verspätungen können dort Anschlüsse gefährden. Zu wissen, welche Faktoren die Abfahrtsverspätung am stärksten beeinflussen und an welchen Bahnhöfen sie besonders hoch ist, hilft Reisenden bei der Planung und Bahnbetreibern dabei, Massnahmen gezielt einzusetzen.

Untersucht werden nur Zugabfahrten im Jahr 2025 an den 10 grössten Schweizer Bahnhöfen. Nicht untersucht werden Ankunftsverspätungen, Zugausfälle, Bus und Tram sowie die Ursachen der Verspätungen (z.B. Störungen, Baustellen, Wetter). Ziel ist auch keine Vorhersage einzelner Verspätungen, sondern der Vergleich der Einflussfaktoren.

# Theoretischer Hintergrund:

- **Hypothesentest:** Ein Test verwirft $H_0$, wenn der p-Wert kleiner als das Signifikanzniveau $\alpha$ ist. $\alpha$ ist die Wahrscheinlichkeit für einen Fehler 1. Art, die Macht $1-\beta$ die Wahrscheinlichkeit, einen vorhandenen Effekt zu erkennen (Kalisch et al., 2023, Kap. 3.2.2). Bei mehreren Tests wird $\alpha$ nach Bonferroni durch die Anzahl Tests geteilt.
- **Median statt Mittelwert:** Der Median ist robust gegenüber Ausreissern und beschreibt bei schiefen Verteilungen den typischen Wert besser als der Mittelwert (Kalisch et al., 2023, Kap. 4.3.1).
- **Gamma-GLM:** Ein GLM verbindet den Erwartungswert der Zielvariable über eine Link-Funktion mit den Prädiktoren. Die Gamma-Verteilung eignet sich für stetige, strikt positive und rechtsschiefe Daten. Mit dem Log-Link wirken die Koeffizienten multiplikativ, $e^{\beta}$ ist ein Faktor (Rodríguez, 2007).
- **Likelihood-Ratio-Test:** Er vergleicht ein Modell mit und ohne einen Faktor. Die Teststatistik ist die Differenz der Devianzen, geteilt durch den Dispersionsparameter. Sie ist unter $H_0$ annähernd $\chi^2$-verteilt, mit der Anzahl weggelassener Koeffizienten als Freiheitsgraden (Rodríguez, 2007).
- **Geclusterte Standardfehler:** Sind Beobachtungen positiv korreliert, ist die Unsicherheit von Schätzungen grösser als bei unabhängigen Daten (Kalisch et al., 2023, Kap. 4.6.3). Geclusterte Standardfehler erlauben Abhängigkeiten innerhalb von Gruppen (hier: Betriebstag) und korrigieren die Standardfehler entsprechend (Cameron & Miller, 2015).

# Daten:

Grundlage sind die Ist-Daten des Schweizer öffentlichen Verkehrs für das Jahr 2025, bezogen aus dem Archiv von opentransportdata.swiss (https://archive.opentransportdata.swiss/actual_data_archive.htm#2025). Sie enthalten für jeden Halt jeder Fahrt die geplante und die tatsächliche Ankunfts- und Abfahrtszeit.

# Vorgehen:

1. Datenaufbereitung: Die Tagesdateien werden gefiltert auf Züge mit Abfahrt an einem der 10 untersuchten Bahnhöfe. Ausgefallene Züge, Durchfahrten ohne Halt und Abfahrten ohne gemessene Zeit (Status ≠ REAL) werden entfernt. Behalten werden Bahnhof, Datum, Zugtyp sowie geplante und tatsächliche Abfahrtszeit. Daraus werden die Abfahrtsverspätung in Minuten, der Wochentag (aus dem Datum) und die Tageszeit (Stunde der geplanten Abfahrt) berechnet. Alle Abfahrten werden in einem gemeinsamen Datensatz gespeichert. Untersucht wird der Zeitraum vom 1.1. bis 31.12.2025 mit insgesamt 2'717'696 Abfahrten. Sonderfahrten (Zugtypen EXT, AG und Zug; 1'437 Abfahrten bzw. 0.05 %) werden ausgeschlossen. Da die Gamma-Verteilung strikt positive Werte verlangt, werden für das GLM nur Abfahrten mit einer Verspätung > 0 verwendet. Abfahrten mit einer Verspätung ≤ 0 (10'624 Abfahrten bzw. 0.4 %) werden ausgeschlossen. Das GLM basiert damit auf 2'705'635 Abfahrten.
2. Power- bzw. Sensitivitätsanalyse: Da die Daten bereits vollständig vorliegen, wird keine a-priori Power-Analyse zur Planung der Stichprobengrösse durchgeführt. Stattdessen wird geprüft, wie klein ein Unterschied der Verspätung zwischen zwei Bahnhöfen (Zürich HB und Bern) sein darf, damit er mit einem zweiseitigen t-Test noch signifikant nachgewiesen werden kann. Zusätzlich wird berechnet, wie viele Abfahrten pro Bahnhof für einen praktisch relevanten Unterschied von 30 Sekunden nötig wären. Da an grossen Bahnhöfen täglich mehrere hundert bis über tausend Züge abfahren, wird erwartet, dass bereits sehr kleine Unterschiede nachweisbar sind.
3. Signifikanzniveau und Power definieren: Verwendet werden das Signifikanzniveau α = 0.05 und eine angestrebte Power von 1 − β = 0.80, entsprechend den üblichen Konventionen nach Cohen (1988). Bei mehreren Tests wird α nach Bonferroni korrigiert.
4. Analyse: Die Fragestellungen werden mit einem Gamma-GLM mit Log-Link in Python (statsmodels) beantwortet: Verspätung ~ Bahnhof + Zugtyp + Tageszeit + Wochentag, alle als Dummy-Variablen. Die Koeffizienten werden als multiplikative Faktoren exp(β) interpretiert. Da Abfahrten am selben Tag nicht unabhängig sind (gleiche Zugfahrt, gemeinsame Störungen), werden die Standardfehler nach Betriebstag geclustert. Für Frage 1 wird jeder Faktor einmal aus dem vollen Modell weggelassen und mit einem Likelihood-Ratio-Test geprüft. Die Wichtigkeit der Faktoren wird über die Abnahme des McFadden-R² verglichen. Für Frage 2 wird jeder Bahnhof mit dem Durchschnitt aller Bahnhöfe verglichen (Effektkodierung, einseitiger Test). Dargestellt werden Koeffizienten mit Konfidenzintervallen und das McFadden-R². Ergänzend wird ein Zwei-Teil-Modell gerechnet: Eine logistische Regression prüft, ob eine Abfahrt verspätet ist (≥ 3 Minuten), und ein Gamma-GLM auf den verspäteten Abfahrten prüft, wie stark. Wegen der grossen Stichprobe wird vor allem die Effektgrösse interpretiert.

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

Untersucht wird die Abfahrtsverspätung, weil sie abbildet, was Reisende an den untersuchten Bahnhöfen direkt erleben. Die Fragestellung ist damit bewusst aus Sicht der Reisenden formuliert: Für sie zählt, ob ein Zug pünktlich abfährt, unabhängig davon, woher die Verspätung stammt. Bei Zügen, die an einem der Bahnhöfe beginnen, hängt die Abfahrtsverspätung fast nur von den Abläufen vor Ort ab. Bei Zügen, die bereits unterwegs sind, enthält sie auch Verspätungen, die der Zug mitbringt. Die Bahnhofseffekte zeigen deshalb, wo Reisende mit Verspätungen rechnen müssen, aber nicht zwingend, wo diese entstehen. Zu beachten ist zudem, dass die offizielle Pünktlichkeitsstatistik der SBB auf der Ankunft beruht (pünktlich = weniger als 3 Minuten Verspätung). Die Resultate dieser Arbeit sind darum nicht direkt mit den SBB-Pünktlichkeitswerten vergleichbar.

# Struktur und Reproduzierbarkeit:

- `STAT02_Projekt_Lorin.ipynb`: Das abgegebene Notebook, ausgeführt, mit allen Schritten, Ergebnissen und Interpretationen
- `daten_laden.py`: lädt die Ist-Daten 2025 aus dem Archiv von opentransportdata.swiss und filtert sie (muss vor dem Notebook ausgeführt werden)
- `datenaufbereitung.ipynb`, `statistische_kennwerte.ipynb`, `ols_glm.ipynb`: Arbeitsnotebooks, deren Inhalt in `STAT02_Projekt_Lorin.ipynb` zusammengefasst ist
- `README.md`: diese Beschreibung

Die Rohdaten (mehrere GB) und der aufbereitete Datensatz (> 100 MB) sind nicht im Repository gespeichert. Zur Reproduktion zuerst `python daten_laden.py` ausführen (Laufzeit: mehrere Stunden). Das Skript speichert pro Monat ein gefiltertes CSV unter `daten/gefiltert/`. Danach `STAT02_Projekt_Lorin.ipynb` ausführen, das die Daten aufbereitet und unter `daten/aufbereitet.csv` speichert.

Verwendet wurden Python 3.12 mit pandas, numpy, matplotlib, seaborn, statsmodels, scipy, requests und beautifulsoup4.

# Ergebnisse:

1. Alle vier Faktoren beeinflussen die Abfahrtsverspätung signifikant. Am wichtigsten ist der Zugtyp, gefolgt von Bahnhof, Stunde und Wochentag.
2. Zürich Stadelhofen, Zürich Oerlikon, Lausanne, Genève, Basel SBB und knapp Olten haben eine signifikant grössere Abfahrtsverspätung als der Durchschnitt aller Bahnhöfe. Am pünktlichsten sind Bern und Luzern.

Die Unterschiede zwischen den Bahnhöfen sind statistisch eindeutig, praktisch aber klein (wenige Sekunden) und betreffen vor allem, wie oft ein Zug verspätet abfährt, weniger wie stark. Alle Zahlen, Tests und Interpretationen sind im Notebook `STAT02_Projekt_Lorin.ipynb` dokumentiert.

# Literaturverzeichnis:

Cameron, A. C. & Miller, D. L. (2015). A practitioner's guide to cluster-robust inference. Journal of Human Resources, 50(2), 317–372. Abgerufen am 18.12.2026 von http://cameron.econ.ucdavis.edu/research/Cameron_Miller_JHR_2015_February.pdf

Chen, H., Cohen, P. & Chen, S. (2010). How big is a big odds ratio? Interpreting the magnitudes of odds ratios in epidemiological studies. Communications in Statistics – Simulation and Computation, 39(4), 860–864. https://doi.org/10.1080/03610911003650383

Cohen, J. (1988). Statistical power analysis for the behavioral sciences (2nd ed.). Routledge. https://doi.org/10.4324/9780203771587

Kalisch, M., Meier, L., Bühlmann, P., Künsch, H. & Hauser, A. (2023). Einführung Statistik. Skript zum Weiterbildungs-Lehrgang 2023–2025, ETH Zürich.

McFadden, D. (1979). Quantitative methods for analysing travel behaviour of individuals: Some recent developments. In D. A. Hensher & P. R. Stopher (Hrsg.), Behavioural Travel Modelling (S. 279–318). Croom Helm.

opentransportdata.swiss, Ist-Daten 2025, Archiv, abgerufen am 27.11.2026 von https://archive.opentransportdata.swiss/actual_data_archive.htm#2025

Rodríguez, G. (2007). Lecture notes on generalized linear models. Princeton University. Abgerufen am 18.12.2026 von https://grodri.github.io/glms/notes/

SBB Open Data, Datensatz «Passagierfrequenz», Jahr 2025, abgerufen am 27.11.2026 von https://data.sbb.ch/explore/dataset/passagierfrequenz/table/?disjunctive.kt_ct_cantone&disjunctive.isb_gi&refine.jahr_annee_anno=2025&sort=dtv_tjm_tgm

swissinfo.ch (2026). Swiss Federal Railways reports record punctuality in 2025. Abgerufen am 18.12.2026 von https://www.swissinfo.ch/eng/swiss-politics/swiss-federal-railways-reports-record-punctuality-in-2025/90842888

# Verwendung von KI-Hilfsmitteln:

Bei der Erarbeitung dieses Projekts wurde Claude Code (Anthropic) als Hilfsmittel eingesetzt, insbesondere bei der Erstellung der Visualisierungen in der explorativen Datenanalyse und der Darstellung der Ergebnisse, sowie bei der Erarbeitung der theoretischen Grundlagen zu Methoden, die im Unterricht nicht behandelt wurden (Likelihood-Ratio-Test, geclusterte Standardfehler, Effektkodierung, Zwei-Teil-Modell). Daneben diente Claude Code zur Unterstützung beim Programmieren, bei der Fehlersuche und beim Umformulieren von Texten. 

# Eidesstattliche Erklärung:

Ich erkläre hiermit, dass ich die vorliegende Projektarbeit selbstständig verfasst und keine anderen als die angegebenen Quellen und Hilfsmittel verwendet habe. Alle Stellen, die wörtlich oder sinngemäss aus Quellen übernommen wurden, sind als solche gekennzeichnet.

Rotkreuz, 19.12.2026

Lorin Büchel