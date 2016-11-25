TODO:

Right now, most of the stuff is based on the tutorial at http://deeplearning.net/tutorial/lstm.html

It requires theano. We don't use the GPU stuff, but the automatic differentiation is pretty useful.

-Create function to prepare data to fit the algorithm (this corresponds to the the prepare_data function in the tutorial)

-Replace categorical output to have regression (? Not sure this is necessary). Basically the algorithm in the tutorial does classification, with n categories (the data is originally uses has binary classification). We can either use 3 categories (negative, neutral, positive) or use regression with rounding (since our categories are ordinal, neutral being halfway between negative and positive). Not sure what's the best course of action. 

-Take sgd function from tutorial and build our own. It can be done either in a function or in the main training loop. The idea is to create theano functions.

-Replicate main loop from tutorial, with enough differences that it's not plagiarism.

-Test, maybe do some changes to increase fit.

