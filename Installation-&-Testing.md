# Maven

```
mvn clean install

```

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

