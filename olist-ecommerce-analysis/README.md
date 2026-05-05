# 📦 Olist E-Commerce Analysis

Analisi end-to-end del dataset Olist, un marketplace brasiliano che connette
piccoli venditori con clienti su tutto il territorio nazionale.
I dati coprono il periodo 2016–2018 e includono oltre 100.000 ordini reali.

---

## 🎯 Domande di Business

1. Quali categorie di prodotto hanno generato più revenue e come è cambiato il mix nel tempo?
2. Come è cresciuto il business Olist tra 2016 e 2018?
3. Quali regioni del Brasile hanno i tempi di consegna peggiori?
4. Esiste una correlazione tra ritardo nella consegna e recensione negativa?
5. I clienti che acquistano prodotti più costosi sono più esigenti?
6. È possibile predire un ritardo prima che avvenga?

---

## 🗂️ Struttura del Progetto

| File | Contenuto |
|---|---|
| `01_data_loading_cleaning.ipynb` | Caricamento dei 9 CSV, merge, pulizia e feature engineering |
| `02_eda_crescita.py` | Analisi della crescita del business e delle categorie prodotto |
| `03_eda_consegne.py` | Performance delle consegne per regione e analisi geografica |
| `04_eda_soddisfazione.py` | Soddisfazione clienti, correlazione ritardi e fasce di prezzo |
| `05_ml_churn.py` | Modello predittivo per identificare clienti a rischio abbandono (churn) |

---

## 🛠️ Stack

- **Python** — pandas, matplotlib, seaborn, folium, scikit-learn
- **Ambiente** — Google Colab + VS Code
- **Dati** — [Olist Brazilian E-Commerce (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

---

## 📊 Key Findings

> *Questa sezione verrà completata al termine dell'analisi*

- 📈 **Crescita:** ...
- 🚚 **Consegne:** ...
- 😊 **Soddisfazione:** ...
- 🤖 **ML:** ...

---

## ▶️ Come Eseguire il Progetto

1. Clona il repo
```bash
   git clone https://github.com/tuousername/olist-analysis.git
   cd olist-analysis
```

2. Scarica il dataset da Kaggle e posiziona i CSV nella cartella `data/`

3. Installa le dipendenze
```bash
   pip install -r requirements.txt
```

4. Apri i notebook in ordine su Google Colab o VS Code

---

## 📁 Struttura delle Cartelle
```
olist-analysis/
├── 01_data_loading_cleaning.ipynb
├── 02_eda_crescita.py
├── 03_eda_consegne.py
├── 04_eda_soddisfazione.py
├── 05_ml_churn.py
├── data/
│   └── (CSV originali Olist)
├── data_cleaning/
│   ├── consegnati.csv
│   └── dataframe.csv
├── analisi/
│   └── immagini/
│       └── (grafici e mappe output)
├── requirements.txt
└── README.md
```

---

## 👤 Autore

Mattia Tiberia
[LinkedIn](#) · [GitHub](#)
```

---

Mappa — Choropleth link: file:///var/folders/yg/kykhwd1n2vlgl08b118p2frw0000gn/T/folium_h6wvkbl4.html
Heatmap link: file:///var/folders/yg/kykhwd1n2vlgl08b118p2frw0000gn/T/folium_urqr8mc7.html

---

Tre cose da fare subito su GitHub:

**1. `.gitignore`** — aggiungi questi pattern per non committare i CSV (pesanti) e i file inutili:
```
data/*.csv
.DS_Store
__pycache__/
.ipynb_checkpoints/