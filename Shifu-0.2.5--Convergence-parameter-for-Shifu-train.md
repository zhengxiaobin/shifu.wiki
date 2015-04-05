### Convergence parameter for Shifu train
To stop training iteration, we can not only set the max iteration parameter but also add an extra convergence parameter setting together. 

### Parameter in ModelConfig.json
train:convergenceThreshold, by default it is 0.0 .

### Convergence criteria
Average error of training and validation is used as the convergence criteria. Once the average error is no greater than the train:convergenceThreshold, the training iteration will stop. The training process will still stop whenever it reaches the max iteration even if the convergence criteria is not achieved.

### Notes
1. This is an optional setting. If it is configured then it must be non negative.
2. This parameter is invalid for local svm trainer.