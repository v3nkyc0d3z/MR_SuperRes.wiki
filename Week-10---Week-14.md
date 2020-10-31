# Week 10 to Week 14

Migrating of Architecture:

We figured out that U-net has certain restrictions and not suitable for Super-resolution. Since there is downsampling occurring in the encoding phase of the u-net architecture, a lot of details are lost in the encoding phase of the architecture. Hence, we have decided to experiment with a different architecture. We have built a DenseNet flavored architecture for the super-resolution task. {Picture}


Experimenting on Densenet Architecture

DenseNet has three sections. 
1. Dense layers
2. Dense Block
3. Transition Block.

A DenseNet is a type of CNN, that utilises dense connections between layers, through dense blocks where we connect all layers (with matching Feature-Map sizes) directly with each other. To preserve the feed forward nature, each layer obtains additional inputs from all the preceding layers and passes on its own features-maps to all its subsequent layers.

Dense layers:


Current Results


 

