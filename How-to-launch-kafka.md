# How to launch kafka

In this meeting we finally fount out a good configuration for kafka and manage to launch it.

## To correctly launch kafka is necesary having some considerations in mind:

* You can launch **zookeeper** and **kafka** separately by using **start_zookeeper.bat** and **start_kafka.bat**, but is needed some wait time between one and another for both to start succesfully.

* The optimal way to launch the server would be using **launch.bat** that launchs both bat files in different windows with a timeout of 10 seconds. If this timeout isn't enough it can be changed (time to start servers depends on the machine).

* Mock application is started in localhost:8090.

* To send messages you can start a producer with 
** bin/kafka-console-producer.sh --broker-list localhost:9092 --topic _nameOfTheTopic_
** Then with this launched you simply write messages via console

