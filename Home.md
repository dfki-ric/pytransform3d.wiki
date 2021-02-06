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

Release Notes for 1.7
=====================

* Adds batch conversions of orientation and pose representations and similar operations
* Adds function `norm_exponential_coordinates`
* Adds tables of content for longer documentation pages
* Prints more useful warning for missing mesh filename in `pytransform3d.plot_utils.plot_mesh`
* Makes frames of collision objects and visuals unique in UrdfTransformManager