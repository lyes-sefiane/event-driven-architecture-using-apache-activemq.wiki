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