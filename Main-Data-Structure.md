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