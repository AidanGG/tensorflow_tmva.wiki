The implementation of preprocessing tasks are found in the `preprocessing/` folder. Perhaps it would be a good idea to have a `postprocessing/` folder that deals with getting results into a desired form.

Thankfully, the bulk of converting between ROOT files and NumPy arrays (to be fed into placeholder tensors) has been written in [root_numpy](https://github.com/rootpy/root_numpy). Multiple helper functions have been written in `ttree.py` to deal with the ROOT TTree data structure. Of note are the functions that take in multiple TTrees and creates a [one-hot](https://en.wikipedia.org/wiki/One-hot) vector for each array.

Ideally, the code in this area should be restructured to deal with multiple input types (ROOT files or TTree objects from PyROOT), and then have another module that only transforms numpy data types.

We also have to consider whether the NumPy and TensorFlow data types have enough precision to deal with the varying precisions in ROOT input.