This page details the workings of the k-Nearest Neighbour (k-NN) classifier.

TMVA implements a custom data structure which allows a reasonable speed up over the naive approach of storing all data points in an array and comparing the test instance to each point (see Section 8.5.4 in the TMVA Users Guide). With TensorFlow however, we only have tensors to work with, so we have implemented the naive approach by slicing out rows from the array of all data points. Hopefully this ends up fast enough. See [this](https://github.com/AidanGG/TensorFlow-to-TMVA-Adapter/issues/2) issue for more information. The implementation is found in `classification/knn`.

Currently our k-NN implementation only finds the k-nearest neighbours for a single test point. Most of the work for has been done for doing this for multiple test points (just extend into another dimension holding every test point) and is just a matter of putting things together.

The status of _kNN_ configuration options is shown below (C for completed, I for in-progress, U for unstarted, N for not-relevant-to-TensorFlow):

Option|Status|File|Notes
---|:--:|:---:|---|
`nkNN`|C|`knn.py`|Implemented in knn branch.
`BalanceDepth`|N
`ScaleFrac`|C|`knn.py`|Would like to move to a pre-processing task.
`SigmaFact`|C|`knn.py`
`Kernel`|C|`knn.py`
`Trim`|C|`knn.py`|Would like to move to a pre-processing task.
`UseKernel`|I|`knn.py`
`UseWeight`|U||Unsure what this option does.
`UseLDA`|U||TMVA experimental feature