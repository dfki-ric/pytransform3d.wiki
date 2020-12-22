Welcome to the pytransform3d wiki!

Notes
=====

Release checklist:

* Update version number
* Make github release
* Update documentation
* Publish on PYPI:
```
python setup.py sdist
twine upload dist/*
```

Release Notes for 1.5
=====================

* Adds functions `vector_projection` and `check_skew_symmetric_matrix`
* Adds screw parameters, screw axis, exponential coordinates of transformations, screw matrix, and matrix logarithm as new representations for transformations
* Improves documentation of SE(3)
* Adds function `adjoint_from_transformation`
* Adds method `TransformManager.remove_transform`
* Adds functions `norm_matrix` and `matrix_from_two_vectors`