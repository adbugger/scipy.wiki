# GSoC 2018 Project Wiki: Scipy - Rotation Formalism in three dimensions
Welcome to the wiki for scipy's GSoC 2018 project. The official blog for this project can be found [here](https://blogs.python-gsoc.org/aditya-bharti). Stay tuned for more updates.

This wiki is mainly for recording the weekly coding tasks and my personal checklist.

## Week 1:
- [x] The main `Rotation` class
- [x] `__init__` method to accept quaternions, possibly normalizing them. API signature same as `from_quaternion`
- [x] `from_quaternion`, `to_quaternion`: Accept/return an `[N x 4]` matrix, where each row `mat[i]` represents the `ith` unit quaternion corresponding to a rotation.
- [x] `from_matrix`, `to_matrix`: Accept/return an `[N x 3 x 3]` ndarray, where each matrix `mat[i]` corresponds to the `ith` DCM. Read the following papers and choose a method of orthogonalizing the input matrix:
    * [Paper 1](https://drive.google.com/open?id=0B8eIxktYn__POFFySkFmVE4wMS05UDJ4ODg3MVgwcHJIbkxj) [Chosen]
    * [Paper 2](https://drive.google.com/open?id=0B8eIxktYn__PYzBxZXpKVHJRS09QZ3JITFhxbHhRRkZwZkFB)

Documentation and tests as required. Since the apply method has not been implemented as of now, the testing process will consist of trivial/identity rotations.

#### Comments from a mentor

- I would suggest alternative names: `quaternion -> quat` (probably `quaternion` is better, but still consider it) and `matrix -> dcm` (this, I think, is a better and more specific name for our application).
- I'm quite sure that each `from_...` should accept either a single object or a stack of objects. So either `[N x 4]` or just `4` for `from_quaternion`. And `to_...` also should return either a single object or a stack of objects, depending on how `Rotation` was created.
- As an alternative I suggest to consider `as_...` instead of `to_...`.

#### Replies
- `quat` is indeed shorter and will be easier to write code in. However I think we can add a few characters for the sake of descriptive ability, so I will stick with `quaternion`. Agree with you on the `dcm` part.
- I should have been clearer on this point. I always had in mind that each `from_...` and `to_...` method will accept/return a single object or a matrix of numbers, that is, either `4` or `[N x 4]`.
- Now that you mention it, I think `as_...` will be better than `to_...`. It emphasizes that we're simply returning a representation, not modifying the underlying object.

***

## Week 2:
- [ ] `from_rotvec`: Initialization from rotation vector. Norm of rotation vector is angle and direction is axis. Use Taylor expansion for small angles to prevent floating point inconsistencies.
- [ ] `to_rotvec`: Conversion of quaternion to rotation vector. Derive the Taylor expansion for this case.
- [ ] `from_angles`: Initialization from Euler angles. There are certain API decisions that need to be made after discussion.
- [ ] `as_angles`: Read paper (to be shared by mentor) and implement. Keep in mind transforms3D package.

Completion of both the `..._angles` functions is slightly ambitious and may not be possible.