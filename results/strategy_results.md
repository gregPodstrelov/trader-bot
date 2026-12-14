# Strategy lab results

Runs: 61   settled windows with book data: 6819   snapshots: 5,379,351   span: 2026-11-11 18:40:10 -> 2026-12-13 18:29:43 UTC
YES base rate: 0.492   median |model - mid|: 2.8c

```

## 0. Data check: is the Kalshi book live?
           snapshots  windows  %snapshots w/ quote change  median spread (c)  median ask size
series                                                                                       
KXBTC15M     1107764     1365                        57.9                1.0           4734.2
KXDOGE15M     966354     1363                        64.0                1.0             81.0
KXETH15M     1103089     1365                        62.4                1.0            430.0
KXSOL15M     1102138     1363                        62.8                1.0            227.0
KXXRP15M     1100006     1363                        62.7                1.0            250.0
(The old cached data changed quotes on ~3% of snapshots. Live data should be far higher.)

## 1. Model calibration
(one snapshot per window per minute)
                  n  predicted  actual
fv                                    
(0.0, 0.05]    9758      0.015   0.032
(0.05, 0.15]   7940      0.099   0.138
(0.15, 0.3]   11833      0.227   0.266
(0.3, 0.45]   15616      0.380   0.423
(0.45, 0.55]  12322      0.498   0.533
(0.55, 0.7]   12429      0.621   0.637
(0.7, 0.85]    9311      0.771   0.794
(0.85, 0.95]   5883      0.901   0.912
(0.95, 1.0]    7065      0.985   0.985

## 2. Kalshi price calibration
(one snapshot per window per minute)
                  n  predicted  actual
mid                                   
(0.0, 0.05]    8540      0.017   0.018
(0.05, 0.15]   7468      0.098   0.115
(0.15, 0.3]   11653      0.227   0.244
(0.3, 0.45]   14427      0.379   0.400
(0.45, 0.55]  12478      0.500   0.511
(0.55, 0.7]   13053      0.621   0.600
(0.7, 0.85]   10119      0.773   0.768
(0.85, 0.95]   6479      0.902   0.910
(0.95, 1.0]    7948      0.983   0.989

## 3. Repricing speed: BTC moves >= 5 bps in 1s
% of the model's fair-value jump that the Kalshi mid has absorbed after N seconds
series          0s     1s     2s     3s     5s    10s    20s     n   edge left at +1s after fee (median, c)
KXBTC15M       46%    91%    91%    91%    88%    83%    87%  2208   -0.9
KXETH15M       46%    95%    95%    94%    90%    88%    93%  1907   -1.5
KXSOL15M       45%    98%   101%   101%    97%    91%    97%  1588   -1.7
KXXRP15M       48%   102%   102%   100%    96%    91%    94%  1630   -1.8
KXDOGE15M      38%    94%    93%    94%    90%    81%    79%  1045   -3.2

## 4a. Take the gap, any time in the window
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   2c   12365   50%      0.50       0.52    -1.85c ±0.43           -2281.61    -4.3
   3c   11802   50%      0.50       0.53    -1.77c ±0.44           -2083.97    -4.0
   5c   10384   50%      0.50       0.54    -1.66c ±0.46           -1719.65    -3.6
   8c    7902   49%      0.49       0.56    -2.16c ±0.52           -1706.88    -4.1
  12c    5103   46%      0.46       0.56    -1.83c ±0.64            -936.04    -2.9

  Breakdown at the strongest threshold (12c):
  by coin:  BTC -2.3c (n=1012)  DOGE -1.8c (n=1547)  ETH -1.6c (n=879)  SOL -1.4c (n=822)  XRP -2.0c (n=843)
  by day:   9 of 33 days positive; worst day -8.2c/contract, best +4.8c
  11-11:-3c 11-12:-3c 11-13:-2c 11-14:-1c 11-15:+1c 11-16:+4c 11-17:+1c 11-18:-4c 11-19:-2c 11-20:+2c 11-21:-3c 11-22:-6c 11-23:-1c 11-24:-2c 11-25:+1c 11-26:-6c 11-27:-5c 11-28:-6c 11-29:+3c 11-30:-5c 12-01:-3c 12-02:-8c 12-03:+2c 12-04:+2c 12-05:-2c 12-06:-5c 12-07:-3c 12-08:-1c 12-09:-1c 12-10:+5c 12-11:-3c 12-12:-4c 12-13:-2c

## 4b. Last 3 minutes only
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   2c    6396   41%      0.42       0.46    -1.58c ±0.47           -1010.43    -3.3
   3c    5778   40%      0.41       0.45    -1.70c ±0.51            -982.89    -3.4
   5c    4895   39%      0.39       0.46    -1.71c ±0.57            -839.40    -3.0
   8c    3847   37%      0.38       0.47    -2.00c ±0.67            -769.16    -3.0

  Breakdown at the strongest threshold (8c):
  by coin:  BTC -0.1c (n=750)  DOGE -1.6c (n=867)  ETH -2.0c (n=796)  SOL -3.0c (n=698)  XRP -3.5c (n=736)
  by day:   9 of 33 days positive; worst day -9.7c/contract, best +6.0c
  11-11:-0c 11-12:-4c 11-13:-1c 11-14:-1c 11-15:-2c 11-16:+2c 11-17:+3c 11-18:-8c 11-19:+1c 11-20:+2c 11-21:-4c 11-22:-2c 11-23:+4c 11-24:+3c 11-25:-4c 11-26:-3c 11-27:-5c 11-28:-8c 11-29:-4c 11-30:-8c 12-01:-10c 12-02:-1c 12-03:+6c 12-04:-4c 12-05:-7c 12-06:-2c 12-07:-5c 12-08:-3c 12-09:-3c 12-10:+6c 12-11:-2c 12-12:-1c 12-13:+5c

## 4c. Mid window only (3-12 min left)
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   3c   10627   50%      0.51       0.54    -1.99c ±0.45           -2113.24    -4.5
   5c    8848   50%      0.50       0.55    -1.66c ±0.49           -1471.24    -3.4
   8c    6151   48%      0.49       0.56    -2.34c ±0.58           -1440.95    -4.0

## 4d. Long shots only (fill price <= 20c)
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   3c    9210   47%      0.48       0.52    -1.62c ±0.39           -1492.14    -4.1
   5c    7474   45%      0.45       0.52    -1.66c ±0.43           -1237.85    -3.8
   8c    5036   39%      0.39       0.48    -1.61c ±0.52            -809.81    -3.1
```

How to read: fills use the book ~1s after the signal, with the taker fee. An edge is believable only with t-stat > 2 AND most days positive.
