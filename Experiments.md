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
Note：这里有可能training set太大了，程序跑不了，所以要把training set分小一点。

解决方案：通过调m来划分training set，这里的s可以和x不一样。（如果s和x一样的话，task太多）

a. 
```
spark-submit run.py -b 2 -t 18000 -n 20 -m 10
```
b.
```
spark-submit run.py -b 2 -t 18000 -x 100 -m 10
```

#### Q3:
比如：

Q1求出当 s = 900，m = 20 的时候，误差最小

Q2求出当 x = 300，n = 40 的时候，误差最小

a. fix m = 20, n = 40

___Note:___ depends on Q1 and Q2, use the best m and n

```
spark-submit run.py -b 3 -t 18000 -m 20 -n 40
```
b. fix s and x

当 s = 900， x = 300 时 m = 20， n = 40。现在有 m * n = 800 个 task要跑，可能会很慢，所以需要自己适当调节m 和 n。
```
spark-submit run.py -b 3 -t 18000 -s 900 -x 300 -m 20 -n 10
```
确定了某一种m和n的最佳组合,比如m = 20， n = 10之后，尝试其他 s 和 x 的组合

s从这些数里取：[100, 200, 300, 400, 500, 600, 700, 800, 900, 1000, 2000]

x从这些数里取：[100, 200, 300, 400, 500, 600, 700, 800, 900, 1000, 2000]

这里s和x的组合可以有很多，我建议挑几个有代表性的做实验：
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

a. fix m = 20， n = 40

类似Q3，这里task的总共只有min（20，40）= 20 个，所以可以直接确定m和n。

```
spark-submit run.py -b 4 -t 18000 -m 20 -n 40
```

也可以用同样的s 和 x值，自己再试其他几种m和n的组合，比如：
```
spark-submit run.py -b 4 -t 18000 -s 900 -m 10 -x 300 -n 10
```

b. fix s 和 x

确定了m = 20 和 n = 40 之后，尝试其他s 和 x的组合。

s从这些数里取：[100, 200, 300, 400, 500, 600, 700, 800, 900, 1000, 2000]

x从这些数里取：[100, 200, 300, 400, 500, 600, 700, 800, 900, 1000, 2000]

当提供了s和x之后，我们可以把m和n设成一样的。
```
spark-submit run.py -b 4 -t 18000 -s 900 -x 300 -m 20 -n 20
```

这里s和x的组合可以有很多，我建议挑几个有代表性的做实验：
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