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