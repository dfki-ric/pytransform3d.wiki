Welcome to the pytransform3d wiki!

Notes
=====

Release checklist:

* Update version number
* Make github release
* Update documentation
```
cd doc
make clean
make html
git clone git@github.com:rock-learning/pytransform3d.git --branch gh-pages
cd pytransform3d
rm -rf *
cp -R ../build/html/* .
git add *
```
* Publish on PYPI:
```
python setup.py sdist
twine upload dist/*
```

Flake 8
=======

```bash
flake8 pytransform3d examples  --show-source --ignore E402,F401,W503,W504,W605,E303 --statistics
```

pytest
======

depndencies: pytest pytest-cov

```bash
pytest -W ignore::DeprecationWarning --cov=pytransform3d pytransform3d
```

Release Notes for 1.8
=====================

* Adds unit dual quaternions as a new representation of transformations.
* Adds batch operations on unit dual quaternions.
* Adds screw linear interpolation (ScLERP) for dual quaternions.
* Adds functions to visualize and plot a camera configuration in 3D.
* Adds function to remove an artist from the Open3D visualizer.
* Fixes deprecation warnings of numpy and matplotlib.
