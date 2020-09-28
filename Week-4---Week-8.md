# Week 4 - Week 8

In the past 4 weeks, we went on with the literature survey and worked on a few of the issues that were mentioned in the previous meeting. This blog post covers the most part of it.

## Literature Survey

We went through 3 literature that deals with Super Resolution task two of which [Brain MRI Super-Resolution Using 3D Deep Densely Connected Neural Networks](https://arxiv.org/abs/1801.02728) and [MRI Super-Resolution with GAN and 3D Multi-Level DenseNet: Smaller, Faster, and Better](https://arxiv.org/abs/2003.01217). These two pieces of literature use DenseNet architecture as the core model to perform the Super Resolution task. We are currently experimenting with the U-Net architecture to do the task. U-Net is a type of REDNet i.e., it has Encoder-Decoder architecture with residual connections between the encoder and decoder models.

From the above-mentioned works, we got to learn about a lot of things especially the generation of Low Resolution(LR) data. Initially, we generated the Low-Resolution data by reducing the size of the original image using affine transform and then resizing them into original dimensions using continuous interpolation. This does not realistically reproduce the original LR data. Both the literature followed FFT compression to obtain the LR images.

Both the experiments sent in the images as patches of size (64x64x64) and then merged those patches again to generate the images. They minimized the MSE loss function with Adam optimizers.

In the next part, we talk about the changes in code since the previous implementation and how we have tried to imitate the experiments performed bu the other two pieces of literature.

## Implementations

### LR Image generation

Yuhua Chen et. al in their work described a procedure to obtain low-resolution images by

* Converting the Image into K-Space representation using Fast Fourier Transform.
* Truncating the outer elements of the K-Spaces with zeros.
* Converting the K-Space image to the original representation using FFT inverse.

We tried to reproduce this process and they can be seen from in the following sequence of images

#### This is the original ground truth image from the IXI-T1 Dataset

![Actual Image](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/FFT/Original.png)

#### This is the K-Space representation of the same image(Log Shifted)

![K-space](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/FFT/K-Space.png)

#### Truncated K-Space Image

![Truncated K-Space](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/FFT/Truncates.png)

For some reason, this approach did not work for us. When we tried to perform FFT inversion to this truncated space we did not get the structure of the original image. The following was our representation. We have to figure out the issue here

![inverse](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/FFT/regenerated.png)


So we generated the LR image by implementing a lossy FFT compression algorithm. The python method which does this can be seen below.

    def FFT_compression(inp_np):
        Bt = np.fft.fftn(inp_np)
        BtSort = np.sort(np.abs(Bt.reshape(-1)))
        keep = 0.05
        thresh = BtSort[int(np.floor((1-keep)*len(BtSort)))]
        ind = np.abs(Bt)>thresh
        Btlow = Bt * ind
        Alow = np.fft.ifftn(Btlow).real
        return Alow

This method can be found in the [utils.py](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/utils.py) file. 
* It resizes the entire image matrix into a single dimension vector and sorts all the elements in descending orders.
* Keeps a certain portion of values in that image matrix and truncates all the elements below a threshold to zero
* FFTi is performed on the truncated image and thus a lossy compressed image is generated. The following image is a result obtained by lossy compression

![Compressed Image](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/FFT/compressed.png)

### Change in the pipeline

The generation of LR image by the above-mentioned method is time-consuming and it largely impacted the time taken for each iteration during the training. So we decided to change the implementation pipeline. Now the LR images are not generated on the fly. we generated the LR image, divided the ground truths and LR images then patched them to equal size(64x64x64) and saved them into separate directories. The data is fetched from these directories during the training process.

### Patches

As mentioned in the previous section we wrote a function that chunks the huge image into equal matrices of size 64x64x64. The model is trained over these chunks. This solves the memory overflow issue that we faced while trying to fit the entire image into the GPU. It also allows us to have more filters on the encoder and decoder section. As well as increase the batch size of the inputs for the images. The codes for this chunking and merging the images can also be found in [utils.py](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/utils.py) file.


### Train, Validation and Test set

Before this implementation, The BrainDataset class provided only Training and test datasets. It was explicitly mentioned in the previous meeting that we should also have a Validation dataset Since it is a standard procedure for all deep learning tasks to use this validation dataset to perform hyperparameter tuning. We have made those changes in the BrainDataset class and now the class can return 3 types of datasets of request.

## Training

With all these implemented changes we trained a model to see how these changes reflected, especially the chunking and merging of the patches of the images. We trained the model by minimizing the MSE loss using Adam optimizer at a learning rate of 10^-4. We ran the training for 10 epochs and an input Batch size 20.The results obtained can be seen below. The following image is a part of the test set which the model has not seen before.

#### Ground Truth

![Ground Truth](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/Training%20phase%202/Ground%20Truth.png) 

#### Compressed Image(Low Resolution)

![Compressed Image](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/Training%20phase%202/Compressed.png)

#### Generated Output

![Model Output](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/Training%20phase%202/Generated.png)

## Issues & Next steps

* Figure out how to generate the LR images as mentioned in the above-mentioned pieces of literature.
* From the above image, it is evident that since patching and merging are involved, we got this box kind of artifacts in the generated image. we should find a workaround to handle this artifact.
* We only ran this training for 10 epochs. We should run the training for even more epochs and observe the result and also tweak the hyperparameters.
* We trained this model by minimizing the MSE Loss function. We still have to implement the SSIM Loss function and train the model by maximizing the SSIM Metrics.
