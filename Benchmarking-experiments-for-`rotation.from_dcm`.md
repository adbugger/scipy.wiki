# Benchmarking experiments for from_dcm approaches
## Scalar implementation
These times are only based on the time spent in generating the appropriate quaternion from a dcm. The task of normalizing the quaternion (which will be done by `__init__`) and creating an object is not counted here.

Input size (n, 3, 3) | Time
---------------------|------
1 | `15 µs ± 121 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)`
5 | `64.3 µs ± 948 ns per loop (mean ± std. dev. of 7 runs, 10000 loops each)`
10 | `122 µs ± 2.21 µs per loop (mean ± std. dev. of 7 runs, 10000 loops each)`
100 | `1.18 ms ± 21.2 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)`
1000 | `12.1 ms ± 580 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)`
10000 | `118 ms ± 1.78 ms per loop (mean ± std. dev. of 7 runs, 10 loops each)`
