# Super-Resolution of MRI
## Background
We have used IXI T1 data set for the training and evaluation of our model. This data set has 548 brain scan images, each of the size 256x256xX(slices) [slices vary between 130-160]. We wrote a custom data set class and we utilized the inbuilt data loader class from PyTorch. All the preprocessing steps are done in data set class itself and the data loader class is used for batching and feeding the data to the network.
## Preprocessing
The task is to implement the Super-Resolution network and for this, we have used the synthetic data, which were produced by reducing the resolution of original images. The images were synthesized by a scale down factor of 4, and by the nearest interpolation method to compensate for the matrix size. All images are padded to have a constant slice number of 160.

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

These were the initial results we achieved:
![initial results](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/epoch%20100.png)

After the first week's feedback, we changed the network input to original size (256x256x160) and proceeded with training. We could observe regular black patches from the logits, which can be observed in the following figure.  We suspected that this was due to a problem in the weight initialization step. 
![input/output](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/Input1.jpeg)


In the later stages, we decided to go with Glorot-Xavier Unifrom initialization, and we found that the model gave a better result.  
![Glorot Xavier](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/Glorot%20Xavier.png)
And we continued the training process with the same.

### Loss function
For the first model, we used MSE (Mean Square Error) loss function and trained the model for 20 epochs. 
These were the results we achieved:
![MSE 20 epochs](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/MSE%20Loss%2020%20Epoch.png)

We also tried to experiment with L1 (Mean Absolute Error) loss function and trained the model for 10 epochs.
These were the results we achieved:
![MAE 10 epochs](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/MAE%2010%20Epochs.png)

## Evaluation
We had different options for evaluation like PSNR (Peak Signal Noise-Ratio) or SSIN (Structural Similarity Index). We chose to go with SSIN, as it looks at artifacts and compares the similarities between the images, unlike PSNR which looks at error in each pixel.
The range of SSIN lies between [-1,1]; where

1 indicates the images are exactly similar

0 indicates there is no similarity between images

-1 indicates the luminance inverse images

Our model could achieve an average SSIN value of 0.7765 on the validation set.
 

