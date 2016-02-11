This page details the workings of the Support Vector Machine (SVM) classifier.

_SVM_ in TensorFlow is a good test of its optimisers. However, defining the cost function has proven to be difficult, solely from a mathematics point of view (see [this](https://github.com/AidanGG/TensorFlow-to-TMVA-Adapter/issues/1) issue for more information). Ideally for TensorFlow, we would need to formulate the cost function so that it is not subject to constraints. Indeed, this has been implemented in the svm branch, but lacks support for non-linear SVMs and kernelising. To support non-linear SVMs and kernelising, we either need to deal with constrained optimisation, or adapt a solution from [this](http://www.kyb.mpg.de/fileadmin/user_upload/files/publications/attachments/primal_%5b0%5d.pdf) paper. The paper has an unconstrained optimisation that supports kernelising, but neglects a term for simplicity that needs to be added back in. The experimental-svm branch has an early implementation that mucks around with optimisers.

At this point, my best guess is just running a minimisation of

![](https://camo.githubusercontent.com/af09f79c2d4dbdbb3586bf12171e8a12c14e6410/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f253543626f6c6473796d626f6c2537422535434f6d656761253230253744253238253543626f6c6473796d626f6c25374225354362657461253744253243253230622532392533412533442532302535436c616d626461253543626f6c6473796d626f6c25374225354362657461253545253742253543746f702537442537444b253543626f6c6473796d626f6c2537422535436265746125374426706c75733b25354373756d5f25374269253344312537442535452537426e2537444c253238795f253742692537442532434b5f25374269253744253545253742253543746f70253744253543626f6c6473796d626f6c2537422535436265746125374426706c75733b62253239).

From this, ![equation](https://latex.codecogs.com/gif.latex?%5Cinline%20%5Cbeta_i%3Dy_ia_i) so ![equation](https://latex.codecogs.com/gif.latex?%5Cinline%20w%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7Da_iy_ix_i%3D%5Csum_%7Bi%3D1%7D%5E%7Bn%7D%5Cbeta_ix_i).

We then classify a test point by ![equation](https://latex.codecogs.com/gif.latex?%5Cinline%20f%28x%29%3Dsign%28w%5E%5Ctop%20x&plus;b%29).

The status of _SVM_ configuration options is shown below (C for completed, I for in-progress, U for unstarted, N for not-relevant-to-TensorFlow):

Option|Status|File|Notes
---|:--:|:---:|---|
`Gamma`|C|`svm.py`|See above.
`C`|C|`svm.py`
`Tol`|N||Using TensorFlow's optimisers.
`MaxIter`|N||Using TensorFlow's optimisers.