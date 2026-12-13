### Hi, I'm Jingnan Zhang

M.S. Computer Science student at the University of Chicago (Artificial Intelligence specialization, Dec. 2027), after an M.A. in Economics (econometrics) and 18 months as a quantitative researcher at a Chinese asset manager.

I work on **quantitative research** (derivatives pricing, factor and relative-value signals, portfolio risk) and the **data systems** behind it (Spark, Kafka, Hive, HBase, SQL, AWS).
I am looking for **Summer 2027 internships** in quantitative research and data science / data engineering.

---

#### Featured projects

**Binary Desk: a live monitor for Polymarket's 15-minute crypto markets** · [live app](https://d1d0xyc3d382a4.cloudfront.net/polymarket/)
Prices each "Up or Down" market as a digital option from spot volatility and compares it with the market every second.
A Lambda architecture on AWS: an immutable HDFS master dataset (727M ticks), nightly Hive + Spark batch jobs, Kafka → Spark Structured Streaming → HBase for live views, and a serverless web app (CloudFront, API Gateway, Lambda). The batch/speed hand-off is checked with a TLA+ model.
Finding: the exchange's minute history is stale; on tick data the market beats the fair value, and a time-split Spark ML model only ties it (Brier 0.16283 vs. 0.16289).
*Course project for MPCS 53014 Big Data Application Architecture; code available on request.*

**Chicago Food Inspection Explorer** · [live app](https://chicago-food-inspection-explorer.streamlit.app/)
A 3NF MySQL database (7 tables, 3 views, 880K rows) of ten years of City of Chicago food inspections, with 8 analytical queries and a Streamlit interface. Team project for MPCS 53001 Databases.

**[Comparative Analysis of Numerical Algorithms for Real-Time Derivatives Valuation](https://github.com/zoezhang1017/Comparative-Analysis-of-Numerical-Algorithms-for-Real-Time-Derivatives-Valuation)**
Convertible-bond pricing with a Crank–Nicolson PDE solver benchmarked against Monte Carlo and binomial trees on 500+ bonds per day over five years (MAPE under 1% vs. under 5% and under 8%).

**[Mean-Variance Sector Rotation](https://github.com/zoezhang1017/Mean_Variance_Sector_Rotation)**
Price-volume factors filtered by rolling IC, Bayesian search over rebalancing settings, constrained mean-variance allocation.

**[HFT Factor](https://github.com/zoezhang1017/HFT_Factor)**
Genetic-programming factor mining and AlphaNet-style feature extraction on bar and tick data.

**Algorithms coursework (MPCS 55001)**
Implemented and tested in Python: closest pair of points (divide and conquer), randomized select, 0/1 knapsack (dynamic programming), an augmented balanced BST for order statistics, Tarjan's strongly connected components, Dijkstra's shortest paths and minimum spanning trees. *Code kept private under the course's academic-integrity policy.*

---

#### Coursework at UChicago
Algorithms · Databases · Big Data Application Architecture · Mathematical Toolkit · Quantitative Trading Strategies

#### Tools
Python · SQL · C++ · Java/Scala · Spark · Kafka · Hive · HBase · MySQL · AWS · PyTorch · scikit-learn · pandas

#### Writing
M.A. thesis: *Forecasting the yield curve with Dynamic Nelson–Siegel and machine-learning models* · [doi.org/10.6082/uchicago.14203](https://doi.org/10.6082/uchicago.14203)
