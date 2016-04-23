tensorflow_tmva aims to replicate the functionality of ROOT's TMVA Python API using TensorFlow. This gives us the opportunity to make use of TensorFlow's flexible architecture to run the statistical analysis typically reserved for TMVA, with minimal changes to existing code.
## Installation
Installation is best handled with a Linux venv (Python 3.4 or later). Instructions are shown for Python 3.5. tensorflow_tmva is primarily developed for Arch Linux, but should work for most Linux distributions with the necessary dependencies.
### tensorflow_tmva
Clone this repository and `cd` into it:
```bash
$ git clone https://github.com/AidanGG/tensorflow_tmva.git
$ cd tensorflow_tmva
```
Create a venv:
```bash
$ pyvenv env
```
and activate with:
```bash
$ source env/bin/activate
```

Add tensorflow_tmva to your env's PYTHONPATH:
```
cd tensorflow_tmva
pwd >> ../env/lib/python3.5/site-packages/tensorflow_tmva.pth
```

### TensorFlow
If CUDA acceleration is required, install the [CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit) and [CuDNN](https://developer.nvidia.com/cudnn) (requires registration).

[Install](https://www.tensorflow.org/versions/r0.8/get_started/os_setup.html#virtualenv-installation) prerequisites and TensorFlow.
### ROOT
Install binaries from [here](https://root.cern.ch/downloading-root) or [build](https://root.cern.ch/installing-root-source) it and set the necessary environment variables.
### root_numpy
Install root_numpy:
```bash
(env)$ pip install -U root_numpy
```
## Contributing
Python code should be pep8 compliant with four space indentation and a maximum line length of 79.

We use the git branching model found [here](http://nvie.com/posts/a-successful-git-branching-model/).
## Relevant links
* [TensorFlow](http://www.tensorflow.org/)
* [ROOT](https://root.cern.ch/)
* [root_numpy](https://rootpy.github.io/root_numpy/index.html)
* [TMVA](http://tmva.sourceforge.net/)