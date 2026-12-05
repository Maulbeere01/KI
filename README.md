# KI Praktikum 2: Predicting Employee Attrition

Kaggle-Challenge [S6E12](https://www.kaggle.com/competitions/playground-series-s6e12)

## Setup

```bash
git fetch
git switch p2-ml
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

## Daten

Auf der [kaggle](https://www.kaggle.com/competitions/playground-series-s6e12) "Join Competition" klicken, dann:

```bash
kaggle auth login
kaggle competitions download -c playground-series-s6e12 -p data
cd data && unzip playground-series-s6e12.zip && rm playground-series-s6e12.zip && cd ..
```

## Aufteilung

**Ben**
- Datenanalyse
- Vorverarbeitung und Evaluationsfunktion
- Baseline und logistische Regression

**Raffael**
- Entscheidungsbaum und Random Forest (Pipeline wie bei `logreg`, Ergebnisse in `results` eintragen)
- Modellvergleich: Tabelle aus `results` (`pd.DataFrame(results).T`) und ROC-Kurven aller Modelle in einem Plot


## Was man noch machen könnte

**Mögliche Vertiefungen** (Vorschläge, je nach Zeit)
- Overfitting-Kurve: Baumtiefe 1 bis ca. 20, Trainings- und Validierungs-AUC in einem Plot (VL 4, Bias-Variance)
- Was beeinflusst die Kündigung? Feature Importance des Random Forest neben den Gewichten der logistischen Regression, z. B. Rolle von `perceived_ai_job_risk`
- Fairness-Check: Ist das Modell für alle Gruppen (z. B. `gender`) gleich gut? (VL 5, Bias)
- Permutationstest: Ist der Unterschied zwischen den besten Modellen signifikant? (VL 5)


**Weitere Modelle aus der Vorlesung die bei uns keinen Sinn machen**
- kNN (VL 4): bei 560k Trainingszeilen sehr langsam (jede Vorhersage sucht durch alle Punkte) => höchstens auf einer Stichprobe, z. B. 50k
- SVM (VL 5): Training skaliert schlecht auf so viele Datenpunkte => ebenfalls nur auf einer Stichprobe sinnvoll
- lineare/polynomiale Regression (VL 3): sagt Zahlen vorher, keine Klassen => passt nicht zur Aufgabe
- Gradient Boosting: nicht in der VL, aber State of the Art für tabellarische Daten => eher für den Ausblick