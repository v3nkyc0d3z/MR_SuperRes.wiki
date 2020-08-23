# Super-Resolution of MRI
## Background
We have used IXI- T1 data set for the training and evaluation of our model. This data set has 548 brain scan images, each of the size 256x256xX(slices) [slices vary between 130-160]. We wrote a custom data set class and we utilized the inbuilt data loader class from PyTorch. All the preprocessing steps are done in data set class itself and data loader class is used for batching and feeding the data to the network.
## Preprocessing
The task is to implement Super-Resolution network and for this, we have used the synthetic data, which were produced by reducing the resolution of original images. The images were synthesized by a scale down factor of 4, and by the nearest interpolation method to compensate for the matrix size. All images are padded to have a constant slice number of 160.

Figure: Ground Truth Image
![Ground Truth Image](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/1.png)


Figure: Reduced resolution Input Image
![Input image](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/Screenshot%202020-08-23%20191650.png)

## U-net architecture
We have built a U-net architecture of five-level encoder and five-level decoder with a growth factor of 2.

## Training process
Since we faced memory overflow issue, We went on with a batch size of 1. We tried different optimizers like AdAM and SGD, and we found that AdAM found to converge much faster. 
We used 90% of the data as the training set and 10% of the data as the validation set.
### Initialization
Initially for computational efficiency, we had reduced the matrix size to 128x128x128, and we used the same uniform initialization for higher matrices as well. 

![initial results](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/epoch%20100.png)
These were the initial results we achieved.

In the later stages, we decided to go with Glorot-Xavier Unifrom initialization, and we found that the model gave a better result.  
![Glorot Xavier](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/Glorot%20Xavier.png)
And we continued the training process with the same.

### Loss function
For the first model, 


