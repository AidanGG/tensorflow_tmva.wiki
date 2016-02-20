This page details the workings of the Support Vector Machine (SVM) classifier.

_SVM_ in TensorFlow is a good test of TensorFlow's optimisers.

For linear SVMs, we minimise

![](https://latex.codecogs.com/png.latex?%5COmega%20%28w%2C%20b%29%20%3D%20%5Cfrac%7B1%7D%7B2%7D%20%5Cleft%20%7C%20w%20%5Cright%20%7C%5E2%20&plus;%20C%20%5Csum_%7Bi%20%3D%201%7D%5E%7Bn%7D%20L%28y_i%2C%20w%20%5Ccdot%20x_i%20&plus;%20b%29),

where TMVA only implements linear loss

![](https://latex.codecogs.com/png.latex?L%28y%2C%20t%29%20%3D%20%5Cmathrm%7Bmax%7D%280%2C%201%20-%20y%20t%29).

We then classify a test point by

![](https://latex.codecogs.com/png.latex?f%28x%29%20%3D%20%5Cmathrm%7Bsgn%7D%5Cleft%20%28%20w%20%5Ccdot%20x%20&plus;%20b%20%5Cright%20%29).

For non-linear SVMs, we minimise the following [cost](http://www.kyb.mpg.de/fileadmin/user_upload/files/publications/attachments/primal_%5b0%5d.pdf) function:

![](https://latex.codecogs.com/png.latex?%5COmega%28%5Cbeta%2C%20b%29%20%3D%20%5Cfrac%7B1%7D%7B2%7D%20%5Cbeta%5E%5Ctop%20K%20%5Cbeta%20&plus;%20C%20%5Csum_%7Bi%20%3D%201%7D%5E%7Bn%7D%20L%28y_i%2C%20K_i%5E%5Ctop%20%5Cbeta%20&plus;%20b%29)

where TMVA only implements the Gaussian kernel

![](https://latex.codecogs.com/png.latex?K%28x_i%2C%20x_j%29%20%3D%20%5Cmathrm%7Be%7D%5E%7B-%20%5Cgamma%20%28x_i%20-%20x_j%29%5E2%7D)

or the linear kernel, which is equivalent to linear SVM classification:

![](https://latex.codecogs.com/png.latex?K%28x_i%2C%20x_j%29%20%3D%20x_i%20%5Ccdot%20x_j).

From this,

![](https://latex.codecogs.com/png.latex?%5Cbeta_i%20%3D%20%5Calpha_i%20y_i)

so we can then classify a test point by

![](https://latex.codecogs.com/png.latex?f%28x%29%20%3D%20%5Cmathrm%7Bsgn%7D%5Cleft%20%28%20%5Csum_%7Bi%20%3D%201%7D%5E%7Bn%7D%20a_i%20y_i%20K%28x_i%2C%20x%29%20&plus;%20b%20%5Cright%20%29%20%3D%20%5Cmathrm%7Bsgn%7D%5Cleft%20%28%20%5Csum_%7Bi%20%3D%201%7D%5E%7Bn%7D%20%5Cbeta_i%20K%28x_i%2C%20x%29%20&plus;%20b%20%5Cright%20%29).

The status of _SVM_ configuration options is shown below (C for completed, I for in-progress, U for unstarted, N for not-relevant-to-TensorFlow):

Option|Status|File|Notes
---|:--:|:---:|---|
`Gamma`|C|`svm.py`|See above.
`C`|C|`svm.py`
`Tol`|N||Using TensorFlow's optimisers.
`MaxIter`|N||Using TensorFlow's optimisers.