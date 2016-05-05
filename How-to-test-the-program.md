### 1. Checkout src from the repo, upload run.py, dataset/ and lib/ to cs6360 server

### 2. Export the library file into a zip folder:

   ```bash
      zip lib/*.py lib.zip
   ```
### 3. Tweak no_samples(m) and bag_size(s) to get the lowest NMSE

#### Q1: take m samples from train, take entire test (m pairs in total). 
   ___Note: Here I use -r to split data set of size N into a train set of size N-1000 and a test set of size 1000.___

   train bag size = (N - 1000) / m
   ```bash
      spark-submit run.py -b 1 -t 1000 -r -m 20
   ```
   or fix the bag size
   ```bash
      spark-submit run.py -b 1 -t 1000 -r -s 600 -m 20
   ```

#### Q2: take entire train, take n samples from test (n pairs in total).
   test bag size = (N - 1000) / n
   ```bash
      spark-submit run.py -b 2 -t 1000 -n 20
   ```
   or fix the bag size to 600
   ```bash
      spark-submit run.py -b 2 -t 1000 -s 600 -n 20
   ```

#### Q3: take m samples from train, take n samples from test, do cartesian product pairing (m * n pairs in total).
   train bag size = 12000 / m

   test bag size = (N - 12000) / n
   ```bash
      spark-submit run.py -b 3 -t 12000 -m 10 -n 10
   ```
   or fix the bag size to 600
   ```bash
      spark-submit run.py -b 3 -t 12000 -s 600 -m 10 -n 10
   ``` 

#### Q4: take min(m,n) samples each from train and test (min(m,n) pairs in total).
   train bag size = 12000 / m

   test bag size = (N - 12000) / n
   ```bash
      spark-submit run.py -b 4 -t 12000 -m 10 -n 10
   ```
   or fix the bag size to 600
   ```bash
      spark-submit run.py -b 4 -t 12000 -s 600 -m 10 -n 10
   ``` 