![Compositional SynerGAN: Composition of SynerGAN networks. From the raw image on the left we perform the initial clustering step. This will not yield perfect clusters but allows us to instantiate the first stage of SynerGAN networks (blue and green nodes). We then proceed to train these models on the clusters using the SynerGAN method. We then use the output of these trained networks as additional features for the clustering which results in more refined clusters, taking into consideration the kinds of features the SynerGAN networks extract. We repeat the process and instantiate new SynerGAN networks and train them on the newly formed clusters.](https://raw.githubusercontent.com/opencog/semantic-vision/master/figures/composition.png)

To create a neural net model of a whole visual scene (e.g. a photograph of a natural scene taken by a camera, or a frame or series of frames in a movie, or a still shot or snippet of video from a robot camera), multiple approaches are possible.   

Firstly, one can think about a single, large neural net that processes the entire scene.   This makes perfectly good sense, but if one is looking at models that include probabilistic models (sets of interdependent latent variables) feeding structured noise into neural nets embodying generative models, then one has an issue in that the number of latent variables needed to model natural scenes would be very large.   The system of interdependent probabilistic variables needed to model a natural scene could number in the tens of thousands at least.   Directly learning neural net models with this many latent variables seems infeasible given present technologies and hardware (though it may not be infeasible in principle).

An alternative approach is to learn neural net models that recognize and model particular types of entities observed in static or dynamic visual scenes.   For instance, a model of human heads; a model of laptops; a model of mountains; etc.  Learning a model of this nature is much more tractable; the number of latent variables needed to generate an image or video of a human head, mountain or laptop is going to be much more tractable.   

For this model composition based approach though, two major questions arise:

  1. How does the AI system decide what are the entities that get their own neural net models? In an explicit training based approach, a human decides this: i.e. a human feeds a neural net $10^5$ images of human heads, and asks the training algorithm to learn a model of these images.   But an AI agent confronted with the world on its own, doesn’t have anyone to prepare training datasets like this for it.

  2. How do the models for different entities interoperate?   For instance, suppose a person is wearing glasses.  Suppose the system has a neural net model of glasses.  How does it incorporate this model of glasses in its model of human heads?  How does it know that it’s the glasses model is should incorporate, instead of the frog-foot or handbag or amoeba model?

These questions  may be addressed in a number of different ways.  The Compositional SynerGAN architecture comprises one method, in which SynerGAN networks are composed together in a natural and flexible way.

Let us use the term “snippet” to refer to a region of an image or a spatiotemporal region of a video.   The first step in the Compositional SynerGAN approach is to use clustering in the following way:

  1. Clustering can be used to identify sets of snippets that form statistical clusters (i.e. so that the elements of the cluster are relatively similar to each other, and relatively different from other things).  Many clustering algorithms exist, and none of them works perfectly in complex real-world cases, but they provide a rough-and-ready tool for dividing entities into categories with absolutely no outside supervision.  

If one has a number of neural net models in one’s library already, then the “feature set” associated with a snippet, and used as input to the clustering algorithm, can include information (e.g. latent variable values) of any neural net models that apply to the snippet or its sub-snippets or super-snippets.

Given a cluster of snippets, one can then seek to build a neural net model of the snippets in the cluster.  Since the clustering algorithm is likely to have been imperfect in identifying the cluster boundaries, one would want to prioritize concision (“Occam prior”) over accuracy in the loss function for this neural net.  That is, one should be OK with a neural net that is concise and that accurately models some set that is reasonably overlapping with the cluster one began with.

  2.  Given a cluster of snippets, when one seeks to learn a model of that cluster (a “cluster model”), one can have both the generative network corresponding to the cluster take as input:

    - the raw pixel or voxel data corresponding to the snippets in the cluster
    - the outputs given by any “associated generative model”, i.e. any generative model that applies to snippets overlapping significantly with snippets in the cluster. Here, to apply an associated model to a snippet and generate outputs, one should optimize the latent variables of the model for optimum fit (and this should take into account new dependencies created in the context of learning the cluster model, as discussed below).

An important subtlety is that the latent variables of these “associated models” whose outputs are included in the “cluster model,” may also be connected with the latent variables for the model of the cluster, and with each other’s latent variables.  Or to put it differently: the probabilistic model associated with the cluster, may include new latent variables, and may also include latent variables specifically indicating dependencies between latent variables associated with different associated models, and dependencies between latent variables associated with one or more associated model and the cluster model.

Similarly, one can have the discriminative network corresponding to the cluster take as input

  - the raw pixel or voxel data corresponding to the snippets in the cluster
  - the outputs given by any “associated discriminative model”, i.e. any generative model that applies to snippets overlapping significantly with snippets in the cluster.

So for instance, suppose one had a cluster of image snippets corresponding roughly to human heads.  If one already had a model of glasses, then the set of snippets to which the glasses model applied would have a significant overlap with the set of snippets in the “human head” cluster.  So in building a generative model for the human head cluster, it would make sense to generate a glasses model for each snippet in the cluster involving a head with glasses … and use this glasses model to create simulated glasses, as part of the task of creating the simulated human head with glasses.  

However, when glasses are on ears that are covered with hair, they may look a little different than when they’re sitting a desk. Similarly, hair may look a little different when falling over glasses than when not.  These dependencies would be captured by new dependencies between the latent variables of the glasses model and the latent variables of the hair model, created as part of the formation of the human-head generative model.

If one had a glasses model, a mouth model, an eye  model and a hair model (speaking in each case of generative models), then the job of the human head generative model would be to combine the latent variables from all of these associated generative models, along with any new cross-cutting latent variables learned and any new purely head-level latent variables learned, to generate “structured noise” to feed into a neural network that takes the raw pixel data and the output of these associated generative models, to generate a simulated human head.

## Choosing Which Models To Apply

When parsing a whole scene, then, the initial determination of what models to apply to the snippets within the scene can be done using the same similarity  metric used in the clustering that guides model learning.  This can be made very fast if one uses a cover tree or some similar mechanism to store a large number of example snippets (each one of which associated with a cluster associated with a model) in a rapidly searchable way, so as to avoid doing a lot of needless comparisons.   Basically one would then

  - do some simple image/video segmentation to find “promising snippets”
  - for each promising snippet, search in the cover tree to find similar snippets
  - apply the models associated with these similar snippets
  - next, if there is enough time and the image/video is considered important, or if not enough has been recognized in the image/video, try other models that are associated with the models tried in the previous step


