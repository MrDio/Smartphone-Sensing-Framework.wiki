#### Import der Tensorflow-Bibliothek für maschinelles Lernen
```Python
import tensorflow as tf 
```
#### Parameter des Modells
#### Weiht = Gewicht, das pro Trainingsdurchlauf angepasst wird
```Python
W = tf.Variable([.3], dtype=tf.float32)
```
#### Bias = Zusätzliches spezielles Gewicht, das pro Trainingsdurchlauf angepasst wird
```Python
b = tf.Variable([-.3], dtype=tf.float32)
```
#### Model Input and Output
```Python
x = tf.placeholder(tf.float32)
linear_model = W*x + b
y = tf.placeholder(tf.float32)
```
#### loss = Aussage über die Accuracy ungefähr 1-loss = Accuracy
```Python
loss = tf.reduce_sum(tf.square(linear_model - y)) # sum of the squares
```
#### optimizer - je nach Optimizier besseres/schlechteres Ergebnis
```Python
optimizer = tf.train.GradientDescentOptimizer(0.01)
```
#### Calculationskette versteckt in der tensor (mehrdim. Matrix) variable : train
```Python
train = optimizer.minimize(loss)
```

#### training data
```Python
x_train = [1, 2, 3, 4] 
```
#### Gematched -> für Input x[0] =1 soll y[0] = 0 geliefert werden etc. 
```Python
y_train = [0, -1, -2, -3]
```
#### Trainingsschleife
```Python
init = tf.global_variables_initializer()
sess = tf.Session()
sess.run(init) # Zurücksetzen der Werte zu den falschen

for i in range(1000):
  sess.run(train, {x: x_train, y: y_train})
```
#### Evaluation der Accuracy
```Python
curr_W, curr_b, curr_loss = sess.run([W, b, loss], {x: x_train, y: y_train})
print("W: %s b: %s loss: %s"%(curr_W, curr_b, curr_loss))
```
```cmd
runfile('C:/Users/myLinearReg.py', wdir='C:/Users/')
W: [-0.9999969] b: [ 0.99999082] loss: 5.69997e-11
```
#### d.h. das perfekte Modell müsste so aussehen:
##### `y = -1*x + 1` mit einem Verlust von weniger als 0,00000000... % 