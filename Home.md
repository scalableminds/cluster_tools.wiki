Welcome to the cluster_tools wiki!

How to push new version to pypi:
```
sudo python setup.py sdist
python3 -m twine upload dist/*
```