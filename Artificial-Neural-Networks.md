This page details the workings of the Artificial Neural Networks (ANN) classifier.

TMVA technically has three different ANN implementations. However, since the features of _CFMlpANN_ and _TMlpANN_ are contained in _MLP_, focus has been placed on implementing _MLP_ correctly in TensorFlow. Our _MLP_ implementation is found in `classification/mlp/`.

The implementation of the ANN is quite straightforward with TensorFlow, as the linear algebra involved with each layer lends itself well to matrices (rank 2 tensors).

The status of _MLP_ configuration options is shown below (C for completed, I for in-progress, U for unstarted, N for not-relevant-to-TensorFlow):

Option|Status|File|Notes
---|:--:|:---:|---|
`NCycles`|I|_session.py_|Should just be a for-loop on the train step
`HiddenLayers`|I|_model.py_|Need to process strings, like `"N,N-1"`
`NeuronType`|C|_model.py_
`RandomSeed`|N
`EstimatorType`|C|_cost.py_
`NeuronInputType`|C|_model.py_
`TrainingMethod`|C|_training.py_|Only Back-Propagation (BP) is relevant
`LearningRate`|I|_training.py_|Currently hard-coded
`DecayRate`|U|_session.py_|Call the train step with lower `LearningRate`
`TestRate`|U|_session.py_|Implement in the training for-loop
`EpochMonitoring`|U||Need to go through I/O to write ROOT file
`Sampling`|U||Will write a data structure to batch automatically
`SamplingEpoch`|U|
`SamplingImportance`|U|
`SamplingTraining`|U|
`SamplingTesting`|U|
`ResetStep`|N||Not using BFGS
`Tau`|N||Not using BFGS
`BPMode`|N||Using TensorFlow's auto-differentiation
`BatchSize`|N||Using TensorFlow's auto-differentiation
`ConvergenceImprove`|U|_session.py_|Just need to ask for input
`ConvergenceTests`|U|_session.py_|Implement in the training for-loop
`UseRegulator`|U|_?_|Need to revise the maths
`UpdateLimit`|U|_?_
`CalculateErrors`|U|_session.py_|Implement after training for-loop
`WeightRange`|U|_?_|A data pre-processing task?