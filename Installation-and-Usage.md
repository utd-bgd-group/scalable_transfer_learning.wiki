### Prerequisites
#### Open your ~/.bash_profile files, add the following lines to the end:

```bash
export PYTHONHOME=/opt/python-2.7.11
export PYTHONPATH=/opt/python-2.7.11
export PATH=$PYTHONHOME/bin:$PATH
```

Type in the following command to let the new bash profile take effect:
```bash
source ~/.bash_profile
``` 

### 1. Checkout the repo, upload source code and dataset to cs6360 server.

To get started, we need to ensure that:
* run.py
* lib/
* dataset/

are in the current working directory.

**It's unnecessary to upload the entire datasets, so we can just keep powersupply.arff in dataset/ and upload.**

### 2. Export the library file into a zip folder:

   ```bash
      zip lib.zip lib/*.py
   ```
   This would be the dependencies to be bundled with the run.py file, and submitted to the spark cluster.

### 3. Usage and Experiments

#### Usage:
```bash
usage: run.py [-h] [-b {1,2,3,4}] [-t TRAINING] [-r] [-s TR_BSIZE]
               [-x TE_BSIZE] [-m TRAIN_SAMPLES] [-n TEST_SAMPLES] [-i INPUT]
               [-o OUTPUT] [-v]

optional arguments:
  -h, --help            show this help message and exit
  -b {1,2,3,4}, --bagging {1,2,3,4}
                        bagging strategy
  -t TRAINING, --training TRAINING
                        size of training data
  -r, --reverse         set -t as the size of test data
  -s TR_BSIZE, --tr_bsize TR_BSIZE
                        the sample size of train set
  -x TE_BSIZE, --te_bsize TE_BSIZE
                        the sample size of test set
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
**Note: Here I split data set of size N into a train set of size N-1000 and a test set of size 1000.**

**Assume N = 30000, then (N - 1000) = 29000**

   **fix m = 20**, then s = (N - 1000) / m, x = 1000, n = 1
   
   ```bash
      spark-submit run.py -b 1 -t 29000 -r -m 20
   ```
   Or you can use the shortcut -r to take 1000 records as test set and N-1000 records as training set:
   ```bash
      spark-submit run.py -b 1 -t 1000 -r -m 20
   ```
*** Note: m = 20 could be very slow, since the sample size is big! m = 40 will be significantly faster ***

   or **fix s = 600**, then m = (N - 1000) / 600, x = 1000, n = 1
   ```bash
      spark-submit run.py -b 1 -t 29000 -s 600
   ```
   or **fix both: s = 600, m = 20**, then x = 1000, n = 1
   ```bash
      spark-submit run.py -b 1 -t 29000 -s 600 -m 20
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

60% train + 40% test

Since powersupply.arff has ~30000 records,  train, test = (18000, 12000) is probably fine.

***


   