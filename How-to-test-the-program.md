### Prerequisites
#### Open your .bash_profile files, add the following lines to the end:

```bash
export PYTHONHOME=/opt/python-2.7.11
export PYTHONPATH=/opt/python-2.7.11
export PATH=$PYTHONHOME/bin:$PATH
``` 

### 1. Checkout the repo, upload run.py, dataset/ and lib/ to cs6360 server
**It's unnecessary to upload the entire datasets, so we can just keep powersupply.arff in dataset/ and upload.**

### 2. Export the library file into a zip folder:

   ```bash
      zip lib/*.py lib.zip
   ```
### 3. Usage and Experiments

#### Usage:
```bash
usage: test.py [-h] [-b {1,2,3,4}] [-t TRAINING] [-r] [-s BAG_SIZE]
               [-m TRAIN_SAMPLES] [-n TEST_SAMPLES] [-x PART_SIZE]
               [-p PART_NO] [-i INPUT] [-o OUTPUT] [-v]

optional arguments:
  -h, --help            show this help message and exit
  -b {1,2,3,4}, --bagging {1,2,3,4}
                        bagging strategy
  -t TRAINING, --training TRAINING
                        size of training data
  -r, --reverse         set -t as the size of test data
  -s BAG_SIZE, --bag_size BAG_SIZE
                        the sample size
  -m TRAIN_SAMPLES, --train_samples TRAIN_SAMPLES
                        number of samples from training
  -n TEST_SAMPLES, --test_samples TEST_SAMPLES
                        number of samples from test
  -x PART_SIZE, --part_size PART_SIZE
                        partition size for large train or test set
  -p PART_NO, --part_no PART_NO
                        partition number for large train or test set
  -i INPUT, --input INPUT
                        default input file
  -o OUTPUT, --output OUTPUT
                        default output file
  -v, --verbose         verbose mode
```

#### Q1: take m samples from train, take entire test (m pairs in total). 
**Note: Here I use -r to split data set of size N into a train set of size N-1000 and a test set of size 1000.**

   **fix m = 20**, then s = (N - 1000) / m, x = 1000, n = 1
   
   ```bash
      spark-submit run.py -b 1 -t 1000 -r -m 20
   ```
*** Note: m = 20 could be very slow, since the sample size is big! m = 40 will be significantly faster ***

   or **fix s = 600**, then m = (N - 1000) / 600, x = 1000, n = 1
   ```bash
      spark-submit run.py -b 1 -t 1000 -r -s 600
   ```
   or **fix both: s = 600, m = 20**, then x = 1000, n = 1
   ```bash
      spark-submit run.py -b 1 -t 1000 -r -s 600 -m 20
   ```
*** Empirically, when train sample size is small e.g. s=600, the program runs much faster! ***

#### Q2: take entire train, take n samples from test (n pairs in total).
   **fix n = 20**, then x = (N - 1000) / n, s = 1000, m = 1
   ```bash
      spark-submit run.py -b 2 -t 1000 -n 20
   ```
   or **fix x = 600**, then n = (N - 1000) / x, s = 1000, m = 1
   ```bash
      spark-submit run.py -b 2 -t 1000 -x 600
   ```
   or **fix both: x = 600**, n = 20, then s = 1000, m = 1
   ```bash
      spark-submit run.py -b 2 -t 1000 -r -x 600 -n 20
   ```

#### Q3: take m samples from train, take n samples from test, do cartesian product pairing (m * n pairs in total).
   **fix m = 10, n = 10**, then s = 12000 / m, x = (N - 12000) / n
   ```bash
      spark-submit run.py -b 3 -t 12000 -m 10 -n 10
   ```
   or **fix s = 600, x = 600**, then m = 12000 / s, n = (N - 12000) / x
   ```bash
      spark-submit run.py -b 3 -t 12000 -s 600 -x 600
   ``` 
   or **fix both s = 600, x = 600,  m = 10, n = 10**
   ```bash
      spark-submit run.py -b 3 -t 12000 -s 600 -x 600 -m 10 -n 10
   ``` 

#### Q4: take min(m,n) samples each from train and test (min(m,n) pairs in total).
   **fix m = 10, n = 10**, then s = 12000 / m, x = (N - 12000) / n
   ```bash
      spark-submit run.py -b 4 -t 12000 -m 10 -n 10
   ```
   or **fix s = 600, x = 600**, then m = 12000 /s, n = (N - 12000) / x
   ```bash
      spark-submit run.py -b 4 -t 12000 -s 600 -x 600
   ``` 
   or **fix both s = 600, x = 600**, m = 10, n = 10
   ```bash
      spark-submit run.py -b 4 -t 12000 -s 600 -x 600 -m 10 -n 10
   ``` 

### Experiments:
The goal of our experiments is to tweak no_samples(m) and bag_size(s) to get the lowest NMSE

#### Split Plans:
For dataset powersupply.arff, how should we split the data set?

#### for Q1: big train set + small test set (-t 1000 -r)

train, test = (N - 1000, 1000) (however, we can use bigger test set)
  
#### for Q2: small train set + big test set (-t 1000)

train, test = (1000, N - 1000), the program will crash if I use a big train set(12000) to compute beta

#### for Q3, and Q4: median train + median test (-t 12000)

Other permutations include (70% + 30%, 60% + 40%, 50% + 50%, 40% + 60%, 30% + 70%) splits

We may not have time to try all, so choose one split ratio. To start with, train, test = (12000, N - 12000) is probably fine.

***

#### Test Plans

#### Q1 : 

a. fix m = [20, 40, 60, 80, 100]

b. fix s = [100, 200, 400, 600, 800, 1000, 2000]

#### Q2:

a. fix n = [20, 40, 60, 80, 100]

b. fix s = [100, 200, 400, 600, 800, 1000, 2000]

#### Q3:
a. fix m = [20, 40, 60, 80, 100], n = [20, 40, 60, 80, 100]

___Note:___ depends on Q1 and Q2, use the best m and n

b. fix s = [100, 200, 400, 600, 800, 1000, 2000]

#### Q4:

a. fix m = [20, 40, 60, 80, 100], n = [20, 40, 60, 80, 100]

___Note:___ depends on Q1 and Q2, use the best m and n

b. fix s = [100, 200, 400, 600, 800, 1000, 2000]

#### Choose a different dataset, repeat the above steps

If the program runs too slow, try:
```bash
spark-submit --verbose --executor-memory 4G --executor-cores 7 --num-executors 6 \
run.py --your-args
```
   