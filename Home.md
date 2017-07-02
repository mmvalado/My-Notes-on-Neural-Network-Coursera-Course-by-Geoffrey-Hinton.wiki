Welcome to the My-Notes-on-Neural-Network-Coursera-Course-by-Geoffrey-Hinton wiki!

# Week 2  
TBC  
# Week 3: Learning the weights of a linear neuron  
 * The perceptron convergence procedure works by ensuring that every time the weights change, they get closer to every “generously feasible” set of weights.
* This type of guarantee cannot be extended to more complex networks in which the average of two good solutions may be a bad solution, i.e. the weights get closer to the “generously feasible” set of weights, but the solutions get far apart from the targets.
*  “Multi-layer” neural networks do not use the perceptron learning procedure.

TBC

# Week 4: Neural Networks for Machine Learning
4.a Learning to predict the next word
* Obvious way to express regularities is as symbolic rules but finding the symbolic rules involves a difficult search through a large discreet space so model as a NN instead w/
** input := person1 + relationship (both 1-hot encodings)
** output := person2 (also 1-hot)
* Instead of predicting the 3rd term in a relationship, [A R B], we could provide all 3 as input and predict P([A R B] is correct) for this we'd need a whole bunch of "correct" facts as well as "incorrect" ones (fwc - negative sampling)