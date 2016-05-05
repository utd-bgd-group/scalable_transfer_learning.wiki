### 1. Checkout the repo, upload run.py, dataset/ and lib/ to cs6360 server
It's unnecessary to upload the entire datasets, so we can just keep powersupply.arff in dataset/ and upload.

### 2. Export the library file into a zip folder:

   ```bash
      zip lib/*.py lib.zip
   ```
### 3. Tweak no_samples(m) and bag_size(s) to get the lowest NMSE

#### Usage:
```bash
usage: run.py [-h] [-b {1,2,3,4}] [-t TRAINING] [-r] [-s BAG_SIZE]
               [-m TRAIN_SAMPLES] [-n TEST_SAMPLES] [-i INPUT] [-o OUTPUT]
               [-v]

optional arguments:
  -h, --help            show this help message and exit
  -b {1,2,3,4}, --bagging {1,2,3,4}
                        bagging strategy
  -t TRAINING, --training TRAINING
                        size of trainning data
  -r, --reverse         set -t as the size of test data
  -s BAG_SIZE, --bag_size BAG_SIZE
                        the sample size
  -m TRAIN_SAMPLES, --train_samples TRAIN_SAMPLES
                        number of samples from training
  -n TEST_SAMPLES, --test_samples TEST_SAMPLES
                        number of samples from test
  -i INPUT, --input INPUT
                        default input file
  -o OUTPUT, --output OUTPUT
                        default output file
  -v, --verbose         verbose mode
```

#### Q1: take m samples from train, take entire test (m pairs in total). 
   ___Note: Here I use -r to split data set of size N into a train set of size N-1000 and a test set of size 1000.___

   fix m = 20, then s = (N - 1000) / m
   ```bash
      spark-submit run.py -b 1 -t 1000 -r -m 20
   ```
   or fix the s = 600, then m = (N - 1000) / 600
   ```bash
      spark-submit run.py -b 1 -t 1000 -r -s 600
   ```
   or fix both: s = 600, m = 20
   ```bash
      spark-submit run.py -b 1 -t 1000 -r -s 600 -m 20
   ```

#### Q2: take entire train, take n samples from test (n pairs in total).
   fix n = 20, then s = (N - 1000) / n
   ```bash
      spark-submit run.py -b 2 -t 1000 -n 20
   ```
   or fix the s = 600, then n = (N - 1000) / s
   ```bash
      spark-submit run.py -b 2 -t 1000 -s 600
   ```
   or fix both: s = 600, n = 20
   ```bash
      spark-submit run.py -b 2 -t 1000 -r -s 600 -n 20
   ```

#### Q3: take m samples from train, take n samples from test, do cartesian product pairing (m * n pairs in total).
   fix m = 10, n = 10, then train_s = 12000 / m, test_s = (N - 12000) / n
   ```bash
      spark-submit run.py -b 3 -t 12000 -m 10 -n 10
   ```
   or fix s = 600, then m = 12000 /s, n = (N - 12000) / s
   ```bash
      spark-submit run.py -b 3 -t 12000 -s 600
   ``` 
   or fix both s = 600, m = 10, n = 10
   ```bash
      spark-submit run.py -b 3 -t 12000 -s 600 -m 10 -n 10
   ``` 

#### Q4: take min(m,n) samples each from train and test (min(m,n) pairs in total).
   fix m = 10, n = 10, then train_s = 12000 / m, test_s = (N - 12000) / n
   ```bash
      spark-submit run.py -b 4 -t 12000 -m 10 -n 10
   ```
   or fix the bag size to 600, then m = 12000 /s, n = (N - 12000) / s
   ```bash
      spark-submit run.py -b 4 -t 12000 -s 600
   ``` 
   or fix both s = 600, m = 10, n = 10
   ```bash
      spark-submit run.py -b 3 -t 12000 -s 600 -m 10 -n 10
   ``` 