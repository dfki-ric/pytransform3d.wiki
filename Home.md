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

Release Notes for 1.6
=====================

* Adds all 24 Euler angle conventions (conversion to rotation matrix and from rotation matrix)
* Adds option to convert 'package://' in URDF files to a specified directory
* Adds options to control appearance of collision objects and visuals in plots: wireframe, convex hull, alpha value
* Compute vertex normals of meshes before rendering
* Fixes visualization of TransformManager