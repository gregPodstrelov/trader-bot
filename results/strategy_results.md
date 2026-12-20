# Strategy lab results

Runs: 78   settled windows with book data: 8619   snapshots: 6,773,300   span: 2026-11-11 18:40:10 -> 2026-12-20 17:29:47 UTC
YES base rate: 0.495   median |model - mid|: 2.8c

```

## 0. Data check: is the Kalshi book live?
           snapshots  windows  %snapshots w/ quote change  median spread (c)  median ask size
series                                                                                       
KXBTC15M     1400832     1726                        57.9                1.0           4981.5
KXDOGE15M    1202631     1721                        61.8                1.0             89.0
KXETH15M     1391446     1725                        59.8                1.0            454.5
KXSOL15M     1392597     1724                        59.9                1.0            249.0
KXXRP15M     1385794     1723                        60.7                1.0            250.0
(The old cached data changed quotes on ~3% of snapshots. Live data should be far higher.)

## 1. Model calibration
(one snapshot per window per minute)
                  n  predicted  actual
fv                                    
(0.0, 0.05]   11916      0.015   0.030
(0.05, 0.15]   9742      0.099   0.130
(0.15, 0.3]   14487      0.227   0.260
(0.3, 0.45]   19432      0.380   0.420
(0.45, 0.55]  15803      0.498   0.533
(0.55, 0.7]   16075      0.621   0.640
(0.7, 0.85]   11919      0.772   0.794
(0.85, 0.95]   7630      0.902   0.911
(0.95, 1.0]    9104      0.985   0.983

## 2. Kalshi price calibration
(one snapshot per window per minute)
                  n  predicted  actual
mid                                   
(0.0, 0.05]   10586      0.017   0.017
(0.05, 0.15]   9045      0.098   0.109
(0.15, 0.3]   14226      0.227   0.238
(0.3, 0.45]   18019      0.380   0.396
(0.45, 0.55]  16116      0.500   0.511
(0.55, 0.7]   16844      0.621   0.608
(0.7, 0.85]   12825      0.773   0.769
(0.85, 0.95]   8232      0.902   0.909
(0.95, 1.0]   10224      0.983   0.989

## 3. Repricing speed: BTC moves >= 5 bps in 1s
% of the model's fair-value jump that the Kalshi mid has absorbed after N seconds
series          0s     1s     2s     3s     5s    10s    20s     n   edge left at +1s after fee (median, c)
KXBTC15M       46%    90%    90%    91%    87%    83%    87%  2725   -0.8
KXETH15M       44%    94%    95%    94%    90%    89%    91%  2351   -1.5
KXSOL15M       43%    97%   100%   100%    96%    90%    96%  1969   -1.6
KXXRP15M       48%   102%   102%   100%    95%    90%    92%  2000   -1.9
KXDOGE15M      34%    92%    92%    93%    89%    83%    82%  1228   -2.9

## 4a. Take the gap, any time in the window
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   2c   15699   50%      0.50       0.52    -1.94c ±0.39           -3044.43    -5.0
   3c   14999   50%      0.50       0.53    -1.84c ±0.39           -2763.43    -4.7
   5c   13215   50%      0.50       0.54    -1.68c ±0.41           -2216.27    -4.1
   8c   10063   49%      0.49       0.56    -2.08c ±0.46           -2097.07    -4.5
  12c    6475   46%      0.46       0.56    -1.70c ±0.56           -1097.91    -3.0

  Breakdown at the strongest threshold (12c):
  by coin:  BTC -2.2c (n=1244)  DOGE -1.4c (n=2007)  ETH -0.9c (n=1108)  SOL -1.5c (n=1036)  XRP -2.7c (n=1080)
  by day:   13 of 40 days positive; worst day -8.2c/contract, best +4.8c
  11-11:-3c 11-12:-3c 11-13:-2c 11-14:-1c 11-15:+1c 11-16:+4c 11-17:+1c 11-18:-4c 11-19:-2c 11-20:+2c 11-21:-3c 11-22:-6c 11-23:-1c 11-24:-2c 11-25:+1c 11-26:-6c 11-27:-5c 11-28:-6c 11-29:+3c 11-30:-5c 12-01:-3c 12-02:-8c 12-03:+2c 12-04:+2c 12-05:-2c 12-06:-5c 12-07:-3c 12-08:-1c 12-09:-1c 12-10:+5c 12-11:-3c 12-12:-4c 12-13:-2c 12-14:+5c 12-15:-3c 12-16:+1c 12-17:+0c 12-18:+1c 12-19:-6c 12-20:-1c

## 4b. Last 3 minutes only
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   2c    8123   41%      0.42       0.46    -1.51c ±0.42           -1230.48    -3.6
   3c    7336   40%      0.40       0.45    -1.57c ±0.45           -1152.25    -3.5
   5c    6191   39%      0.39       0.45    -1.55c ±0.51            -958.72    -3.0
   8c    4869   37%      0.38       0.47    -1.96c ±0.59            -952.40    -3.3

  Breakdown at the strongest threshold (5c):
  by coin:  BTC -0.3c (n=1236)  DOGE -2.0c (n=1378)  ETH -0.8c (n=1249)  SOL -2.7c (n=1184)  XRP -2.1c (n=1144)
  by day:   14 of 40 days positive; worst day -9.0c/contract, best +6.9c
  11-11:+0c 11-12:-4c 11-13:-0c 11-14:-3c 11-15:-1c 11-16:-0c 11-17:+1c 11-18:-7c 11-19:+1c 11-20:-2c 11-21:-3c 11-22:-1c 11-23:+2c 11-24:+1c 11-25:-3c 11-26:-1c 11-27:-5c 11-28:-7c 11-29:-3c 11-30:-7c 12-01:-9c 12-02:-2c 12-03:+6c 12-04:-1c 12-05:-3c 12-06:-3c 12-07:-0c 12-08:-2c 12-09:-1c 12-10:+7c 12-11:+0c 12-12:+2c 12-13:+3c 12-14:+2c 12-15:-8c 12-16:+3c 12-17:-2c 12-18:+0c 12-19:-3c 12-20:+0c

## 4c. Mid window only (3-12 min left)
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   3c   13496   50%      0.51       0.54    -1.84c ±0.39           -2477.33    -4.7
   5c   11260   50%      0.50       0.55    -1.58c ±0.43           -1779.19    -3.7
   8c    7769   49%      0.50       0.57    -2.03c ±0.52           -1577.91    -3.9

## 4d. Long shots only (fill price <= 20c)
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   3c   11660   48%      0.48       0.53    -1.34c ±0.34           -1563.07    -3.9
   5c    9422   45%      0.46       0.52    -1.31c ±0.38           -1233.82    -3.4
   8c    6316   39%      0.39       0.49    -1.30c ±0.46            -824.00    -2.8
```

How to read: fills use the book ~1s after the signal, with the taker fee. An edge is believable only with t-stat > 2 AND most days positive.
