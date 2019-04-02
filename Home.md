LOAD DATA LOCAL PATH




list_namespace
list


DML  
create 'table','family1','family2'  

create_namespace  
drop_namespace  

disable 'tabla'  
drop 'tabla'   

DDL  
put 'table','key','family:column','value'  
get 'table','key'[,'family:column']
scan 'table',{COLUMNS=>'family'}  
delete 'table','key','family:column'  
deleteall 'table','key'  
  
  
  
  
 
  
import tensorflow as tf  
sess = tf.InteractiveSession()  
w1 = tf.Variable(tf.random_normal([2,3],mean=1.0,stddev=1.0))  
matx_cons = tf.constant([[0.7,0.9]])