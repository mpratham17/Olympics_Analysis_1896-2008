# 🏅 Olympics Data Analysis

A data analysis project exploring **120 years of Summer Olympics data (1896–2008)** using Python, Pandas, and Matplotlib.

---

## 📁 Project Structure
```
olympics-data-analysis/
│
|
│── olympics_1896_2004.csv      # Historical data (Athens 1896 to Athens 2004)
│── olympics_2008.csv           # Beijing 2008 data
│── olympics_all.csv            # Combined cleaned dataset (1896–2008)
│
├── Pandas_essential.ipynb      # Data cleaning, merging & pandas fundamentals
├── Olympic_Dashboard.ipynb     # Analysis & visualizations
└── README.md
```

---

## 📓 Notebooks

### 1. `Olympics_Data_Cleaning.ipynb` — Data Cleaning & Preparation
Covers the full data pipeline from raw CSVs to a clean, merged dataset:

- Loading two separate datasets (1896–2004 and 2008) and merging them
- Renaming columns for consistency
- Handling missing values (`fillna`, `dropna`)
- Removing duplicates
- Type casting (categories, int64)
- **Data validation** — cross-checking Gender vs Event_Gender fields and correcting mismatches
- Date parsing with mixed formats using `pd.to_datetime`
- String operations, filtering, sorting
- `pd.merge` and `pd.concat` (both axes)

### 2. `Olympic_Dashboard.ipynb` — Analysis & Visualizations
Explores the cleaned dataset to answer questions like:

- Which sport has the most events?
- How has women's participation grown over the decades?
- Which countries dominated each sport?
- How did USA, USSR and China compare over the years?
- Who are the most decorated Olympic athletes of all time?
- Which country dominated each decade?

---

## 📊 Key Findings

- **USA** has the most total medals (4,335), dominating sports like Aquatics, Athletics, and Rowing
- **USSR** dominated the 1960s–1980s before dissolving after 1988
- **Women's participation** grew from near zero in 1896 to almost equal representation by 2008
- **Michael Phelps** leads with 14 Gold medals across the dataset
- **Gymnastics** was dominated by USSR (290 medals), **Fencing** by Italy (312), **Judo** by Japan

---

## 🛠️ Tools & Libraries

- Python 3.x
- Pandas
- Matplotlib
- Seaborn (partially)

---

## 🗃️ Dataset

The data covers **Summer Olympics only**, from **1896 (Athens)** to **2008 (Beijing)**.

Each row represents one medal won by one athlete and includes:

| Column | Description |
|--------|-------------|
| `Year` | Olympic year |
| `City` | Host city |
| `Sport` | Sport category |
| `Discipline` | Specific discipline |
| `Athlete_Name` | Athlete's name |
| `NOC` | National Olympic Committee code (country) |
| `Gender` | Men / Women |
| `Event` | Specific event |
| `Event_Gender` | M / W / X (mixed) |
| `Medal` | Gold / Silver / Bronze |
| `Position` | Finishing position |

---

## 🚀 How to Run

1. Clone the repository:
```bash
   git clone https://github.com/mpratham17/Olympics_Analysis_1896-2008.git
   cd Olympics_Analysis_1896-2008
```

2. Install dependencies:
```bash
   pip install pandas matplotlib seaborn jupyter
```

3. Launch Jupyter:
```bash
   jupyter notebook
```

4. Open either notebook and run all cells.


---

## 📌 What I Learned

- Multi-level `groupby` with `unstack` for pivot-style analysis
- Data cleaning pipeline for real-world messy datasets
- Merging datasets from different sources with mismatched columns
- Creating meaningful visualizations with Matplotlib
- Cross-validation of data fields to catch and fix inconsistencies