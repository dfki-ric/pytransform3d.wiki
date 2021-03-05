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

Release Notes for 1.8
=====================

None yet.