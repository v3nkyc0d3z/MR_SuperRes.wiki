# Week 1

## Dataset and DataLoader
The primary task of this project is to build the data loader class. We have chosen to handle IXI-T1 dataset and it has a bunch of 581 brain scans(volumetric data). The whole volume weighs about 4.5GB and it would be a ridiculous idea to hold the entire data into the memory before running the task. This is where pytorch's [custom datasets and data loaders](https://pytorch.org/tutorials/beginner/data_loading_tutorial.html) class comes into play. This [file](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/MRIBrainData.py) has the custom dataset class. The dataset class reads the given nii file and alters the **affine matrix** to downsample the image. It also handles the image resizing. The given data set is of size 256x256xX(slices) for computational efficiency we have reduced the matrix size to 128x128x128. The data set class returns data as a list containing a pair of original image and the reduced image. An example of the original image and the reduced image can be seen in the figure below

![Actual and reduced](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/Input.PNG)

The images at the top represents the slices in all three directions of the original image and the images at the bottom represents the same perspectives of the reduced images. The images were downsampled by a factor of 2. The DataLoader class takes in the data from the dataset and batches them. These batches are then fed into the training loop.

## 3D UNet

Now that the DataLoader class is handled with, The next task is to build the network. The network which we were asked to build is U-Net architecture. It is a type of Encoder-Decoder Network. The code to build the U-Net architecture can be found in this [file](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/UNetModel.py). There are 5 levels of encoding and subsequently 5 levels of decoding in this architecture we have built. Each encoder level has a 2 layer 3x3 Convolution 3D layers followed by a downsampling layer(MaxPool3D). After 5 levels of encoding we have a latent space representation. From this latent space representation, we build a decoder network that tries to rebuild the image. Each Decoder layer has ConvTranspose3D. The output from the Conv Transpose layers are concatenated and then fed into another conv3D layer to up sample the image. The final result is the image of size identical to the input.

## Loss Function and Training

After building the Base U-Net architecture we have built a training loop. We trained the model using and Adam Optimizer and Mean Squared Error Loss function. The model takes the reduced image as input and then the output from the network is compared with the original image to determine the loss. Based on the loss the model parameters are adjusted. We ran the first training loop for 50 epochs and the following are the results.

![Adam optimizer 50 epochs](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/50epochs.PNG)

The Image above is an example from the Validation set which has not been seen by the model during training. We observed that the quality of the image improves as the number of epochs increases. So we decided to go with the same hyperparameters but with more epochs. The following are the results for 100 epochs with same hyperparameters

![Adam optimizer 100 epochs](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/epoch%20100.PNG)

These are the results we have achieved so far. 

### Work to be done

* The training time for an epoch is huge although we were training the model in the GPU. It took 12 minutes/epoch for the model to train. We also got Memory Overflow error when we went on with a batch size of more than 4. we are right now thinking of chunking the images into parts thus reducing the size of the network. This helps us to have even more filters and we could expect better results.

* The base model which we built does not have any regularization involved, We are planning to implement dropout layers and image augmentation in the coming weeks.

* Repeat the process with different hyperparameters, optimizers, and loss functions.