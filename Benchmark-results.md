Below are benchmark results on a few processors.

Sqrt, div, combination 1 and 2 corresponds to the following 4 functions. The types of arguments, sqrt function and the return values of functions are changed according to the indicated type. See [tester/microbench.cpp](https://github.com/shibatch/xpass/blob/master/tester/microbench.cpp) for the source code.

```
bool func0(double w, double x, double y, double z) { // sqrt
  return w * sqrt(x) + y > z;
}

bool func1(double a, double b, double c, double d) { // div
  return a / b + c > d;
}

bool func2(double a, double b, double c, double d) { // combination 1
  return a / b + sqrt(c + 1.1) < d / (a + 1.2) + (b + 1.3) / c;
}

bool func3(double a0, double a1, double a2, double a3) { // combination 2
  return sqrt(a3 / sqrt(a2 / sqrt(a1 / sqrt(1.1 / a0)))) < 1.1;
}
```

In order to build the microbenchmarking code, the following options are used. Compilation is carried out on the target computer.
```
clang-10 -O3 -march=native -ffast-math -S example.c
clang-10 -Xclang -load -Xclang libMathPeephole.so -O3 -march=native -ffast-math -S example.c
```

Latency w/o and throughput w/o are the results without using the transform plugin. Latency w/ and throughput w/ are the results with the plugin. Latency is the latency of executing the function in nano sec, which means that the indicated time period is needed in order for a function to finish calculating the return value. Throughput is the reciprocal throughput of executing each function in nano sec, which means that the function can be executed once per the indicated time period. Note that one execution of a SIMD version of function returns multiple values at a time. All the values are better when smaller.

### AMD Ryzen 9 3900X (on VirtualBox)

|  | Latency w/o | Latency w/ | Throughput w/o | Throughput w/ |
|---|---|---|---|---|
| Scalar double sqrt | 10.8774 | 7.37879 | 2.35252 | 1.9609 |
| Scalar double div | 8.17105 | 6.35318 | 1.3588 | 1.16487 |
| Scalar double combination 1 | 12.8102 | 12.8394 | 5.1642 | 5.16723 |
| Scalar double combination 2 | 39.505 | 9.53137 | 14.943 | 2.60536 |
| Scalar float sqrt | 10.3675 | 7.37593 | 1.54002 | 1.92927 |
| Scalar float div | 7.35673 | 6.35358 | 0.955648 | 1.10883 |
| Scalar float combination 1 | 12.2503 | 12.1981 | 2.97513 | 2.97824 |
| Scalar float combination 2 | 27.8733 | 9.53717 | 9.8901 | 2.61914 |
| 128-bit double sqrt | 8.47378 | 5.02158 | 2.46777 | 1.59512 |
| 128-bit double div | 8.60914 | 5.03021 | 1.35868 | 1.09506 |
| 128-bit double combination 1 | 11.4435 | 8.27388 | 6.6617 | 3.37492 |
| 128-bit double combination 2 | 37.8267 | 7.64753 | 15.1725 | 2.64717 |
| 128-bit float sqrt | 7.88434 | 4.9827 | 1.55995 | 1.55322 |
| 128-bit float div | 7.88251 | 4.98347 | 1.21932 | 0.740266 |
| 128-bit float combination 1 | 9.5053 | 8.27548 | 3.8201 | 3.41818 |
| 128-bit float combination 2 | 25.5582 | 7.62011 | 11.3763 | 2.6505 |
| 256-bit double sqrt | 8.42714 | 7.3399 | 2.56267 | 2.5398 |
| 256-bit double div | 6.03955 | 3.71286 | 2.17552 | 2.17747 |
| 256-bit double combination 1 | 11.3276 | 10.7928 | 6.6598 | 4.44242 |
| 256-bit double combination 2 | 37.7751 | 10.5552 | 15.4214 | 4.26289 |
| 256-bit float sqrt | 8.21679 | 7.30866 | 1.61577 | 2.55806 |
| 256-bit float div | 6.79917 | 3.71938 | 1.325 | 0.857172 |
| 256-bit float combination 1 | 9.28745 | 10.8802 | 3.8587 | 4.44492 |
| 256-bit float combination 2 | 25.7603 | 10.5975 | 11.5081 | 4.29856 |


### Intel Core i5-8400

|  | Latency w/o | Latency w/ | Throughput w/o | Throughput w/ |
|---|---|---|---|---|
| Scalar double sqrt | 9.35074 | 7.25669 | 1.58312 | 2.67251 |
| Scalar double div | 7.91582 | 6.84624 | 1.43401 | 1.68812 |
| Scalar double combination 1 | 11.7502 | 11.7375 | 3.80242 | 3.80476 |
| Scalar double combination 2 | 35.3248 | 9.77682 | 10.0367 | 3.84092 |
| Scalar float sqrt | 7.06198 | 6.52539 | 1.76011 | 2.26464 |
| Scalar float div | 6.79559 | 5.94336 | 1.03804 | 1.31543 |
| Scalar float combination 1 | 8.85461 | 8.85582 | 2.5129 | 2.26377 |
| Scalar float combination 2 | 23.8257 | 9.34704 | 5.50247 | 3.61116 |
| 128-bit double sqrt | 8.40507 | 6.99662 | 1.50658 | 2.17565 |
| 128-bit double div | 8.40342 | 6.99716 | 1.09775 | 1.09824 |
| 128-bit double combination 1 | 10.3509 | 11.332 | 4.76608 | 3.78285 |
| 128-bit double combination 2 | 34.9201 | 10.4678 | 10.0329 | 3.10254 |
| 128-bit float sqrt | 6.90114 | 6.62759 | 0.864312 | 1.77963 |
| 128-bit float div | 6.90404 | 6.62747 | 0.931815 | 0.781542 |
| 128-bit float combination 1 | 8.50136 | 10.7235 | 2.65317 | 3.44016 |
| 128-bit float combination 2 | 21.7581 | 10.3053 | 5.3474 | 2.71268 |
| 256-bit double sqrt | 8.40573 | 8.70434 | 3.01017 | 3.11185 |
| 256-bit double div | 7.52615 | 5.82393 | 2.00925 | 1.62319 |
| 256-bit double combination 1 | 14.1598 | 12.6479 | 9.02753 | 4.69893 |
| 256-bit double combination 2 | 34.9248 | 12.1868 | 20.0707 | 4.56567 |
| 256-bit float sqrt | 6.90735 | 8.68041 | 1.58433 | 2.62985 |
| 256-bit float div | 8.18657 | 5.80263 | 1.30177 | 0.797422 |
| 256-bit float combination 1 | 8.49525 | 12.6381 | 2.67317 | 4.36738 |
| 256-bit float combination 2 | 21.776 | 12.193 | 5.42723 | 4.29842 |


### Intel Pentium J5005

|  | Latency w/o | Latency w/ | Throughput w/o | Throughput w/ |
|---|---|---|---|---|
| Scalar double sqrt | 16.5603 | 14.019 | 5.06009 | 7.80562 |
| Scalar double div | 14.0196 | 12.5808 | 3.73542 | 4.17668 |
| Scalar double combination 1 | 26.9586 | 21.4563 | 15.8295 | 12.4858 |
| Scalar double combination 2 | 53.743 | 17.2542 | 34.5164 | 8.93494 |
| Scalar float sqrt | 16.5359 | 12.7591 | 4.67301 | 6.5467 |
| Scalar float div | 11.5028 | 11.1397 | 3.32673 | 3.90103 |
| Scalar float combination 1 | 19.7722 | 19.8392 | 9.72297 | 11.0529 |
| Scalar float combination 2 | 42.7657 | 15.8126 | 19.0674 | 8.07964 |
| 128-bit double sqrt | 18.3467 | 12.1472 | 9.37903 | 6.5913 |
| 128-bit double div | 18.36 | 12.1437 | 6.49821 | 3.88448 |
| 128-bit double combination 1 | 36.3235 | 17.986 | 28.7898 | 10.8251 |
| 128-bit double combination 2 | 79.7959 | 14.7544 | 63.2772 | 8.67637 |
| 128-bit float sqrt | 14.0594 | 10.1105 | 5.1343 | 6.42673 |
| 128-bit float div | 14.053 | 10.1174 | 4.36979 | 3.90735 |
| 128-bit float combination 1 | 16.9408 | 16.2176 | 11.4209 | 10.6041 |
| 128-bit float combination 2 | 41.0147 | 14.4252 | 24.6604 | 8.77128 |


## Discussion

With `-O3 -march=native -ffast-math` compiler options, the SLP vectorizer is turned on when compiling scalar source codes. This inhibits the transformation by plugin. The plugin completely eliminates division and sqrt in the benchmarking functions if the code is either not vectorized at all or completely vectorized. On x86 architectures, reciprocal approximation instructions are used for single-precision division with `-ffast-math` option. Because of this, single-precision results are not improved so much as double-precision results.

Ryzen 9 3900X and Core i5-8400 have fully pipelined and vectorized division and sqrt units, while those units are not fully vectorized on Pentium J5005. Division and sqrt are very fast on Core i5-8400, but still the proposed plugin improves the latency pretty much. On other two processors, we see clear improvement of latency by the plugin, while it improves throughput when multiple transformations are possible.