# Maven

```
mvn clean install

```
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/maven.PNG" width="100%"/>
</p>

# Docker Compose

```
docker-compose --env-file .env up -d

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