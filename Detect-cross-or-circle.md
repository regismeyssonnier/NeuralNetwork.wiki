## 1. NNPro.py able to detect a cross or a cercle in an image

It's almost magic, it's a Neural Network which detects the image cross and circle at 100% in the folder Test.

The file best10.txt are a save of the NN with 100% detection score. You can create your own.

## 2. Training

You can use the training with Normal **backpropagation** with _**Gradient Descent**_ thanks to the function **`BackwardNN()`**. For this function, the better learning rate is 0.1. You can adapt to your need.

Also, you can use **backpropagation** with _**Adam Optimizer**_ thanks to the funtion **`BackwardNNA()`** with learning rate between 0.001 and 0.1