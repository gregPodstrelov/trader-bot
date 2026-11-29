# Strategy lab results

Runs: 40   settled windows with book data: 4466   snapshots: 3,540,769   span: 2026-11-11 18:40:10 -> 2026-11-29 12:29:57 UTC
YES base rate: 0.491   median |model - mid|: 2.9c

```

## 0. Data check: is the Kalshi book live?
           snapshots  windows  %snapshots w/ quote change  median spread (c)  median ask size
series                                                                                       
KXBTC15M      724423      893                        56.3                1.0           4711.1
KXDOGE15M     642764      894                        66.5                1.0             73.1
KXETH15M      724205      893                        63.6                1.0            441.1
KXSOL15M      725040      893                        65.7                1.0            223.8
KXXRP15M      724337      893                        64.2                1.0            255.0
(The old cached data changed quotes on ~3% of snapshots. Live data should be far higher.)

## 1. Model calibration
(one snapshot per window per minute)
                  n  predicted  actual
fv                                    
(0.0, 0.05]    6618      0.015   0.032
(0.05, 0.15]   5315      0.100   0.132
(0.15, 0.3]    7854      0.226   0.256
(0.3, 0.45]   10279      0.380   0.426
(0.45, 0.55]   7931      0.498   0.538
(0.55, 0.7]    8133      0.621   0.647
(0.7, 0.85]    6059      0.771   0.816
(0.85, 0.95]   3794      0.901   0.912
(0.95, 1.0]    4711      0.985   0.983

## 2. Kalshi price calibration
(one snapshot per window per minute)
                 n  predicted  actual
mid                                  
(0.0, 0.05]   5655      0.017   0.019
(0.05, 0.15]  5051      0.098   0.109
(0.15, 0.3]   7820      0.226   0.233
(0.3, 0.45]   9280      0.380   0.396
(0.45, 0.55]  8031      0.500   0.513
(0.55, 0.7]   8501      0.622   0.603
(0.7, 0.85]   6676      0.773   0.784
(0.85, 0.95]  4402      0.902   0.910
(0.95, 1.0]   5283      0.983   0.989

## 3. Repricing speed: BTC moves >= 5 bps in 1s
% of the model's fair-value jump that the Kalshi mid has absorbed after N seconds
series          0s     1s     2s     3s     5s    10s    20s     n   edge left at +1s after fee (median, c)
KXBTC15M       40%    91%    90%    90%    89%    85%    92%   981   -0.6
KXETH15M       45%    97%    93%    95%    91%    91%    92%   914   -1.4
KXSOL15M       45%   100%   103%   104%   100%    97%    96%   781   -2.0
KXXRP15M       45%   103%   101%   100%    96%    95%    97%   814   -1.7
KXDOGE15M      40%   104%   106%   104%    98%    89%    93%   526   -3.7

## 4a. Take the gap, any time in the window
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   2c    8052   50%      0.50       0.52    -1.74c ±0.53           -1404.01    -3.3
   3c    7672   50%      0.50       0.53    -1.75c ±0.54           -1338.89    -3.2
   5c    6730   50%      0.50       0.54    -1.74c ±0.57           -1169.55    -3.0
   8c    5091   48%      0.49       0.55    -2.44c ±0.65           -1243.98    -3.8
  12c    3284   45%      0.45       0.56    -1.85c ±0.79            -607.76    -2.3

  Breakdown at the strongest threshold (12c):
  by coin:  BTC -2.9c (n=645)  DOGE -0.9c (n=1002)  ETH -2.7c (n=563)  SOL -0.6c (n=529)  XRP -2.7c (n=545)
  by day:   5 of 19 days positive; worst day -6.5c/contract, best +3.7c
  11-11:-3c 11-12:-3c 11-13:-2c 11-14:-1c 11-15:+1c 11-16:+4c 11-17:+1c 11-18:-4c 11-19:-2c 11-20:+2c 11-21:-3c 11-22:-6c 11-23:-1c 11-24:-2c 11-25:+1c 11-26:-6c 11-27:-5c 11-28:-6c 11-29:-1c

## 4b. Last 3 minutes only
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   2c    4125   41%      0.42       0.46    -1.51c ±0.58            -624.70    -2.6
   3c    3736   40%      0.40       0.45    -1.74c ±0.63            -648.53    -2.8
   5c    3157   38%      0.39       0.46    -2.15c ±0.71            -679.76    -3.1
   8c    2481   37%      0.38       0.47    -1.90c ±0.83            -470.54    -2.3

  Breakdown at the strongest threshold (8c):
  by coin:  BTC -0.4c (n=472)  DOGE -1.7c (n=568)  ETH -2.5c (n=517)  SOL -1.6c (n=453)  XRP -3.3c (n=471)
  by day:   6 of 19 days positive; worst day -8.1c/contract, best +4.4c
  11-11:-0c 11-12:-4c 11-13:-1c 11-14:-1c 11-15:-2c 11-16:+2c 11-17:+3c 11-18:-8c 11-19:+1c 11-20:+2c 11-21:-4c 11-22:-2c 11-23:+4c 11-24:+3c 11-25:-4c 11-26:-3c 11-27:-5c 11-28:-8c 11-29:-5c

## 4c. Mid window only (3-12 min left)
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   3c    6861   50%      0.50       0.54    -2.09c ±0.55           -1435.16    -3.8
   5c    5692   49%      0.50       0.54    -1.86c ±0.61           -1059.46    -3.1
   8c    3955   47%      0.49       0.56    -2.72c ±0.73           -1073.96    -3.7

## 4d. Long shots only (fill price <= 20c)
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   3c    5968   47%      0.47       0.52    -1.88c ±0.49           -1124.62    -3.9
   5c    4869   44%      0.45       0.51    -1.97c ±0.54            -959.72    -3.7
   8c    3269   38%      0.38       0.48    -1.73c ±0.66            -565.68    -2.6
```

How to read: fills use the book ~1s after the signal, with the taker fee. An edge is believable only with t-stat > 2 AND most days positive.
