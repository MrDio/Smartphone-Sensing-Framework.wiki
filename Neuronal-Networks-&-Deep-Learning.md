#### Intro Neuronal Networks and Deep Learning Basics
You never work with neuronal networks or deep learning before? 

Our discussion will base on following chapters by 3Blue1Brown - Please watch the lectures by yourself and note your questions.

[ Chapter 1 | Deep Learning | But what *is* a Neural Network?](https://www.youtube.com/watch?v=aircAruvnKk)
<br>
[ Chapter 2 | Deep Learning | Gradient descent, how neural networks learn?](https://www.youtube.com/watch?v=IHZwWFHWa-w)<br>
[ Chapter 3 | Deep Learning | What is backpropagation really doing?](https://www.youtube.com/watch?v=Ilg3gGewQ5U)

Intros to AI in general, Deep Learning and TensorFlow can be found [here](https://www.deeplearning.ai/).

#### Intro Neuronal Networks and Deep Learning Playground
First hands-on example? Follow this link and read the introduction article "Understanding neural networks with TensorFlow Playground". After that try to create your first classifier with 
the tensorflow playground. This is a great example to learn some basics. What are the input layers, what are output layers and even hidden layers, which problem I try to solve, learning rate, activation, test and train data etc. Just start with the gaussian dataset and create a classifier. Try to classify spiral finally - you will get a feeling for dataset complexity and limits very fast.
Source: [Understanding neural networks with TensorFlow Playground](https://cloud.google.com/blog/big-data/2016/07/understanding-neural-networks-with-tensorflow-playground) 
Try out 
[TensorFlow Playground](https://playground.tensorflow.org/#activation=tanh&batchSize=10&dataset=circle&regDataset=reg-plane&learningRate=0.03&regularizationRate=0&noise=0&networkShape=4,2&seed=0.97954&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification&initZero=false&hideText=false)

#### Intro Tensorflow
About TensorFlow
TensorFlow™ is an open source software library for numerical computation using data flow graphs. Nodes in the graph represent mathematical operations, while the graph edges represent the multidimensional data arrays (tensors) communicated between them. The flexible architecture allows you to deploy computation to one or more CPUs or GPUs in a desktop, server, or mobile device with a single API. TensorFlow was originally developed by researchers and engineers working on the Google Brain Team within Google's Machine Intelligence research organization for the purposes of conducting machine learning and deep neural networks research, but the system is general enough to be applicable in a wide variety of other domains as well. Source: [tensorflow.org](https://www.tensorflow.org/)


#### Intro Keras
Keras is a high-level neural networks API, written in Python and capable of running on top of TensorFlow, CNTK, or Theano. It was developed with a focus on enabling fast experimentation. Being able to go from idea to result with the least possible delay is key to doing good research.

Use Keras if you need a deep learning library that:

Allows for easy and fast prototyping (through user friendliness, modularity, and extensibility).
Supports both convolutional networks and recurrent networks, as well as combinations of the two.
Runs seamlessly on CPU and GPU.
Source: [keras.io](https://keras.io/)

#### Step-by-step Keras


Follows


#### Step-by-step tensorflow

#### Import tensorflow lib for machine learning
```Python
import tensorflow as tf 
```
#### model parameters
#### weight = optimized per training cycle
```Python
W = tf.Variable([.3], dtype=tf.float32)
```
#### Bias = additional special weight, optimized per training cycle
```Python
b = tf.Variable([-.3], dtype=tf.float32)
```
#### Model Input and Output
```Python
x = tf.placeholder(tf.float32)
linear_model = W*x + b
y = tf.placeholder(tf.float32)
```
#### loss => statement about Accuracy ( ~ 1-loss )
```Python
loss = tf.reduce_sum(tf.square(linear_model - y)) # sum of the squares
```
#### optimizer - better/worse accuracy
```Python
optimizer = tf.train.GradientDescentOptimizer(0.01)
```
#### calculation chain hidden in tensor (moredim. Matrix) variable : train
```Python
train = optimizer.minimize(loss)
```

#### training data
```Python
x_train = [1, 2, 3, 4] 
```
#### matched values-> for Input x[0] =1 shall y[0] = 0 be delivered 
```Python
y_train = [0, -1, -2, -3]
```
#### Trainingsloop
```Python
init = tf.global_variables_initializer()
sess = tf.Session()
sess.run(init) # Reset to wrong/non optimal values

for i in range(1000):
  sess.run(train, {x: x_train, y: y_train})
```
#### Evaluation of the Accuracy
```Python
curr_W, curr_b, curr_loss = sess.run([W, b, loss], {x: x_train, y: y_train})
print("W: %s b: %s loss: %s"%(curr_W, curr_b, curr_loss))
```
```cmd
runfile('C:/Users/myLinearReg.py', wdir='C:/Users/')
W: [-0.9999969] b: [ 0.99999082] loss: 5.69997e-11
```
#### perfect/trained model should look like:
##### `y = -1*x + 1` with a loss less than 0,00000000...569997 % 