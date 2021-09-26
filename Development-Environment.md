# Pub/Sub Microservices

[[images/Dev-Mode.PNG]]

# Docker Compose

```
docker-compose --env-file .env up --build -d

Creating openzipkin-zipkin ... done
Creating hashicorp-consul  ... done
Creating apache-activemq   ... done
Creating gateway-service    ... done
Creating subscriber-service ... done
Creating publisher-service  ... done
```
* 1 instance  : Consul
* 1 instance  : ActiveMQ
* 1 instance  : Zipkin
* 1 instance  : Gateway Service
* 1 instance  : Publisher Service
* 1 instance  : Subscriber Service

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/docker containers-v2.PNG" width="100%"/>
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/docker images-v2.PNG" width="100%"/>
</p>

# Consul

```
http://localhost:8500
```
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/consul-v2.PNG" width="100%"/>
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/consul-2-v2.PNG" width="100%"/>
</p>

# ActiveMQ

```
http://localhost:8161/admin/

User : admin

Password : admin
```
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/activemq-install.PNG" width="100%"/>
</p>

# Zipkin
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/zipkin-install.PNG" width="100%"/>
</p>