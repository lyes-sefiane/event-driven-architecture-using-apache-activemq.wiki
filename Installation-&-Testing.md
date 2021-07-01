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
