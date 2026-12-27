| bench | size | algo | mode | pos | early | sched | variant | thr | n | median(s) | min | max | IQR | std | speedup | eff | sp(total) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| a2 | 100000 | md5 | memory | none | off | - | seq | 1 | 10 | 0.0972 | 0.0924 | 0.1013 | 0.0053 | 0.0030 | - | - | - |
| a2 | 100000 | md5 | memory | none | off | static,64 | omp | 1 | 10 | 0.0983 | 0.0917 | 0.1060 | 0.0052 | 0.0040 | 0.99 | 0.99 | 0.99 |
| a2 | 100000 | md5 | memory | none | off | static,64 | omp | 2 | 10 | 0.0536 | 0.0472 | 0.0662 | 0.0082 | 0.0059 | 1.81 | 0.91 | 1.29 |
| a2 | 100000 | md5 | memory | none | off | static,64 | omp | 4 | 10 | 0.0343 | 0.0258 | 0.0364 | 0.0046 | 0.0032 | 2.83 | 0.71 | 1.52 |
| a2 | 100000 | sha1 | memory | none | off | - | seq | 1 | 10 | 0.1985 | 0.1882 | 0.2085 | 0.0094 | 0.0059 | - | - | - |
| a2 | 100000 | sha1 | memory | none | off | static,64 | omp | 1 | 10 | 0.1938 | 0.1884 | 0.2076 | 0.0083 | 0.0058 | 1.02 | 1.02 | 1.00 |
| a2 | 100000 | sha1 | memory | none | off | static,64 | omp | 2 | 10 | 0.1042 | 0.0993 | 0.1081 | 0.0064 | 0.0033 | 1.90 | 0.95 | 1.50 |
| a2 | 100000 | sha1 | memory | none | off | static,64 | omp | 4 | 10 | 0.0584 | 0.0511 | 0.0648 | 0.0051 | 0.0042 | 3.40 | 0.85 | 2.02 |
| a2 | 100000 | sha1 | stream | none | off | - | seq | 1 | 10 | 0.2018 | 0.1937 | 0.2073 | 0.0054 | 0.0041 | - | - | - |
| a2 | 100000 | sha1 | stream | none | off | static,64 | omp | 1 | 10 | 0.2007 | 0.1929 | 0.2034 | 0.0031 | 0.0032 | 1.01 | 1.01 | 1.00 |
| a2 | 100000 | sha1 | stream | none | off | static,64 | omp | 2 | 10 | 0.1066 | 0.0966 | 0.1179 | 0.0065 | 0.0063 | 1.89 | 0.95 | 1.51 |
| a2 | 100000 | sha1 | stream | none | off | static,64 | omp | 4 | 10 | 0.0606 | 0.0525 | 0.0726 | 0.0093 | 0.0060 | 3.33 | 0.83 | 2.05 |
| a2 | 1000000 | sha1 | memory | none | off | - | seq | 1 | 10 | 1.9835 | 1.9111 | 2.2303 | 0.1134 | 0.0923 | - | - | - |
| a2 | 1000000 | sha1 | memory | none | off | static,64 | omp | 1 | 10 | 1.9802 | 1.9567 | 2.2989 | 0.0224 | 0.0993 | 1.00 | 1.00 | 1.03 |
| a2 | 1000000 | sha1 | memory | none | off | static,64 | omp | 2 | 10 | 1.0572 | 0.9960 | 1.1388 | 0.0569 | 0.0399 | 1.88 | 0.94 | 1.56 |
| a2 | 1000000 | sha1 | memory | none | off | static,64 | omp | 4 | 10 | 0.5703 | 0.5484 | 0.6181 | 0.0249 | 0.0201 | 3.48 | 0.87 | 2.08 |

**Amdahl serial fraction f (from the largest-thread speedup, p <= --max-p):**

| bench | size | algo | mode | pos | early | sched | p | speedup@p | f |
|---|---|---|---|---|---|---|---|---|---|
| a2 | 100000 | md5 | memory | none | off | static,64 | 4 | 2.83 | 0.138 |
| a2 | 100000 | sha1 | memory | none | off | static,64 | 4 | 3.40 | 0.059 |
| a2 | 100000 | sha1 | stream | none | off | static,64 | 4 | 3.33 | 0.067 |
| a2 | 1000000 | sha1 | memory | none | off | static,64 | 4 | 3.48 | 0.050 |
