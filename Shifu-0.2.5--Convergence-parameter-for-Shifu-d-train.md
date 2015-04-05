### Convergence parameter for Shifu d-train
To stop d-training iteration, now we can not only set the max iteration parameter but also add an extra convergence parameter setting together. 

### Parameter in ModelConfig.json
train:convergenceThreshold, by default it is 0.0 .

### Notes
This is an optional setting. If it is configured then it must be non negative.