This page details the workings of the Artificial Neural Networks (ANN) classifier.

TMVA technically has three different ANN implementations. However, since the features of _CFMlpANN_ and _TMlpANN_ are contained in _MLP_, focus has been placed on implementing _MLP_ correctly in TensorFlow. Our _MLP_ implementation is found in `classification/mlp/`.

The status of _MLP_ configuration options is shown below (C for completed, I for in-progress, U for unstarted, N for not-relevant-to-TensorFlow):

Option|Status|File|Notes
---|:--:|---|---|
`NCycles`|I|_session.py_|Should just be a for-loop on the train step
`HiddenLayers`|I|_model.py_|Need to process strings, ie `"N,N-1"`
`NeuronType`|C|_model.py_
`RandomSeed`|N
`EstimatorType`|C|_cost.py_
`NeuronInputType`|C|_model.py_
`TrainingMethod`|C|_training.py_|Only Back-Propagation (BP) is relevant
`LearningRate`|I|_training.py_|Currently hard-coded
`DecayRate`|U|
`TestRate`|U|
`EpochMonitoring`|U|
`Sampling`|U|
`SamplingEpoch`|U|
`SamplingImportance`|U|
`SamplingTraining`|U|
`SamplingTesting`|U|
`ResetStep`|U|
`Tau`|U|
`BPMode`|U|
`BatchSize`|U|
`ConvergenceImprove`|U|
`ConvergenceTests`|U|
`UseRegulator`|U|
`UpdateLimit`|U|
`CalculateErrors`|U|
`WeightRange`|U|