# KIP-2 Projekttagebuch

**Titel:** Vorhersage von Kündigungen (Predicting Employee Attrition)

**Ziel:** Auf Basis von synthetischen Mitarbeiterdaten vorhersagen, ob eine Person kündigt (binäre Klassifikation). Dazu werden mehrere Modelle trainiert und über ROC-AUC (mit der auch Kaggle bewertet), F1 und balanced Accuracy verglichen.

**Verfahren:** logistische Regression, Entscheidungsbaum, Random Forest (verglichen mit einer naiven Baseline)

**Werkzeuge:** Python, pandas, scikit-learn, matplotlib, Jupyter Notebook, Kaggle CLI

**Team:** Ben Wehrberger (Datenanalyse, Vorverarbeitung, Evaluation, Baseline, logistische Regression), Raffael Apitz (Entscheidungsbaum, Random Forest, Modellvergleich, Fazit)

**Abgabe:** 09.12.2026

**Repository:** https://github.com/Maulbeere01/KI/tree/p2-ml

---

## 1. Idee

Ziel des Projekts ist es, aus den Merkmalen von Mitarbeitern (z.B. Gehalt, Engagement, Burnout, Abteilung, etc.) vorherzusagen, ob die Person kündigen wird. Es handelt sich um eine binäre Klassifikation: `attrition` ist entweder `Yes` oder `No`.

Die Daten stammen aus dem Kaggle-Wettbewerb [*Playground Series S6E12*](https://www.kaggle.com/competitions/playground-series-s6e12) und sind vollständig synthetisch. Grundlage ist der Datensatz [*Employee Attrition & HR Analytics 2026*](https://www.kaggle.com/datasets/uditjain13/employee-attrition-and-hr-analytics-2026) mit 5.000 Zeilen, der selbst bereits mit NumPy nach festgelegten Regeln erzeugt wurde. Daraus hat Kaggle einen größeren synthetischen Datensatz generiert. Die Ergebnisse beschreiben daher die im Generator angelegten Zusammenhänge und sind nicht auf echte Firmen übertragbar.

Im Vordergrund steht der Vergleich verschiedener Modelle: von der einfachen Baseline über die lineare logistische Regression bis zum Entscheidungsbaum und Random Forest. Bewertet wird in erster Linie über die ROC-AUC, weil damit auch das Kaggle-Leaderboard bewertet wird.

---

## 2. Projektablauf

Das Projekt wurde schrittweise bearbeitet.

1. **Setup:** Projektumgebung anlegen, Daten von Kaggle herunterladen und im Notebook laden.
2. **Datenanalyse:** Formen, Datentypen, fehlende Werte und Klassenverteilung untersuchen.
3. **Vorverarbeitung:** Zielvariable kodieren, Training/Validierung aufteilen, numerische Spalten skalieren und kategoriale Spalten one-hot-kodieren.
4. **Evaluation:** Bewertungsfunktion mit AUC, F1 und balanced Accuracy aufrufen und eine Baseline als Messlatte aufstellen.
5. **Logistische Regression:** erstes echtes Modell, inklusive Interpretation der Gewichte.
6. **Entscheidungsbaum:** Modell trainieren, Overfitting nachweisen, Tiefe variieren und ein sinnvoll reguliertes Modell auswählen.
7. **Random Forest:** mehrere Bäume trainieren deren Mittelwert dann ein weiteres Ergebnis liefert.
8. **Modellvergleich:** alle Ergebnisse in einer Tabelle und in ROC-Kurven gegenüberstellen samt kleinem Fazit.

---

## 3. Setup

Die benötigten Pakete stehen in `requirements.txt`. Der Datensatz wird über die Kaggle-CLI geladen.

**Setup**

```bash
git clone -b p2-ml https://github.com/Maulbeere01/KI.git
cd KI
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**Daten herunterladen**

Auf der Kaggle-Seite der Competition „Join Competition“ klicken, dann:

```bash
kaggle auth login
kaggle competitions download -c playground-series-s6e12 -p data
cd data && unzip playground-series-s6e12.zip && rm playground-series-s6e12.zip && cd ..
```

---

## 4. Genutzte Techniken

- **pandas / numpy:** Einlesen und Bearbeiten der Daten.
- **scikit-learn:**
  - `train_test_split` für den stratifizierten Trainings-/Validierungs-Split,
  - `ColumnTransformer`, `StandardScaler`, `OneHotEncoder` für die Vorverarbeitung,
  - `Pipeline`, um Vorverarbeitung und Modell zu einer Einheit zu verbinden,
  - `LogisticRegression`, `DecisionTreeClassifier`, `RandomForestClassifier` als Modelle, `DummyClassifier` als Baseline.
  - Metriken `roc_auc_score`, `f1_score`, `balanced_accuracy_score`, `roc_curve`.
- **matplotlib:** Plots für Koeffizienten, Overfitting-Kurve und ROC-Kurven.
- **Jupyter Notebook:** schrittweise Entwicklung und Dokumentation.
- **Kaggle CLI:** Download der Wettbewerbsdaten.

---

## 5. Daten & Vorverarbeitung

Der Trainingsdatensatz umfasst rund 700.000 Zeilen mit 27 Merkmalen ohne fehlende Werte. Nur 17,8 % der Mitarbeiter kündigen, die Klassen sind also unausgewogen. Deshalb werden die Daten so in 80 % Training und 20 % Validierung aufgeteilt, dass beide Teile denselben Anteil an Kündigern haben.

Die numerischen Spalten werden skaliert, da sie sehr unterschiedliche Größenordnungen haben. Stufen wie `job_level` bleiben dabei Zahlen mit Reihenfolge. Die Textspalten werden One-Hot-kodiert, auch `education_level`, da die Abstände zwischen den Bildungsstufen unbekannt sind.

---

## 6. Evaluation & Metriken

Accuracy ist wegen der unausgewogenen Klassen ungeeignet, denn ein Modell, das immer „kündigt nicht“ sagt, liegt bereits in 82 % der Fälle richtig, ohne einen einzigen Kündiger zu finden. Deshalb werden drei andere Metriken verwendet.

Die balanced Accuracy ist der Durchschnitt aus dem Anteil erkannter Kündiger und dem Anteil erkannter Nicht-Kündiger. Beide Klassen zählen damit gleich viel, Raten ergibt 0,5. Der F1-Score betrachtet nur die Kündiger und ist nur hoch, wenn das Modell viele Kündiger findet (Recall) und die als Kündiger markierten Personen auch wirklich kündigen (Precision). Die ROC-AUC misst, wie gut das Modell Kündiger vor Nicht-Kündiger sortiert, also wie oft ein Kündiger eine höhere Wahrscheinlichkeit erhält als ein Nicht-Kündiger. 0,5 entspricht Zufall, 1 einer perfekten Trennung.

Ausgewählt werden Modelle und Einstellungen nach der AUC, da Kaggle damit bewertet und sie keinen Schwellwert benötigt. Für F1 und balanced Accuracy wird einheitlich ein Schwellwert von 0,5 verwendet. Bei unausgewogenen Klassen ist dieser nicht optimal, ein niedrigerer Wert würde beide Metriken erhöhen. Da er die AUC nicht beeinflusst, bleibt er für alle Modelle gleich.

---

## 7. Baseline & logistische Regression

Als Messlatte dient ein `DummyClassifier`, der jedem Mitarbeiter dieselbe Kündigungswahrscheinlichkeit von 0,178 gibt, also den Anteil der Kündiger. Da dieser Wert unter dem Schwellwert liegt, sagt er bei allen „kündigt nicht“ voraus und findet keinen einzigen Kündiger. Das ergibt eine AUC von 0,5, einen F1-Score von 0 und eine balanced Accuracy von 0,5. Jedes echte Modell muss darüber liegen.

Die logistische Regression erreicht auf der Validierung eine AUC von 0,831, einen F1-Score von 0,41 und eine balanced Accuracy von 0,63 und schlägt damit die Baseline deutlich. Auf Kaggle erzielt sie 0,833 und liegt damit nur knapp unter der Spitze des Leaderboards von etwa 0,84. F1 und balanced Accuracy fallen vor allem wegen des Schwellwerts von 0,5 niedriger aus.

Da die Daten skaliert sind, lassen sich die Gewichte des Modells direkt vergleichen. Den stärksten Einfluss in Richtung Kündigung haben ein hoher Burnout-Score und ein hohes empfundenes KI-Jobrisiko. Ein hohes Engagement sowie Remote- und Hybridarbeit gehen dagegen mit weniger Kündigungen einher. Die Gewichte zeigen dabei nur Zusammenhänge und keine Ursachen.

![feature_importance](feat_imp.png)

---

## 8. Entscheidungsbaum

Ein Entscheidungsbaum teilt die Daten schrittweise in Gruppen auf (Merkmal ≤ Schwelle). 
Ziel ist, dass die Gruppen am Ende möglichst „rein“ sind, also überwiegend Kündiger oder überwiegend Nicht-Kündiger enthalten. Am Blatt steht dann eine Klasse und die vorhergesagte Wahrscheinlichkeit ist der Kündiger-Anteil im Blatt. 
Der Baum ist gut interpretierbar und kann im Gegensatz zur logistischen Regression nicht-lineare Zusammenhänge und Wechselwirkungen abbilden.

**Vorgehen.** Der Baum wird in derselben Pipeline wie die logistische Regression trainiert.
Auch wenn ein Baum keine Skalierung benötigt, bleibt die Vorverarbeitung erhalten. Das One-Hot-Encoding der Textspalten ist beispielsweise nötig und durch die Verwendung der gleichen vorverarbeitete Daten haben alle Modelle eine einheitliche Vergleichsbasis. 
Zuerst wird der Baum mit den Default-Werten trainiert, also ohne Tiefenbegrenzung.

**Ergebnis des unregulierten Baums:** AUC 0,620, F1 0,375, balanced Accuracy 0,620. 
Das Ergebnis lag damit deutlich über der Baseline (AUC = 0,5), aber weit unter der logistischen Regression (AUC = 0,831).

**Overfitting nachweisen.** Auf den Trainingsdaten erreicht der Baum AUC 1,0, auf der Validierung nur 0,620. Der Baum hat die Trainingsdaten praktisch auswendig gelernt. 
Ein zusätzliches Symptom dafür war, dass `auc` und `balanced_acc` exakt gleich sind. Das liegt vermutlich daran, dass ein voll ausgewachsener Baum reine Blätter hat und am Ende deshalb nur 0 oder 1 liefert.
Bei einer Schwelle von 0,5 ist die Vorhersage dann identisch mit der Wahrscheinlichkeit und für einen reinen 0/1-Wert gilt `AUC = (TPR + TNR) / 2 = balanced Accuracy`. Der Baum gibt also keine echten Wahrscheinlichkeiten aus, sondern harte Ja/Nein-Entscheidungen.

**Tiefen vergleichen.** Um das Overfitting zu beheben, wird die Tiefe des Baumes begrenzt. Dazu werden mehrere Tiefen trainiert und Trainings- sowie Validierungs-AUC verglichen:

| Tiefe | Train-AUC | Val-AUC | Val-F1 | Val-balanced-Acc |
|---|---|---|---|---|
| 3  | 0,792 | 0,793 | 0,265 | 0,573 |
| 5  | 0,814 | 0,813 | 0,380 | 0,619 |
| 8  | 0,825 | 0,820 | 0,366 | 0,612 |
| 10 | 0,833 | 0,819 | 0,393 | 0,625 |
| 15 | 0,883 | 0,759 | 0,383 | 0,622 |
| 20 | 0,956 | 0,644 | 0,381 | 0,622 |

Mit steigender Tiefe läuft der Trainings-AUC immer weiter nach oben (bis 0,956), während der Validierungs-AUC ab Tiefe 8 wieder fällt. Das Modell passt sich den Trainingsdaten immer besser an, generalisiert aber schlechter - klassisches Overfitting. Der höchste Validierungs-AUC liegt bei Tiefe 8. 
Da AUC die Metrik ist, mit der Kaggle bewertet, wird diese Tiefe gewählt. Bei F1 oder balanced Accuracy wäre Tiefe 10 minimal besser, das ist für die Modellwahl hier aber nicht ausschlaggebend.

**Ergebnis des regulierten Baums (Tiefe 8):** AUC 0,820, F1 0,366, balanced Accuracy 0,612.
Die Begrenzung der Tiefe hebt den Validierungs-AUC also von 0,620 auf 0,820.
Durch die flacheren Bäume enthalten die Blätter gemischte Fälle, die Wahrscheinlichkeiten liegen zwischen 0 und 1, und `auc` und `balanced_acc` unterscheiden sich wieder deutlicher.

---

## 9. Random Forest

Ein Random Forest ist eine Sammlung vieler Entscheidungsbäume, die zusammen abstimmen. 
Jeder Baum wird auf einer Zufallsstichprobe der Trainingsdaten trainiert und bei jedem Split schaut sich jeder Baum nur eine zufällige Teilmenge der Merkmale an. Die vorhergesagte Wahrscheinlichkeit ist der Durchschnitt über alle Bäume. 

Ein einzelner Baum hat eine hohe Varianz und overfittet (siehe das Ergebnis des unregulierten Baums in Abschnitt 8). Viele unterschiedliche Bäume mitteln sich gegenseitig aus, wodurch die Varianz sinkt und die Vorhersage stabiler wird. Die Wahrscheinlichkeiten sind dadurch glatt statt nur 0/1.

**Parameter.** Verwendet werden die Defaults mit `n_estimators=100` (100 Bäume), `n_jobs=-1` (alle CPU-Kerne, damit die Ausführung auf den vielen Zeilen nicht zu lange dauert) und `random_state=42` für die Reproduzierbarkeit. Es wird bewusst keine Tiefenbegrenzung gesetzt, weil die Mittlung der Bäume das Overfitting bereits dämpft. 

**Ergebnis:** AUC 0,823, F1 0,396, balanced Accuracy 0,626. 
Der Random Forest liegt damit knapp über dem regulierten Baum (AUC = 0,820) und knapp unter der logistischen Regression (AUC = 0,831). 
Anders als beim unregulierten Baum sind `auc` und `balanced_acc` hier nicht mehr gleich, was ein Zeichen dafür ist, dass echte Wahrscheinlichkeiten zwischen 0 und 1 ausgegeben werden.

---

## 10. Modellvergleich

Zum Abschluss werden alle Modelle gegenübergestellt. Die Tabelle entstammt der Ergebnis-Sammlung `results` und ist nach AUC sortiert:

| Modell | AUC | F1 | balanced Accuracy |
|---|---|---|---|
| logistische Regression | 0,831 | 0,407 | 0,631 |
| Random Forest | 0,823 | 0,396 | 0,626 |
| Entscheidungsbaum (Tiefe 8) | 0,820 | 0,366 | 0,612 |
| Entscheidungsbaum (Default) | 0,620 | 0,375 | 0,620 |
| Baseline | 0,500 | 0,000 | 0,500 |

Zusätzlich zeigt der folgende ROC-Plot alle Modelle. 
Die ROC-Kurve stellt die True-Positive-Rate gegen die False-Positive-Rate für alle möglichen Schwellwerte dar.
Je näher die Kurve an der linken oberen Ecke liegt, desto besser. Die gestrichelte Diagonale entspricht dem Zufall (AUC = 0,5).


**Interpretation**
<img src="image.png" width="55%" align="right">

- Alle echten Modelle liegen deutlich über der Baseline (AUC = 0,5). Die Baseline dient dabei nur als Referenz.
- Die logistische Regression (AUC = 0,831) und der Random Forest (AUC = 0,823) liegen fast gleichauf, dicht gefolgt vom regulierten Entscheidungsbaum (AUC = 0,820).
- Der Random Forest bringt hier also keinen echten Mehrwert gegenüber der logistischen Regression, obwohl er deutlich rechenaufwendiger ist in der Erstellung.
- Der unregulierte Entscheidungsbaum (AUC = 0,620) zeigt, wie stark Overfitting dem Modell schaden kann und wie wichtig die Tiefenbegrenzung des Baumes ist.

**Fazit.** Bestes Modell nach AUC ist die logistische Regression. Sie ist nicht nur minimal besser, sondern auch einfacher, schneller und über ihre Gewichte interpretierbar. Ein möglicher Grund für das ähnliche Ergebnis ist die Struktur der synthetischen Daten. Die Effekte der Merkmale sind überwiegend additiv, es gibt kaum nicht-lineare Muster oder Wechselwirkungen zwischen den Merkmalen, deren Interpretation eine Stärke des Random Forest wäre. 
Daher reicht in diesem Fall ein lineares Modell aus, um ein gutes Ergebnis zu erzielen.

---

## 11. Herausforderungen

- **Overfitting erkennen:** Der Ergebnis des Default-Baums wirkt mit AUC = 0,620 zunächst schwach. Durch den Vergleich mit dem Trainings-AUC (1,0) wurde klar, dass das Problem Overfitting und nicht fehlende Modellstärke ist und eine Probe mit verschiedenen Tiefen bestärkte diese Vermutung.
- **`auc == balanced_acc` als weiterer Overfitting-Hinweis:** Ein voll ausgewachsener Baum hat reine Blätter und gibt daher nur 0/1-Wahrscheinlichkeiten aus. Für einen 0/1-Score gilt 'AUC = (TPR + TNR) / 2', also genau die balanced Accuracy. Das bestätigt die reinen Blätter, ist aber nur ein Indiz. Der wirkliche Overfitting-Nachweis ist der große Abstand zwischen Trainings-AUC (1,0) und Validierungs-AUC (0,62) wobei ein Trainings-AUC von 1,0 darauf hindeutet, dass das Modell die Trainingsdaten auswendig gelernt hat und daher auf ihnen exakt antworten kann.
- **Wahl der Tiefe des Entscheidungsbaums:** Die beste Tiefe hängt von der Metrik ab. Wenn man AUC betrachtet ist es die Tiefe 8, beim Betrachten von F1/balanced Accuracy eher 10. Da Kaggle mit AUC bewertet, fiel die Wahl auf 8.
- **Laufzeit:** Der Tiefenvergleich (mehrere Bäume) und der Random Forest (100 Bäume) auf rund 560.000 Trainingszeilen dauerten spürbar länger als die logistische. Abhilfe schaffte teilweise der Parameter `n_jobs=-1` beim Random Forest.

---

## 12. Ausblick

**Aufbauend auf den Ergebnissen wären folgende Punkte denkbar**
- **Feature Importance:** Die Wichtigkeit der Merkmale des Random Forest mit den Gewichten der logistischen Regression vergleichen, z.B. um die Rolle von `perceived_ai_job_risk` oder anderen Merkmalen genauer zu untersuchen.
- **Fairness-Check:** Prüfen, ob das Modell für alle Gruppen (z.B. `gender`) gleich gut vorhersagt. (VL 5, Bias)
- **Permutationstest:** Untersuchen, ob der Unterschied zwischen den besten Modellen statistisch signifikant ist (VL 5).

---

## 13. Quellen

- Kaggle Playground Series S6E12: https://www.kaggle.com/competitions/playground-series-s6e12
- Employee Attrition & HR Analytics 2026: https://www.kaggle.com/datasets/uditjain13/employee-attrition-and-hr-analytics-2026
- Vorlesungsfolien der KI-Vorlesung, Michaela Regneri, HAW Hamburg, WS 2026/27