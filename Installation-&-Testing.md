# Maven

```
mvn clean install

[INFO] Reactor Summary for publisher-subscriber-microservices 0.0.1-SNAPSHOT:
[INFO]
[INFO] publisher-subscriber-common ........................ SUCCESS [  5.093 s]
[INFO] publisher-service .................................. SUCCESS [ 10.326 s]
[INFO] subscriber-service ................................. SUCCESS [ 11.882 s]
[INFO] gateway-service .................................... SUCCESS [  9.288 s]
[INFO] publisher-subscriber-microservices ................. SUCCESS [  0.063 s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  36.934 s
[INFO] Finished at: 2021-07-01T12:43:17-04:00
[INFO] ------------------------------------------------------------------------

```

# Docker Compose

```
docker-compose --env-file .env up -d

Starting openzipkin-zipkin ...
Starting hashicorp-consul  ...
Starting apache-activemq   ...
Starting hashicorp-consul  ... done
Starting gateway-service   ...
Starting openzipkin-zipkin ... done
Starting apache-activemq   ... done
Starting publisher-subscriber-microservices_subscriber-service_1 ...
Starting publisher-subscriber-microservices_subscriber-service_2 ...
Starting publisher-subscriber-microservices_subscriber-service_3 ...
Starting publisher-subscriber-microservices_publisher-service_1  ...
Starting publisher-subscriber-microservices_publisher-service_2  ...
Starting gateway-service                                         ... done
Starting publisher-subscriber-microservices_subscriber-service_3 ... done
Starting publisher-subscriber-microservices_publisher-service_2  ... done
Starting publisher-subscriber-microservices_subscriber-service_2 ... done
Starting publisher-subscriber-microservices_publisher-service_1  ... done
Starting publisher-subscriber-microservices_subscriber-service_1 ... done

```
* 1 instance  : Consul
* 1 instance  : ActiveMQ
* 1 instance  : Zipkin
* 1 instance  : Gateway Service
* 2 instances : Publisher Service
* 3 instances : Subscriber Service

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/docker containers.PNG" width="100%"/>
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/docker images.PNG" width="100%"/>
</p>

# Consul

```
http://localhost:8500

```
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/consul.PNG" width="100%"/>
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/consul-2.PNG" width="100%"/>
</p>

# Postman

```
POST : localhost:8080/publisher/publish/virtual-topic

Body
{
    "messageBody": "Hello Virtual Topic !"
}
```
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/postman.PNG" width="100%"/>
</p>

# ActiveMQ

```
http://localhost:8161/admin/

User : admin

Password : admin

```
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/virtual-topic.PNG" width="100%"/>
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/queue.PNG" width="100%"/>
</p>

# Spring Sleuth

```
publisher-service_1   | 2021-07-01 16:30:53.952  INFO [publisher-service,60ddedbd213cef24bbd86ac9170f1de5,2e122e7038daee84] 1 --- [nio-8081-exec-3] com.lsefiane.publisher.jms.JmsSender     : Sending : Message(timestamp=01-07-2021 16:30:53, messageBody=Hello Virtual Topic !) to : VirtualTopic.message

subscriber-service_3  | 2021-07-01 16:30:54.048  INFO [subscriber-service,60ddedbd213cef24bbd86ac9170f1de5,82b17b28269a5b5e] 1 --- [ntContainer#0-1] com.lsefiane.subscriber.jms.JmsReceiver  : Received : Message(timestamp=01-07-2021 16:30:53, messageBody=Hello Virtual Topic !)

```

# Zipkin
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/zipkin-1.PNG" width="100%"/>
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/zipkin-2.PNG" width="100%"/>
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/zipkin-3.PNG" width="100%"/>
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/zipkin-4.PNG" width="100%"/>
</p>