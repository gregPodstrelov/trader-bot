# Strategy lab results

Runs: 98   settled windows with book data: 10814   snapshots: 8,463,416   span: 2026-11-11 18:40:10 -> 2026-12-27 10:44:27 UTC
YES base rate: 0.495   median |model - mid|: 2.8c

```

## 0. Data check: is the Kalshi book live?
           snapshots  windows  %snapshots w/ quote change  median spread (c)  median ask size
series                                                                                       
KXBTC15M     1758006     2167                        57.6                1.0           5081.5
KXDOGE15M    1478932     2158                        59.5                1.0            104.0
KXETH15M     1742215     2163                        56.8                1.0            516.0
KXSOL15M     1746582     2163                        56.9                1.0            293.4
KXXRP15M     1737681     2163                        59.2                1.0            258.4
(The old cached data changed quotes on ~3% of snapshots. Live data should be far higher.)

## 1. Model calibration
(one snapshot per window per minute)
                  n  predicted  actual
fv                                    
(0.0, 0.05]   14716      0.015   0.028
(0.05, 0.15]  11966      0.099   0.126
(0.15, 0.3]   18019      0.227   0.254
(0.3, 0.45]   24335      0.381   0.413
(0.45, 0.55]  20029      0.498   0.526
(0.55, 0.7]   20134      0.621   0.639
(0.7, 0.85]   14899      0.772   0.796
(0.85, 0.95]   9509      0.901   0.911
(0.95, 1.0]   11417      0.985   0.983

## 2. Kalshi price calibration
(one snapshot per window per minute)
                  n  predicted  actual
mid                                   
(0.0, 0.05]   13271      0.017   0.017
(0.05, 0.15]  11043      0.098   0.103
(0.15, 0.3]   17387      0.227   0.234
(0.3, 0.45]   22564      0.380   0.386
(0.45, 0.55]  20469      0.500   0.505
(0.55, 0.7]   21343      0.621   0.609
(0.7, 0.85]   15971      0.772   0.771
(0.85, 0.95]  10236      0.902   0.909
(0.95, 1.0]   12753      0.984   0.989

## 3. Repricing speed: BTC moves >= 5 bps in 1s
% of the model's fair-value jump that the Kalshi mid has absorbed after N seconds
series          0s     1s     2s     3s     5s    10s    20s     n   edge left at +1s after fee (median, c)
KXBTC15M       45%    90%    90%    90%    87%    83%    87%  3166   -0.7
KXETH15M       43%    95%    94%    93%    90%    89%    92%  2747   -1.4
KXSOL15M       42%    96%    98%    99%    94%    90%    95%  2343   -1.5
KXXRP15M       47%   101%   101%   100%    95%    92%    92%  2366   -1.9
KXDOGE15M      33%    92%    92%    92%    89%    83%    82%  1418   -2.8

## 4a. Take the gap, any time in the window
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   2c   19717   50%      0.50       0.53    -2.06c ±0.34           -4066.01    -6.0
   3c   18853   50%      0.50       0.53    -1.93c ±0.35           -3630.77    -5.5
   5c   16650   50%      0.50       0.54    -1.77c ±0.36           -2951.20    -4.9
   8c   12746   49%      0.50       0.56    -2.05c ±0.41           -2613.58    -5.0
  12c    8273   47%      0.47       0.57    -1.56c ±0.50           -1292.12    -3.1

  Breakdown at the strongest threshold (12c):
  by coin:  BTC -1.7c (n=1575)  DOGE -1.3c (n=2567)  ETH -0.8c (n=1413)  SOL -1.9c (n=1318)  XRP -2.4c (n=1400)
  by day:   17 of 47 days positive; worst day -8.2c/contract, best +4.8c
  11-11:-3c 11-12:-3c 11-13:-2c 11-14:-1c 11-15:+1c 11-16:+4c 11-17:+1c 11-18:-4c 11-19:-2c 11-20:+2c 11-21:-3c 11-22:-6c 11-23:-1c 11-24:-2c 11-25:+1c 11-26:-6c 11-27:-5c 11-28:-6c 11-29:+3c 11-30:-5c 12-01:-3c 12-02:-8c 12-03:+2c 12-04:+2c 12-05:-2c 12-06:-5c 12-07:-3c 12-08:-1c 12-09:-1c 12-10:+5c 12-11:-3c 12-12:-4c 12-13:-2c 12-14:+5c 12-15:-3c 12-16:+1c 12-17:+0c 12-18:+1c 12-19:-6c 12-20:-1c 12-21:+1c 12-22:+1c 12-23:-7c 12-24:-4c 12-25:+2c 12-26:-2c 12-27:+3c

## 4b. Last 3 minutes only
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   2c   10193   41%      0.42       0.46    -1.55c ±0.37           -1577.17    -4.1
   3c    9247   40%      0.41       0.46    -1.53c ±0.40           -1417.39    -3.8
   5c    7796   39%      0.39       0.46    -1.60c ±0.45           -1247.95    -3.5
   8c    6113   37%      0.38       0.47    -2.05c ±0.53           -1255.94    -3.9

  Breakdown at the strongest threshold (5c):
  by coin:  BTC -0.1c (n=1563)  DOGE -2.0c (n=1691)  ETH -1.0c (n=1567)  SOL -2.8c (n=1522)  XRP -2.1c (n=1453)
  by day:   13 of 47 days positive; worst day -9.0c/contract, best +6.9c
  11-11:+0c 11-12:-4c 11-13:-0c 11-14:-3c 11-15:-1c 11-16:-0c 11-17:+1c 11-18:-7c 11-19:+1c 11-20:-2c 11-21:-3c 11-22:-1c 11-23:+2c 11-24:+1c 11-25:-3c 11-26:-1c 11-27:-5c 11-28:-7c 11-29:-3c 11-30:-7c 12-01:-9c 12-02:-2c 12-03:+6c 12-04:-1c 12-05:-3c 12-06:-3c 12-07:-0c 12-08:-2c 12-09:-1c 12-10:+7c 12-11:+0c 12-12:+2c 12-13:+3c 12-14:+2c 12-15:-8c 12-16:+3c 12-17:-2c 12-18:+0c 12-19:-3c 12-20:-1c 12-21:-1c 12-22:-1c 12-23:-4c 12-24:-1c 12-25:-1c 12-26:-3c 12-27:-2c

## 4c. Mid window only (3-12 min left)
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   3c   16952   50%      0.51       0.54    -1.79c ±0.35           -3027.12    -5.1
   5c   14215   50%      0.50       0.55    -1.50c ±0.38           -2138.97    -3.9
   8c    9907   50%      0.50       0.57    -1.87c ±0.46           -1854.87    -4.1

## 4d. Long shots only (fill price <= 20c)
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   3c   14618   48%      0.48       0.53    -1.31c ±0.30           -1920.95    -4.3
   5c   11819   45%      0.46       0.52    -1.29c ±0.34           -1527.61    -3.8
   8c    7967   39%      0.40       0.49    -1.35c ±0.41           -1073.70    -3.3
```

How to read: fills use the book ~1s after the signal, with the taker fee. An edge is believable only with t-stat > 2 AND most days positive.
