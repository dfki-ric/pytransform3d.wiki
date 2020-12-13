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

Release Notes for 1.4
=====================

* Adds major improvement of pytransform3d's visualization and animation capabilities: a renderer based on Open3D's visualizer which is fast and easily accessible. In addition to meshes it can also easily render large point clouds etc. The interface that is exposed by pytransform3d is similar to matplotlib.
* Adds `axis_angle_from_two_directions`
* Adds support for prismatic and continuous URDF joints
* Adds support for material tag in URDF parser
* Adds option to turn checks in TransformManager off to make it faster