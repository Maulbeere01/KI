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
- Modellvergleich (Tabelle, ROC-Kurven)

**Raffael**
- Entscheidungsbaum und Random Forest
- Präsentation