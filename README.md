### Hi, I'm Jingnan Zhang

I work at the intersection of **quantitative research, machine learning, and data engineering**. My background includes an M.A. in Economics with a focus on econometrics and two years as a quantitative researcher at a Chinese asset manager. I am currently pursuing an M.S. in Computer Science at the University of Chicago, specializing in artificial intelligence.

My interests span derivatives pricing, systematic investment strategies, and the data infrastructure that supports research and live analytics.

I am seeking **Summer 2027 internships** in quantitative research, data science, and data engineering.

---

#### Selected projects

**Binary Desk** · [Live app](https://d1d0xyc3d382a4.cloudfront.net/polymarket/)  
A live analytics platform for Polymarket's 15-minute crypto markets. It estimates digital-option values from spot volatility and compares them with market prices every second.

Built on AWS, the platform combines a 727-million-tick HDFS dataset, nightly Hive and Spark batch jobs, and a Kafka → Spark Structured Streaming → HBase pipeline. A serverless web app serves the results, and a TLA+ model checks the handoff between batch and streaming views.

Tick-level evaluation exposed stale minute-level price history and showed that a time-split machine-learning model performed on par with market prices. *Code available on request.*

**Chicago Food Inspection Explorer** · [Live app](https://chicago-food-inspection-explorer.streamlit.app/)  
A collaborative project that makes ten years of Chicago food-inspection records easier to explore. It combines a normalized MySQL database of 880,000 rows with analytical SQL queries and an interactive Streamlit interface.

**[Numerical Methods for Derivatives Valuation](https://github.com/zoezhang1017/Comparative-Analysis-of-Numerical-Algorithms-for-Real-Time-Derivatives-Valuation)**  
A comparative study of convertible-bond pricing methods across 500+ bonds per day over five years. The Crank–Nicolson PDE solver achieved a mean absolute percentage error below 1%, compared with below 5% for Monte Carlo and below 8% for binomial trees.

**[Mean-Variance Sector Rotation](https://github.com/zoezhang1017/Mean_Variance_Sector_Rotation)**  
A systematic allocation framework combining price-volume factors, rolling information-coefficient screening, Bayesian optimization of rebalancing settings, and constrained mean-variance portfolio construction.

**[HFT Factor](https://github.com/zoezhang1017/HFT_Factor)**  
Research into genetic-programming factor discovery and AlphaNet-style feature extraction using bar and tick data.

---

#### Technical toolkit

**Research & modeling:** Python · C++ · PyTorch · scikit-learn · pandas  
**Data & infrastructure:** SQL · Java/Scala · Spark · Kafka · Hive · HBase · MySQL · AWS

#### Research writing

M.A. thesis: *Forecasting the yield curve with Dynamic Nelson–Siegel and machine-learning models* · [Read the thesis](https://doi.org/10.6082/uchicago.14203)
