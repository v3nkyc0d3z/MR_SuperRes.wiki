<p style="text-align: justify">

## Migrating of Architecture:

* <p style="text-align: justify">We figured out that U-net has certain restrictions and not suitable for Super-resolution. Since there is downsampling occurring in the encoding phase of the U-net architecture, a lot of details are lost in the encoding phase of the architecture. Hence, we have decided to experiment with a different architecture. We have built a DenseNet flavored architecture for the super-resolution task.</p>

![DenseNet Architecture](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/Blog%20images/DenseNet%20Architecture.PNG)

## Experimenting on DenseNet Architecture:

### Overview:

DenseNet has three sections:
 
1. Dense layers
2. Dense Block
3. Transition Block.

* A DenseNet is a type of CNN, that utilizes dense connections between layers, through dense blocks where we connect all layers (with matching Feature-Map sizes) directly with each other. To preserve the feed-forward nature, each layer obtains additional inputs from all the preceding layers and passes on its own features-maps to all its subsequent layers.

* Each layer in a Dense block is a combination of Batch Normalization, Relu, and Convolution, For a super-resolution task the shape of the feature maps has to be maintained to avoid loss of information so each convolution will have a 'same' padding configuration. There are residual connections between all the preceding layers with bottlenecks(1x1 Convolution) before each of them. A series of Dense Layers are compiled into a single Dense Block and the output of the dense block is sent into a transition layer with a compression factor of 0.5.

* We trained a DenseNet flavored architecture with 3 dense blocks and each blocks having 6 layers in them. The growth rate is set to 6 with an initial feature map size of 4. The output feature maps from the dense block are then consolidated together with a 1x1 convolution and this gives the output of the model.

### Experiments:

* The model with the above configuration is trained on the IXI-T1 dataset. The pre-processing of the training is done using the TorchiIO library's compose object. Rescaling the intensities between 0 and 1 is the only normalization step done beforehand. The images are not downsampled on the fly. All the compressed images are generated beforehand. A pair of Compressed images(3x3x1.2 mm3) and the ground truths (0.93x0.93x1.2 mm3) are compiled together as a subject-object of TorchIO library and a subject dataset object is instantiated with a list of all the subjects. The images are sent as patched of size 32x32x32 and 40 patches are randomly chosen from a single image. For inference, the images are broken down into patches of size 64x64x64 with an overlap of 4 along with all directions. The patches are aggregated with average overlap mode.

* There were 581 scans and 494 were used for training, 58 scans were used for testing, and 29 for validation. Adam optimizer with a learning rate of 0.001 is used. 3D SSIM loss function with a window size of 11x11x11 is used as a loss function. The model is trained to maximize the SSIM loss function. The training took 6 hours for an epoch. We were able to achieve 0.9209 SSIM on the validation set on 11 epochs. The model is currently being trained and the test results will be updated here once this is done. The results which we have got so far can be seen below.

![results](https://github.com/v3nkyc0d3z/MR_SuperRes/blob/master/Images/Blog%20images/DenseNet%20epoch%2011.png)


## Work to be done/Next steps:

* Introduce an annealing learning rate for the training process.
* Think of a data augmentation process (could downsampling factor be considered for augmentation?).
* Try to use a greater receptive field(kernel) as mentioned [here](https://biomedical-engineering-online.biomedcentral.com/articles/10.1186/s12938-018-0546-9).
* Go for GAN based training.

</p>