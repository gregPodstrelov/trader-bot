# Strategy lab results

Runs: 50   settled windows with book data: 5566   snapshots: 4,405,948   span: 2026-11-11 18:40:10 -> 2026-12-06 12:28:59 UTC
YES base rate: 0.491   median |model - mid|: 2.8c

```

## 0. Data check: is the Kalshi book live?
           snapshots  windows  %snapshots w/ quote change  median spread (c)  median ask size
series                                                                                       
KXBTC15M      902654     1113                        57.5                1.0           4682.4
KXDOGE15M     802596     1114                        65.6                1.0             77.5
KXETH15M      900655     1113                        63.5                1.0            435.2
KXSOL15M      900219     1113                        64.5                1.0            220.0
KXXRP15M      899824     1113                        64.2                1.0            251.0
(The old cached data changed quotes on ~3% of snapshots. Live data should be far higher.)

## 1. Model calibration
(one snapshot per window per minute)
                  n  predicted  actual
fv                                    
(0.0, 0.05]    8304      0.015   0.033
(0.05, 0.15]   6607      0.099   0.140
(0.15, 0.3]    9696      0.227   0.268
(0.3, 0.45]   12768      0.380   0.424
(0.45, 0.55]   9903      0.498   0.536
(0.55, 0.7]   10109      0.621   0.641
(0.7, 0.85]    7570      0.771   0.806
(0.85, 0.95]   4795      0.901   0.916
(0.95, 1.0]    5761      0.985   0.985

## 2. Kalshi price calibration
(one snapshot per window per minute)
                  n  predicted  actual
mid                                   
(0.0, 0.05]    7236      0.017   0.019
(0.05, 0.15]   6272      0.098   0.117
(0.15, 0.3]    9578      0.227   0.246
(0.3, 0.45]   11580      0.380   0.397
(0.45, 0.55]   9989      0.500   0.513
(0.55, 0.7]   10518      0.622   0.599
(0.7, 0.85]    8331      0.774   0.773
(0.85, 0.95]   5400      0.902   0.913
(0.95, 1.0]    6615      0.983   0.990

## 3. Repricing speed: BTC moves >= 5 bps in 1s
% of the model's fair-value jump that the Kalshi mid has absorbed after N seconds
series          0s     1s     2s     3s     5s    10s    20s     n   edge left at +1s after fee (median, c)
KXBTC15M       46%    92%    92%    92%    89%    84%    87%  1729   -1.1
KXETH15M       46%    95%    94%    93%    90%    87%    92%  1510   -1.3
KXSOL15M       45%    98%   101%   102%    97%    92%    95%  1259   -1.6
KXXRP15M       48%   103%   103%   101%    96%    92%    93%  1293   -1.8
KXDOGE15M      39%    96%    96%    94%    91%    81%    79%   876   -3.3

## 4a. Take the gap, any time in the window
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   2c   10024   50%      0.50       0.52    -1.79c ±0.48           -1794.51    -3.7
   3c    9540   50%      0.50       0.52    -1.73c ±0.49           -1646.87    -3.5
   5c    8368   50%      0.50       0.54    -1.69c ±0.51           -1416.52    -3.3
   8c    6337   48%      0.49       0.55    -2.32c ±0.58           -1472.73    -4.0
  12c    4067   45%      0.45       0.55    -1.93c ±0.71            -783.42    -2.7

  Breakdown at the strongest threshold (12c):
  by coin:  BTC -2.8c (n=802)  DOGE -1.4c (n=1221)  ETH -2.1c (n=707)  SOL -1.0c (n=658)  XRP -2.6c (n=679)
  by day:   8 of 26 days positive; worst day -8.2c/contract, best +3.7c
  11-11:-3c 11-12:-3c 11-13:-2c 11-14:-1c 11-15:+1c 11-16:+4c 11-17:+1c 11-18:-4c 11-19:-2c 11-20:+2c 11-21:-3c 11-22:-6c 11-23:-1c 11-24:-2c 11-25:+1c 11-26:-6c 11-27:-5c 11-28:-6c 11-29:+3c 11-30:-5c 12-01:-3c 12-02:-8c 12-03:+2c 12-04:+2c 12-05:-2c 12-06:-6c

## 4b. Last 3 minutes only
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   2c    5117   41%      0.42       0.46    -1.78c ±0.52            -909.77    -3.4
   3c    4614   39%      0.40       0.45    -1.91c ±0.56            -881.22    -3.4
   5c    3902   38%      0.39       0.45    -2.35c ±0.63            -915.69    -3.7
   8c    3062   36%      0.38       0.47    -2.31c ±0.74            -706.07    -3.1

  Breakdown at the strongest threshold (8c):
  by coin:  BTC -0.4c (n=596)  DOGE -2.2c (n=696)  ETH -2.3c (n=631)  SOL -2.6c (n=553)  XRP -4.1c (n=586)
  by day:   7 of 26 days positive; worst day -9.7c/contract, best +6.0c
  11-11:-0c 11-12:-4c 11-13:-1c 11-14:-1c 11-15:-2c 11-16:+2c 11-17:+3c 11-18:-8c 11-19:+1c 11-20:+2c 11-21:-4c 11-22:-2c 11-23:+4c 11-24:+3c 11-25:-4c 11-26:-3c 11-27:-5c 11-28:-8c 11-29:-4c 11-30:-8c 12-01:-10c 12-02:-1c 12-03:+6c 12-04:-4c 12-05:-7c 12-06:-0c

## 4c. Mid window only (3-12 min left)
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   3c    8560   50%      0.50       0.53    -1.92c ±0.49           -1639.39    -3.9
   5c    7106   49%      0.50       0.54    -1.61c ±0.54           -1142.41    -3.0
   8c    4938   48%      0.48       0.55    -2.38c ±0.65           -1173.71    -3.7

## 4d. Long shots only (fill price <= 20c)
edge>=  trades  win%  avg_fill  avg_model  P&L/contract (±1 s.e.)  total $ @10/trade  t-stat
   3c    7482   47%      0.47       0.52    -1.74c ±0.44           -1300.21    -4.0
   5c    6079   44%      0.45       0.51    -1.84c ±0.48           -1116.41    -3.8
   8c    4081   38%      0.39       0.48    -1.89c ±0.58            -770.65    -3.2
```

How to read: fills use the book ~1s after the signal, with the taker fee. An edge is believable only with t-stat > 2 AND most days positive.
