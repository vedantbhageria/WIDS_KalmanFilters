# Kalman Filters for Pair Trading

Pair trading is a market-neutral strategy. You find two assets whose prices move together, such as two banks or two IT companies exposed to the same economic forces, and watch the spread between them. When the spread becomes unusually large, you short the asset that looks expensive and buy the one that looks cheap, expecting the spread to return to normal. Because you hold one long position and one short position, broad market moves largely cancel out, and the profit comes from the relationship between the two assets rather than from the direction of the market.

The hard part is the **hedge ratio**: how many units of one asset to hold against each unit of the other. The usual approach estimates it once from historical data with a linear regression. But relationships between companies change over time, as business mix, market conditions and sector dynamics shift, so a fixed ratio slowly goes stale. A **Kalman filter** handles this by treating the hedge ratio as a hidden quantity that changes over time and updating its estimate with every new price. It also gives you a measure of how uncertain that estimate is. Kalman filters have wide-ranging applications beyond finance: navigation and spacecraft guidance, object tracking, and sensor fusion in robotics, where readings from several noisy sensors are combined into one reliable estimate.

In this project we will build all of this from the basics:

- the mathematics behind Kalman filters
- methods to find pairs of assets that genuinely move together
- a simple backtester to test the strategy honestly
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
