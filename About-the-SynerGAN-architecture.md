![Diagram](https://github.com/opencog/semantic-vision/blob/master/figures/synergan.png)


[[ProNetInfoGAN]] involves a potentially quite generally structured set of latent variables. However, to make this work with a set of latent variables that has a complex structure, one needs a probabilistic inference method that plays nicely with this structure.  This is where the "neural-symbolic" aspect of the approach described here comes in. We propose to use symbolic methods for probabilistic logic and pattern mining to deal with the complex structure of latent variables. And we propose to do this in a way that fits naturally into the game underlying the InfoGAN architecture.

Specifically what we propose is:
  * Having the generative player in the game consist of a player that: generates a sample image/video via 
    * using symbolic probabilistic methods to create a sample of latent variable values
    * then using these values to guide the action of a generative neural network in creating an image/video
  * Having the discriminative player in the game consist of a player that: identifies a real versus fake image/video via
    * using a neural net to create a state (of neural activations) reflecting what it perceived in the image/video
    * using symbolic probabilistic methods to recognize patterns in the state of the neural net
    * using symbolic probabilistic inference to answer the query “is this image/video real or fake”?

Potentially, one could allow the symbolic probabilistic methods on the two sides of the game to share certain abstract knowledge with each other (i.e. in OpenCog these could both take place within the same Atomspace).   For instance, the knowledge gained by the generative network could be used to prune the backward chaining inference trees carried out in connection with the discriminative network. This will be interesting to explore.

In this way, the symbolic and sub symbolic aspects of the discriminative and generative process would adapt to work together, as the way for one side to win the game would be to have the different parts of its hybrid algorithm work together well.

On the generative side: If a neural net has M latent variables, to expose these to the symbolic component, it will be easiest to discretize the continuous latent variables into bins, thus ending up with $N > M$ “neural model predicates” in the symbolic system.  The symbolic system will then store a set of values of the form

$$
(\textrm{neural model predicate } k, \textrm{time interval } t, \textrm{value } v_{kt})
$$

and will then need to mine patterns among these values.  The patterns that it mines will represent dependencies among the neural model predicates.   

The symbolic system may also contain additional information pertinent to the neural model predicates.  For instance, in an OpenCog context (and to lapse temporarily into OpenCog lingo), if it it receiving other data concurrently with the visual data, then it may form HebbianLinks or SimultaneousANDLinks or other links associating combinations of neural model predicates with other data, e.g.

```
SimultaneousANDLink
    ANDLink
       neural model predicate 5 has value 1
       neural model predicate 44 has value 0
    other predicate 555 has value 1
```

Here the "other predicate" could reflect information from audio (e.g. a neural model predicate from a neural net analyzing acoustics) or from text input or any other available source.   

This additional information may be utilized in defining and identifying dependencies among the neural model predicates.

The symbolic system then needs a sampling algorithm, that enables it to sample a set of values for the neural model predicates that is guided by the various logical relationships that it contains, representing dependencies between these predicates.   In OpenCog this could be done using the SampleLink methodology, for example.

In OpenCog, the Pattern Miner and PLN would be the relevant components for identifying these dependencies.   Specific techniques have also been developed in OpenCog, for mining combinational patterns using ANDLinks and using these in PLN.

On the discriminative side, the symbolic system has a somewhat more difficult task, because it does not have a small number of latent variables to deal with.  However, the co-adaptation between the discriminative neural network and the symbolic system may help here.  If a certain subset of neurons in the discriminative network is identified as “symbolic output neurons”, then one can have the symbolic system construct neural model predicates from the values of these neurons.  As on the generative side, the neural network can then output to the symbolic system values of the form

$$
(\textrm{neural model predicate } k, \textrm{time interval } t, \textrm{value } v_{k,t})
$$

In order to win the game, the neural net should adapt so that the neurons identified as symbolic output neurons, tend to have patterns that are sensibly mine-able by a symbolic system.  What is needed to make this work is that, if the symbolic system cannot make any sense of the output of a certain symbolic output neuron, it should be able to send a signal back to the neural net that will tell the neural net learning algorithm to pay attention to adapting and changing the neural pathways leading up to that particular neuron.

As on the generative side, if there are co-occurences between these neural model predicate and other predicates, they can be identified and then used in learning dependencies between the neural model predicates.   And, as on the generative side, in an OpenCog context, pattern mining and PLN can both be useful in identified dependencies.   

What is asked of the symbolic network here is to estimate (where $T$ is a time interval)

```
  P( real non-simulated data during T | specific conjunction of neural model 
                               predicate values during T)
```

Doing this type of inference symbolically in an effective way requires a probabilistic logic engine that is good at conditioning inference on large conjunctions, and requires a pattern mining engine capable of finding relevant probabilities regarding the sub-conjunctions. 

It is then the estimates of these probabilities, coming from the symbolic inference engine, that are used in the game as judgments of discrimination.
