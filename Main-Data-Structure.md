Aim to store each individual reading as a row vector, and stack these vertically to form a rank 2 tensor, such as:

Reading|x|y|z|t
---|---|---|---|---
1|x<sub>1</sub>|y<sub>1</sub>|z<sub>1</sub>|t<sub>1</sub>
2|x<sub>2</sub>|y<sub>2</sub>|z<sub>2</sub>|t<sub>2</sub>
3|x<sub>3</sub>|y<sub>3</sub>|z<sub>3</sub>|t<sub>3</sub>
4|x<sub>4</sub>|y<sub>4</sub>|z<sub>4</sub>|t<sub>4</sub>

which could be fed into a `tf.placeholder(tf.float32, [None, input_dim])`.

Though this is probably easier to visualise than stacking column vectors horizontally, we have to be careful of matching the dimensions of matrices and such. We can convert some operator acting on a column vector to the corresponding row vector acting on the transpose of the operator:

![equation](https://latex.codecogs.com/gif.latex?Ax%3Dx%5E%5Ctop%20A%5E%5Ctop)

if we need.

Additionally, to store information of the classes (in training instances), we often use one-hot row vectors:

Reading|Class 1|Class 2|Class 3
---|---|---|---
1|1|0|0
2|0|0|1
3|1|0|0
4|0|1|0

Classified data may give us probabilities of being in each class:

Reading|Class 1|Class 2|Class 3
---|---|---|---
1|0.1|0.4|0.5
2|0.3|0.6|0.1
3|0.2|0.4|0.4
4|0.9|0.1|0

In the case of binary classification of signal vs background, (for _SVM_ for example), it is more appropriate to assign signal to 1 and background to -1:

Training Reading|x|y|z|t|Class
---|---|---|---|---|---
1|x<sub>1</sub>|y<sub>1</sub>|z<sub>1</sub>|t<sub>1</sub>|-1
2|x<sub>2</sub>|y<sub>2</sub>|z<sub>2</sub>|t<sub>2</sub>|1
3|x<sub>3</sub>|y<sub>3</sub>|z<sub>3</sub>|t<sub>3</sub>|1
4|x<sub>4</sub>|y<sub>4</sub>|z<sub>4</sub>|t<sub>4</sub>|-1

Test Reading|x|y|z|t|Class
---|---|---|---|---|---
1|x<sub>1</sub>|y<sub>1</sub>|z<sub>1</sub>|t<sub>1</sub>|-0.4
2|x<sub>2</sub>|y<sub>2</sub>|z<sub>2</sub>|t<sub>2</sub>|0
3|x<sub>3</sub>|y<sub>3</sub>|z<sub>3</sub>|t<sub>3</sub>|0.6
4|x<sub>4</sub>|y<sub>4</sub>|z<sub>4</sub>|t<sub>4</sub>|0.7

This extra class column can be appended to the array, converted to a TTree and written to a ROOT file.

Both the data array and label array are stored together in the DataSet class found in `preprocessing/data_set`, which has some additional functionality for keeping track of epochs trained and batching.