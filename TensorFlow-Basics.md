welcome to TensorFlow Tutorials,


`a = tf.constant(5, name="input_a")
b = tf.constant(3, name="input_b")
c = tf.multiply(a,b, name="mul_c")
d = tf.add(a,b, name="add_d")
e = tf.add(c,d, name="add_e")

sess = tf.Session()
output = sess.run(e)
print(output)


# Lets visualize the Data by using Tensorboard
#this "my_graph" dir will be created in your current code/project directory
# execute this command  < tensorboard --logdir="my_graph" >   on your terminal -> copy the url & paste in browers,

writer = tf.summary.FileWriter('./my_graph', sess.graph)
print(sess.run(e))
writer.close()
sess.close()
`





