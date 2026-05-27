# 👋 Hi, I'm Teoman

Backend & ML Engineer building production AI systems — from SHAP-powered explainability pipelines to distributed PyQt5 desktop apps. Currently studying Computer Engineering (English) at Atatürk University.

---

# What I Build

- **Predictive AI Modeling:** Regression pipelines with Gradient Boosting Regressors for multi-domain RUL forecasting. Optimized via Huber Loss for sensor noise robustness; validated with TimeSeriesSplit to prevent data leakage.
- **Mathematical Optimization:** Multi-objective evolutionary algorithms (NSGA-II) to balance conflicting metrics (R² vs RMSE) on Pareto fronts, paired with physics-informed simulation engines.
- **Asynchronous Architectures:** Non-blocking event loops with QThread and async polling — keeping UIs reactive during heavy SHAP computations or continuous network sync.
- **Security & Data Isolation:** Cryptographic hashing (bcrypt, Werkzeug) + strict Role-Based Access Control (RBAC) for secure multi-tenant data isolation.
- **Data Integrity:** Clean NoSQL/relational schemas with cascading deletion pipelines and audit logging for distributed client consistency.

---

#  Tech Stack

| Layer | Technologies |
|---|---|
| **Languages** | Python, JavaScript, SQL |
| **Web & Backend** | Flask, Node.js, RESTful API, Session Management |
| **Data & ML** | Pandas, NumPy, Scikit-Learn, PyMoo (NSGA-II), SHAP |
| **Database & Security** | MongoDB, MSSQL, bcrypt, Werkzeug, RBAC |
| **Desktop & UI** | PyQt5 (Async/Threaded architectures, Advanced Animations) |

---

# Featured Projects

###  [Vehicle RUL Predictor & Multi-Objective Optimization System](https://github.com/[kullaniciadiniz]/[repo-adi])
> Production-grade Multi-Task Learning system forecasting Remaining Useful Life across 8 failure modes from industrial vehicle telemetry.

- **Grouped MTL Architecture:** Domain-grouped feature sharing (battery, engine, brake, vibration) — cross-utilizing odometer readings and ambient temperature across failure models for predictive synergy
- **Physics-Informed Data Engines:** Synthetic edge-case data generation using physics-based degradation curves (exponential voltage drop under freezing temps) to safely simulate critical failure boundaries
- **NSGA-II Optimization:** pymoo-based multi-objective optimizer balancing Weighted R² and Weighted RMSE, auto-converging to a Pareto-optimal cross-task weighting solution
- **Explainable AI (XAI):** SHAP TreeExplainer for global Beeswarm feature importance plots + real-time Waterfall graphs decoding single-vehicle black-box predictions
- **Async PyQt5 GUI:** QThread polling prevents UI freeze during training and live SHAP computation

`Python` `Scikit-Learn` `PyMoo` `SHAP` `PyQt5` `Pandas`

---

###  [TheoToDo — Distributed Task & Operations Platform](https://github.com/[kullaniciadiniz]/[repo-adi])
> Enterprise-grade team synchronization dashboard handling concurrent client states and secure transactions over LAN.

- **Distributed State Sync:** QTimer-driven async polling against central MongoDB — real-time cross-client consistency without blocking the UI event loop
- **Cryptographic Auth & RBAC:** bcrypt salt+hash authentication with strict role isolation (admin provisioning vs. employee read/write)
- **Cascading Data Lifecycle:** NoSQL deletion routines that purge all nested collections (tasks, notes) on user removal — zero orphaned documents
- **High-End Qt UI:** Custom stylesheets + QVariantAnimation with QEasingCurve.InOutQuad for smooth palette transitions on hover events

`Python` `PyQt5` `MongoDB` `Flask` `bcrypt` `RBAC`

---

# Connect

Email: teomansafakyuksel@hotmail.com
