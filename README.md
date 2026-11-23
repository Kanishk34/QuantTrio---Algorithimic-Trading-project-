# QuantTrio---Algorithimic-Trading-project-
# 📈 QuantTrio

### Building. Backtesting. Learning the Quantitative Way.

**QuantTrio** is a collaborative student project exploring the intersection of **Python, quantitative finance, statistics, and algorithmic trading**.

Our goal is to understand how trading strategies work, build them from scratch, test them against historical Indian stock market data (NSE), and evaluate their performance through systematic backtesting and paper trading.

We believe in learning by building — testing ideas, questioning results, and documenting failures just as carefully as successes.

---

## 🧭 Project Overview

| | Details |
|---|---|
| **Project** | QuantTrio |
| **Domain** | Quantitative Finance & Algorithmic Trading |
| **Market** | Indian Stock Market (NSE) |
| **Language** | Python |
| **Approach** | Research → Build → Backtest → Evaluate → Paper Trade |
| **Project Type** | Collaborative Learning Project |

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-Version%20Control-F05032?style=for-the-badge&logo=git&logoColor=white)

## 🎯 Our Mission

We aim to develop a strong foundation in quantitative research and algorithmic trading through four major objectives:

- **Learn:** Develop practical skills in Python, pandas, statistics, Git, and financial markets.
- **Build:** Create a modular backtesting framework to implement and test trading strategies.
- **Evaluate:** Measure strategy performance honestly, accounting for transaction costs and other realistic constraints.
- **Experiment:** Paper trade selected strategies, maintain a public experiment log, and learn from both successful and unsuccessful results.

## 👥 Meet the Team

Three members. Three areas of focus. One shared objective.

| Member | Role | Responsibilities |
|:---:|---|---|
| **Naitik** | 📊 Quant Researcher | Statistical analysis, strategy rules, performance evaluation |
| **Kanishk** | 💻 Developer | Code architecture, backtesting engine, future broker API integration |
| **Sonu** | 📈 Data & Analysis | Data collection, cleaning, visualizations, documentation |

We work independently on our respective areas while collaborating on research, implementation, and strategy evaluation.

## 🗺️ Development Roadmap

Our development follows a structured learning path.

- [x] **Phase 1 — Foundation & Setup**
  - Set up the development environment.
  - Establish GitHub repository and team workflow.
  - Begin learning financial market fundamentals.

- [ ] **Phase 2 — Market Data & Python**
  - Understand historical NSE market data.
  - Learn data collection and preprocessing.
  - Explore pandas, NumPy, and financial time series.

- [ ] **Phase 3 — First Trading Strategy**
  - Independently implement a 50/200-day Moving Average Crossover.
  - Compare implementations and results.
  - Understand entry and exit signals.

- [ ] **Phase 4 — Backtesting Framework**
  - Develop reusable backtesting components.
  - Calculate returns and performance metrics.
  - Account for transaction costs.

- [ ] **Phase 5 — Strategy Research**
  - Explore additional quantitative strategies.
  - Compare performance across different periods.
  - Investigate weaknesses and limitations.

- [ ] **Phase 6 — Paper Trading**
  - Select strategies for simulated trading.
  - Maintain a public paper-trading log.
  - Evaluate real-time performance without risking real money.

## 📂 Repository Structure

```text
QuantTrio/
│
├── data/                 # Data collection and cleaning scripts
│
├── src/                  # Reusable Python modules
│   ├── loaders/          # Data loading utilities
│   ├── strategies/       # Trading strategy implementations
│   └── returns/          # Return calculations
│
├── research/             # Statistical research and strategy studies
│
├── notebooks/            # Jupyter notebooks, experiments and charts
│
├── docs/                 # Documentation and experiment logs
│   └── experiment_log.md
│
├── requirements.txt      # Project dependencies
├── .gitignore            # Files excluded from Git
└── README.md             # Project documentation
```

## 🚀 Getting Started

Want to explore or contribute to QuantTrio? Follow these steps.

### 1. Clone the repository

```bash
git clone <repo-url>
cd QuantTrio
```

### 2. Set up your Python environment

Make sure you have Python 3.10 or newer installed.

```bash
python -m venv .venv
```

Activate the environment:

**Windows:**
```bash
.venv\Scripts\activate
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Verify installation

```bash
python -c "import pandas, numpy, matplotlib; print('Environment ready!')"
```

## 🤝 Our GitHub Workflow

We follow a collaborative development workflow to keep the project organized.

1. **Branch out:** Never work directly on `main`. Create your own feature branch.
2. **Build:** Work on your assigned task independently.
3. **Commit:** Make small, meaningful commits with descriptive messages.
4. **Pull Request:** Open a PR when your work is ready.
5. **Review:** Get another team member to review your changes.
6. **Merge:** Merge into `main` after approval.

Example:

```bash
git checkout -b k-backtesting
git add .
git commit -m "Add initial backtesting module"
git push origin k-backtesting
```

**Important rules:**
- Never commit API keys, passwords, or private credentials.
- Avoid uploading large raw market datasets.
- Keep code modular and documented.
- Record experiments and their outcomes in `docs/experiment_log.md`.
- Keep `main` stable and functional.

## 📊 Research & Experimentation

We don't want to build strategies that merely look profitable on paper.

Every experiment should document:

- Strategy logic and assumptions.
- Dataset and testing period.
- Entry and exit conditions.
- Transaction costs considered.
- Returns and relevant performance metrics.
- Limitations, unexpected outcomes, and failed experiments.

**A failed experiment is still useful research.**

## 📍 Current Progress

<kbd>MONTH 01 · WEEK 01</kbd>

**Current focus:** Environment setup and financial market fundamentals.

**Next major checkpoint — Week 4:**

All three members will independently implement the **50/200-day Moving Average Crossover Strategy**, compare their implementations, and discuss differences in their results.

Results and research findings will be published here as the project develops.

---

## 📚 Learning Resources

- [Zerodha Varsity](https://zerodha.com/varsity/) — Understanding financial markets and trading.
- [Python Documentation](https://docs.python.org/3/) — Python fundamentals.
- [Pandas Documentation](https://pandas.pydata.org/docs/) — Data manipulation and analysis.
- [NumPy Documentation](https://numpy.org/doc/) — Numerical computing.
- [Matplotlib Documentation](https://matplotlib.org/stable/) — Data visualization.

---

## ⚠️ Disclaimer

QuantTrio is strictly an **educational and research project**.

- All strategies are developed using historical market data and simulated paper trading.
- No real-money trading or investment management is intended.
- Historical performance does not guarantee future results.
- Nothing in this repository constitutes financial or investment advice.

---

<div align="center">

### Three Minds. One Market. Endless Experiments.

**QuantTrio © 2026**

*Built with Python, curiosity, and a little obsession with the markets.*

</div>