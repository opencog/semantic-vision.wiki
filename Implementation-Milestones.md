## Milestone 1: Probabilistic Network InfoGANs
The first step towards this architecture is implementing and experimenting with the Probabilistic Logic InfoGAN nodes, and being able to induce complex structures on the latent code. We propose using our system for improving on semi-supervised learning tasks. To measure progress, we use common benchmark datasets like MNIST, SVHN or CelebA. In this case we either start from random propositions for the probabilistic network structure, or provide the system hand-engineered structures applicable to the specific dataset. We can then attach labels on the resulting inferences using a small neural network layer and measure classification performance. 

In addition to the combination of probabilistic networks and frequent pattern mining described below, other distributions for the latent code and forms of manipulating it are possible. Optimization techniques like genetic algorithms might be used to optimize them.

## Milestone 2: SynerGAN
The next step is combining these nodes with probabilistic logic networks and frequent pattern mining within OpenCog as described in section \ref{SynerGAN}. This includes implementation work in making the two systems work together and working out the details and parameters in the neural symbolic game. Additional effort is required to make sure these systems can scale up and perform the optimization loop at sufficient performance. We can use the same benchmark datasets as above, but in addition to measuring semi-supervised learning performance, experiments can be performed on transfer learning between two nodes (feedback between probabilistic networks) and learning from other sources of knowledge like ontologies or between SynerGAN nodes trained on other modalities.

SynerGAN models can not only be applied to images, but also to video. This concerns the neural network part of the GAN nodes themselves, as well as the probabilistic logic part of the system. 

## Milestone 3: Compositional SynerGAN
Finally, a composition of SynerGAN modules can be used on many different kinds of complex input data. For evaluating and relating it to existing methods we propose to consider full scene visual parsing and use datasets for image segmentation such as Coco. These include many complex visual scenes with labels for the objects contained within. There is many ways to visualize full scenes parsed with a network of SynerGAN modules and this should provide interesting insights for experimentation as well.

For this, the clustering of image regions has to be implemented and tuned. This clustering algorithm needs to perform descent clustering for the first steps of the iteration, and needs to take into consideration the outputs of the first trained models to iteratively refine clusters. This needs to be implemented to work within one framework with the components of SynerGAN nodes.

