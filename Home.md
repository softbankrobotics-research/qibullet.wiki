## Introduction
__qiBullet__ is a __Bullet-based__ python simulation for __SoftBank Robotics'__ robots. Currently, only the Pepper robot can be simulated.

## Installation
The following modules are required:
* __numpy__
* __pybullet__

### Using pip
The __qiBullet__ module can be installed via pip, for python 2.7 and python 3:
```bash
pip install --user qibullet
```
### From source
The module can also be install from source: clone the repository, select the branch that suits your needs, go to the root of the project and install the simulator with the following command:
```shell
python setup.py install --user
```

## Tutorials
Tutorials can be found [__here__](https://github.com/ProtolabSBRE/qibullet/wiki/Tutorials). Additional code examples are also available [__here__](https://github.com/ProtolabSBRE/qibullet/tree/master/examples)

## Documentation
The documentation of the API can be found [__here__](https://protolabsbre.github.io/qibullet/api/)

## Citations
Please cite qiBullet if you use this repository in your publications:
```
@article{busy2019qibullet,
  title={qiBullet, a Bullet-based simulator for the Pepper and NAO robots},
  author={Busy, Maxime and Caniot, Maxime},
  journal={arXiv preprint arXiv:1909.00779},
  year={2019}
}
```