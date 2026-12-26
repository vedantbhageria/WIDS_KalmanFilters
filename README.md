# Kalman Filters for Pair Trading

Pair trading is a market-neutral strategy. You find two assets whose prices move together, such as two banks or two IT companies exposed to the same economic forces, and watch the spread between them. When the spread becomes unusually large, you short the asset that looks expensive and buy the one that looks cheap, expecting the spread to return to normal. Because you hold one long position and one short position, broad market moves largely cancel out, and the profit comes from the relationship between the two assets rather than from the direction of the market.

The hard part is the **hedge ratio**: how many units of one asset to hold against each unit of the other. The usual approach estimates it once from historical data with a linear regression. But relationships between companies change over time, as business mix, market conditions and sector dynamics shift, so a fixed ratio slowly goes stale. A **Kalman filter** handles this by treating the hedge ratio as a hidden quantity that changes over time and updating its estimate with every new price. It also gives you a measure of how uncertain that estimate is. Kalman filters have wide-ranging applications beyond finance: navigation and spacecraft guidance, object tracking, and sensor fusion in robotics, where readings from several noisy sensors are combined into one reliable estimate.

In this project we will build all of this from the basics:

- the mathematics behind Kalman filters
- methods to find pairs of assets that genuinely move together
- the Expectation–Maximisation algorithm, to learn the filter's parameters from data instead of tuning them by hand
- if time permits, an extension to hedging one stock against several others

## Setup

```bash
pip install numpy pandas matplotlib jupyter
```

## Kalman filter reading

As you read the material below, go through **`kalman_prerequisites.pdf`**. It'll help in covering some of the background the papers assume: random vectors, covariance matrices, how covariance propagates through linear maps, matrix calculus, and a full derivation of the Kalman gain. Watch this video to get a hang of the motivation behind kalman filters: <https://www.youtube.com/watch?v=mwn8xhgNpFY>

Read in this order:

1. **Welch & Bishop, _An Introduction to the Kalman Filter_** (UNC TR 95-041): a short, standard reference. Read Section 1, "The Discrete Kalman Filter".  
   <https://techreports.cs.unc.edu/papers/95-041.pdf>
2. **GeeksforGeeks: Kalman Filter in Python**: a short NumPy implementation to connect the equations to code.  
   <https://www.geeksforgeeks.org/python/kalman-filter-in-python/>
3. **[Original paper] R. E. Kalman (1960), _A New Approach to Linear Filtering and Prediction Problems_**, Transactions of the ASME, Journal of Basic Engineering 82(1): 35–45. _Optional:_ the historical source, more abstract than Welch & Bishop.  
   <https://www.cs.unc.edu/~welch/kalman/kalmanPaper.html> (DOI: `10.1115/1.3662552`)

## Week 1 Pacing & Submission

**Required for Week 1:**
1. Complete `01_python_basics.ipynb`, `02_numpy_and_statistics.ipynb`, and `03_pandas.ipynb` (with all cells run and outputs visible).
2. Watch the Kalman Filter motivation video and read `kalman_prerequisites.pdf` **Sections 1–7 and Section 10** (we will cover Sections 8–9, 11, and Welch & Bishop in Week 2).

> **Already comfortable with Python, NumPy, and Pandas?** Feel free to skim `01`–`03` and jump straight into the **Pair Trading & Finance Motivation** section below. Otherwise, this reading stretches into Week 2.

---

## Pair Trading & Finance Motivation (Start late Week 1 / Week 2)

Individual stock prices generally behave like random walks, they do not reliably revert to a fixed mean. However, two companies exposed to the same economic drivers (e.g., two banks or two IT firms) often share a long-term equilibrium. While each stock wanders on its own, their **spread** ($S_t = p_{A,t} - \beta p_{B,t}$) can be **stationary** meaning it fluctuates around a stable mean. This property is called **cointegration**, and it is what makes pair trading work:

- **When the spread is unusually high** (positive z-score): Stock A is overpriced relative to Stock B $\rightarrow$ short A, buy $\beta$ units of B.
- **When the spread is unusually low** (negative z-score): Stock A is underpriced relative to Stock B $\rightarrow$ buy A, short $\beta$ units of B.
- **When the spread reverts to its mean**: close both positions and pocket the convergence.

Because you are simultaneously long one stock and short the other, broad market moves largely cancel out (**market neutrality**). The catch is that $\beta$ (the hedge ratio) drifts over time which is where the **Kalman Filter** comes in.

### Reading List
1. **Pairs Trading Basics:** [What Is Pairs Trading? (Fidelity)](https://www.fidelity.com/learning-center/trading-investing/trading/pairs-trading) or [Pairs Trading Overview (CFI)](https://corporatefinanceinstitute.com/resources/capital_markets/pairs-trading/) — quick, intuitive introductions to market neutrality, spreads, and long/short legs.
2. **Cointegration, Mean Reversion & Z-Scores:** [Pairs Trading: Complete Strategy Guide (Quantt)](https://www.quantt.co.uk/resources/pairs-trading-guide) — read the sections on *The Theory Behind Pairs Trading* and *How to Find Pairs* to see why cointegration beats simple correlation and how regime changes break pairs.

---

## Week 2/3: Cointegration & Finding Pairs

Pair trading only works if the spread comes back. High correlation does not guarantee that: two stocks can move together day to day and still drift apart for good, and even unrelated random walks often look correlated. A **cointegration test** checks whether the spread itself is stationary, so we use it to decide which pairs are worth trading.

### Reading List
1. **Why Cointegration:** [Pairs Trading: Complete Strategy Guide (Quantt)](https://www.quantt.co.uk/resources/pairs-trading-guide), section *The Theory Behind Pairs Trading*, then slides 14–16 below. We trade the spread expecting it to return to its mean, and cointegration is what gives it a stable mean to return to.
2. **Pairs Trading Slides:** [Pairs Trading (Daniel Palomar, HKUST)](https://palomar.home.ece.ust.hk/MAFS5310_lectures/slides_pairs_trading.pdf). Focus on slides 4–25; the Kalman filter part (slides 34–48) is for later.

**The tests** (read in this order)

3. **Dickey–Fuller / ADF:** is a single series a random walk? [Dickey–Fuller test (Wikipedia)](https://en.wikipedia.org/wiki/Dickey%E2%80%93Fuller_test) for the idea.
4. **ADF and KPSS in Python:** [Stationarity and detrending (statsmodels)](https://www.statsmodels.org/stable/examples/notebooks/generated/stationarity_detrending_adf_kpss.html). KPSS flips the null hypothesis, so it is a useful cross-check on ADF.
5. **Engle–Granger:** are two series cointegrated? [Cointegration: The Engle and Granger Approach (Warwick notes)](https://warwick.ac.uk/fac/soc/economics/staff/gboero/personal/hand2_cointeg.pdf). Focus on Sections 1–4, which also cover spurious regression.
6. **Johansen** _(optional, for more than two assets)_: [Johansen Cointegration Test: Practical Guide (Quantt)](https://www.quantt.co.uk/resources/johansen-cointegration-test).

**Worked examples**

7. **Oil prices:** [Cointegration Testing (arch documentation)](https://arch.readthedocs.io/en/stable/unitroot/unitroot_cointegration_examples.html), using Engle–Granger.
8. **Real stocks and ETFs:** [Cointegration Tests & Pairs Trading (notebook)](https://cocalc.com/github/packtpublishing/machine-learning-for-algorithmic-trading-second-edition/blob/master/09_time_series_models/05_cointegration_tests.ipynb), comparing Engle–Granger and Johansen.
9. **Python function you will use:** [`coint` (statsmodels)](https://www.statsmodels.org/stable/generated/statsmodels.tsa.stattools.coint.html)
