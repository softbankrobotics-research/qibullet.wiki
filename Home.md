## Introduction
__qiBullet__ is a __Bullet-based__ python simulation for __SoftBank Robotics'__ robots. Currently, only the Pepper robot can be simulated.

## Install via pip
The __qiBullet__ module can be installed via pip, for python 2.7 and python 3:
```bash
pip install --user qibullet
```

To install __qiBullet__ from sources, see the [installation tutorial](https://github.com/ProtolabSBRE/qibullet/wiki/Tutorials:-Installation)

The installation of the additional resources will automatically be triggered if you try to spawn a Pepper, NAO or Romeo for the first time. If __qiBullet__ finds the additional resources in your local folder, the installation won't be triggered. The robot meshes are under a specific [license](https://github.com/ProtolabSBRE/qibullet/tree/master/qibullet/robot_data/LICENSE), you will need to agree to that license in order to install them.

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