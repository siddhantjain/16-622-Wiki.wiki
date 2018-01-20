# Notes

CRF is one kind of a probabilistic graphical model that is used to in case of classifying sequential data. The idea is that if there is a dependency in the ordered data that we receive, it is important to include this dependency as a part of the features we use to figure out the label for a particular data-point. Hidden Markov models and Maximum entropy Markov models can also be used, but CRFs are deemed better because they have a better representational capacity (i.e, they can represent all of the relationships which can be modelled with HMMs and them some more). Following are some notes from the paper and another blog article that help understand the model.

So the way CRFs work is as follows:

### Set-up
Consider a bunch of data-points to be labelled (imagine each individual data point is a word and the bunch is a sentence) for which we define a **feature function**. A feature function basically takes the bunch, the data point itself, the label we are considering associating with the data point and the label associated with the previous data point (or any other data points. the other data points we consider are what constitutes the graph of the CRF). The feature function returns some real value. We then also define a weight that associated with this feature function. While training, it is this weight that we will learn. Based on our domain knowledge, we will define a whole set of feature functions.

### Training
Generally for training, gradient descent/ascent is used. Given the true labels, we try to get weights of the feature functions, such that the probability of the true label is maximized.

### Classification/Testing
Training methodology gives away how do we get a label for an unseen example: Used the learn weights to get the classification probability score for each possible labelling (so if there are k words and m possible labels, we potentially have to compute, m<sup>k</sup> scores). This problem can be solved more optimally though by using the viterbi algorithm (apparently). 

### Points of difference from HMMs/MEMMs
The reason why CRFs are preferred over other similar models, like HMMs and MEMMs, is because they tend to solve the "label bias problem". The label bias problem arises because in typical graphical models we go sequentially. That is, we start with a particular state and then decide which branch to chose based on our previous state and the current value. Now, this means that each state, the next state is decided by just the previous state. Which is all good in situations where this is actually the case. Often, we would want that the chance of being in a state should depend on all the states and hence, we need an alternative optimisation condition that takes all the labels into account. __In other words, instead of maximising the probability of a particular data point having a particular label, given the data point preceding it has a certain label, we maximize the probability that all data points in the sequence have a certain set of labels together__.


## References
This explanation may not be articulated in the best possible manner. I used the following references, which probably articulate much better - check them out to understand even better!

1. Original paper: [https://repository.upenn.edu/cgi/viewcontent.cgi?article=1162&context=cis_papers](https://repository.upenn.edu/cgi/viewcontent.cgi?article=1162&context=cis_papers)  
2. Blog 1: [http://blog.echen.me/2012/01/03/introduction-to-conditional-random-fields/](http://blog.echen.me/2012/01/03/introduction-to-conditional-random-fields/)
3. Blog 2: [http://davidsbatista.net/blog/2017/11/13/Conditional_Random_Fields/](http://davidsbatista.net/blog/2017/11/13/Conditional_Random_Fields/) 