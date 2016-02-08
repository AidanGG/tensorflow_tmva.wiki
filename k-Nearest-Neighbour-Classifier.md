This page details the workings of the k-Nearest Neighbour (k-NN) classifier.

TMVA implements a custom data structure which allows a reasonable speed up over the naive approach of storing all data points in an array and comparing the test instance to each point (see Section 8.5.4 in the TMVA User's Guide). With TensorFlow however, we only have tensors to work with, so we have implemented the naive approach by slicing out rows from the array of all data points. Hopefully this ends up fast enough. See [this](https://github.com/AidanGG/TensorFlow-to-TMVA-Adapter/issues/2) issue for more information. The implementation is found in `classification/knn`.

The status of _kNN_ configuration options is shown below (C for completed, I for in-progress, U for unstarted, N for not-relevant-to-TensorFlow):

Option|Status|File|Notes
---|:--:|:---:|---|
`nkNN`|
`BalanceDepth`|
`ScaleFrac`|
`SigmaFact`|
`Kernel`|C|`knn.py`
`Trim`|
`UseKernel`|
`UseWeight`|
`UseLDA`|