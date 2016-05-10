#### Experiments and Test Plans
Definition： 
* m - number of bags taken from training set 
* n - number of bags taken from test set 
* s - size of a training bag
* x - size of a test bag

#### Split
We will do a 60% + 40% split, that is, use 18000 records as training set, and the rest 12000 as test set.

#### Q1 : 

a. fix m
```
spark-submit run.py -b 1 -t 18000 -m [20, 40, 60, 80, 100]
```

b. fix s
```
spark-submit run.py -b 1 -t 18000 -s [100, 200, 300, 400, 500, 600, 700, 800, 900, 1000, 2000]
```

#### Q2:

a. fix n
```
spark-submit run.py -b 2 -t 18000 -n [20, 40, 60, 80, 100]
```
b. fix x
```
spark-submit run.py -b 2 -t 18000 -x [100, 200, 300, 400, 500, 600, 700, 800, 900, 1000, 2000]
```
Note：the training set size may be too big for kmm algorithm, so we need to divide the train into chunks and combine each chunk with the n test samples.

Solution：we can provide the -m parameter to partition the training set(not random sampling).

a. 
```
spark-submit run.py -b 2 -t 18000 -n 20 -m 10
```
b.
```
spark-submit run.py -b 2 -t 18000 -x 100 -m 10
```

#### Q3:
For Example：

From Q1, we know that we can get smallest nmse of beta when s = 600，m = 30

From Q2, we know that we can get smallest nmse of beta when x = 900，n = 20

a. fix m = 30, n = 20

___Note:___ depends on Q1 and Q2, use the best m and n

```
spark-submit run.py -b 3 -t 18000 -m 30 -n 20
```
b. fix s and x

when m = 30， n = 20, there are m * n = 600 tasks to run! In order to limit the running time to 5 minutes, we decided to adjust the value of m and n.
```
spark-submit run.py -b 3 -t 18000 -s 600 -x 900 -m 20 -n 10
```
Once we've determined one optimal combination of m and n (e.g. m=20, n=10), fix the m, n value and try other combinations of s and x.

s is taken from：[100, 200, 300, 400, 500, 600, 700, 800, 900, 1000, 2000]

x is taken from：[100, 200, 300, 400, 500, 600, 700, 800, 900, 1000, 2000]

There are a lot of combinations of s and x, here we show only a few possibilities
```
spark-submit run.py -b 3 -t 18000 -s 100 -x 100 -m 20 -n 10
```
```
spark-submit run.py -b 3 -t 18000 -s 200 -x 200 -m 20 -n 10
```
```
spark-submit run.py -b 3 -t 18000 -s 300 -x 300 -m 20 -n 10
```

#### Q4:

a. fix m = 30， n = 20

Similar to Q3，we need to determine the best m and n first.

Here the total number of task is min（30，20）= 20, so we only have 20 tasks to run
```
spark-submit run.py -b 4 -t 18000 -m 30 -n 20
```

We can try a few more combinations of m and n with the same bag size s and x as above.
```
spark-submit run.py -b 4 -t 18000 -s 600 -m 10 -x 900 -n 10
```

b. fix s 和 x

Once we've determined one optimal combination of m and n (e.g. m=30, n=20), fix the m, n value and try other combinations of s and x.

s is taken from：[100, 200, 300, 400, 500, 600, 700, 800, 900, 1000, 2000]

x is taken from：[100, 200, 300, 400, 500, 600, 700, 800, 900, 1000, 2000]

Once we've provide the bag size s and x, we can set the same value 20 for m and n, meaning that we randomly took 20 pair of bags each from train and test set.
```
spark-submit run.py -b 4 -t 18000 -s 600 -x 900 -m 20 -n 20
```

There are a lot of combinations of s and x, here we show only a few possibilities
```
spark-submit run.py -b 4 -t 18000 -s 100 -x 100 -m 20 -n 20
```
```
spark-submit run.py -b 4 -t 18000 -s 200 -x 200 -m 20 -n 20
```
```
spark-submit run.py -b 4 -t 18000 -s 300 -x 300 -m 20 -n 20
```

#### Choose a different dataset, repeat the above steps

If the program runs too slow, try:
```bash
spark-submit --verbose --executor-memory 4G --executor-cores 7 --num-executors 6 \
run.py --your-args
```

#### Note:
**The driver program is running with python 2.7.11 with numpy, scikit-learn and cvxopt installed. However, the worker node has a default version of python 2.6. This prevents us from running our program in yarn-cluster or yarn-client mode. **

**In order to run the tasks in parallel on multiple worker nodes, we may need to contact the TA to install python 2.7.11 with the proper libraries on all the worker nodes as well.**