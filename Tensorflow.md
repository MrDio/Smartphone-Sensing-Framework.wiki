```Python
import tensorflow as tf # Import der Tensorflow-Bibliothek für maschinelles Lernen

# Parameter des Modells
# Weiht = Gewicht, das pro Trainingsdurchlauf angepasst wird
W = tf.Variable([.3], dtype=tf.float32)
# Bias = Zusätzliches spezielles Gewicht, das pro Trainingsdurchlauf angepasst wird
b = tf.Variable([-.3], dtype=tf.float32)

# Model input and output
x = tf.placeholder(tf.float32)
linear_model = W*x + b
y = tf.placeholder(tf.float32)

# loss = Aussage über die Accuracy ungefähr 1-loss = Accuracy
loss = tf.reduce_sum(tf.square(linear_model - y)) # sum of the squares
# optimizer - je nach Optimizier besseres/schlechteres Ergebnis
optimizer = tf.train.GradientDescentOptimizer(0.01)
# Calculationskette versteckt in der tensor (mehrdim. Matrix) variable : train
train = optimizer.minimize(loss)

# training data
x_train = [1, 2, 3, 4] 
# Gematched -> für Input x[0] =1 soll y[0] = 0 geliefert werden etc. 
y_train = [0, -1, -2, -3]

# Trainingsschleife
init = tf.global_variables_initializer()
sess = tf.Session()
sess.run(init) # Zurücksetzen der Werte zu den falschen

for i in range(1000):
  sess.run(train, {x: x_train, y: y_train})

# Evaluation der Accuracy
curr_W, curr_b, curr_loss = sess.run([W, b, loss], {x: x_train, y: y_train})
print("W: %s b: %s loss: %s"%(curr_W, curr_b, curr_loss))
```