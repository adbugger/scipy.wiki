## Benchmarking for rotation composition approaches
This table contains the benchmarks for the rotation composition process. There are 2 cases which we will support:
 - `N` rotations composed with `N` rotations. This case is straightforward as converting to dcm will only incur extra computation cost. The already implemented `compose_quat` function will suffice.
 - `N` rotations composed with a single rotation. For this we have 2 options:
     - Broadcast the single quaternion to `N x 4` and use `compose_quat`
     - Prevent unnecessary copying by converting the single quaternion to appropriate `4 x 4` matrix and use `np.dot()` for a matrix vector multiplication.

### Comments from a mentor

- If it's not too much trouble I suggest you to try conversion and `np.einsum` (compare with `np.matmul` as well) when we compose `N` and `N` rotations.
- I think doing literate broadcast of 1 quaternion is not a great idea. Try implementation without it, I guess that `np.cross` can do smart broadcasting inside.
  
Here I have benchmarked the second case only. Here is the `quaternion` approach
```python
def quat_composition(P, Q):
    # p contains N rotations
    # q contains a single rotation: q._single == True
    # (Handle 2D single quaternion later)
    p = P.as_quaternion()
    q = np.broadcast_to(Q.as_quaternion(), p.shape)
    return R.from_quaternion(compose_quat(p, q), normalized=True)

def compose_quat(p, q):
    # p and q should have same shape (N, 4)
    product = np.empty_like(p)
    # Scalar part of result
    product[:, 3] = p[:, 3] * q[:, 3] - np.sum(p[:, :3] * q[:, :3], axis=1)
    # Vector part of result
    product[:, :3] = (p[:, None, 3] * q[:, :3] + q[:, None, 3] * p[:, :3] +
                      np.cross(p[:, :3], q[:, :3]))
    return product
```
and here is the matrix composition approach
```python
def mat_composition(P, Q):
    # p contains N rotations
    # q contains a single rotation: q._single == True
    # (Handle 2D single quaternion later)
    p = P.as_quaternion()
    (x, y, z, w) = Q.as_quaternion()
    q_mat = np.array([
        [w, -z, y, -x],
        [z, w, -x, -y],
        [-y, x, w, -z],
        [x, y, z, w],
    ])
    return R.from_quaternion(np.dot(p, q_mat), normalized=True)
```
The functions were times using the `%timeit` command in a `jupyter notebook`:
```python3
q = R.from_quaternion(np.random.normal(size=(4,)))
n = 2  # Variable for testing
p = R.from_quaternion(np.random.normal(size=(n, 4)))
%timeit quat_composition(p, q)
%timeit mat_composition(p, q)
```
Here are the times:

n | Quaternion | Matrix
---|----|---
2 | `95.8 µs ± 3.7 µs` | `8.67 µs ± 149 ns`
6 | `90.9 µs ± 3.1 µs` | `8.75 µs ± 178 ns`
10 | `89.1 µs ± 2.32 µs` | `9.02 µs ± 236 ns`
50 | `97.6 µs ± 1.56 µs` | `10 µs ± 161 ns`
100 | `99.1 µs ± 4.72 µs` | `10.3 µs ± 106 ns`
1000 | `176 µs ± 2.35 µs` | `19.9 µs ± 138 ns`
10000 | `932 µs ± 37.6 µs` | `108 µs ± 408 ns`

At least for multiple rotations composed with a single one, the matrix approach appears to be better.

### Comments from a mentor

From the looks of it the Matrix approach is consistently and considerably better. Although you should eliminate the literate broadcasting of quaternions and check again.