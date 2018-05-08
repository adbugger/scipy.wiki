# GSoC 2018 Project Wiki: Scipy - Rotation Formalism in three dimensions
Welcome to the wiki for scipy's GSoC 2018 project. The official blog for this project can be found [here](https://blogs.python-gsoc.org/aditya-bharti). Stay tuned for more updates.

This wiki is mainly for recording the weekly coding tasks and my personal checklist.

### Week 1:
- [ ] The main `Rotation` class
- [ ] `__init__` method to accept quaternions, possibly normalizing them. API signature same as `from_quaternion`
- [ ] `from_quaternion`, `to_quaternion`: Accept/return an `[N x 4]` matrix, where each row `mat[i]` represents the `ith` unit quaternion corresponding to a rotation.
- [ ] `from_matrix`, `to_matrix`: Accept/return an `[N x 3 x 3]` ndarray, where each matrix `mat[i]` corresponds to the `ith` DCM. Read the following papers and choose a method of orthogonalizing the input matrix:
    * [Paper 1](https://drive.google.com/open?id=0B8eIxktYn__POFFySkFmVE4wMS05UDJ4ODg3MVgwcHJIbkxj)
    * [Paper 2](https://drive.google.com/open?id=0B8eIxktYn__PYzBxZXpKVHJRS09QZ3JITFhxbHhRRkZwZkFB)

Documentation and tests as required. Since the apply method has not been implemented as of now, the testing process will consist of trivial/identity rotations.