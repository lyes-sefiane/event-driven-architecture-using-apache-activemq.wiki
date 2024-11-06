# Welcome to the Event-Driven Architecture using Apache ActiveMQ wiki!

**Included Pages**

  * [Architecture][architecture]
  * [Technology Stack][technology-stack]
  * [The Twelve Factor App][the-twelve-factor-app-methodology]
  * [Development Environment][development-environment]
  * [Developmental Test & Evaluation][developmental-test-evaluation]
  * [Ubuntu Server VMs on Hyper-V][ubuntu-server-vms-hyper-v]
  * [Deployment][deployment]
      * [Docker Swarm][docker-swarm]
      * [Kubernetes][kubernetes]

[home]: https://github.com/lsefiane/publisher-subscriber-microservices/wiki/Event-Driven-Microservices
[architecture]: https://github.com/lsefiane/publisher-subscriber-microservices/wiki/Architecture
[technology-stack]: https://github.com/lsefiane/publisher-subscriber-microservices/wiki/Technology-Stack
[the-twelve-factor-app-methodology]: https://github.com/lyes-s/publisher-subscriber-microservices/wiki/The-Twelve-Factor-App-Methodology
[development-environment]: https://github.com/lyes-s/publisher-subscriber-microservices/wiki/Development-Environment
[developmental-test-evaluation]: https://github.com/lsefiane/publisher-subscriber-microservices/wiki/Developmental-Test-&-Evaluation
[ubuntu-server-vms-hyper-v]: https://github.com/lyes-s/publisher-subscriber-microservices/wiki/Ubuntu-Server-VMs-on-Hyper-V
[deployment]: https://github.com/lyes-s/publisher-subscriber-microservices/wiki/Deployment
[docker-swarm]: https://github.com/lyes-s/publisher-subscriber-microservices/wiki/Docker-Swarm
[kubernetes]: https://github.com/lyes-s/publisher-subscriber-microservices/wiki/Kubernetes


**Table Of Contents**

* [What is Event-Driven Architecture ?](#what-is-event-driven-architecture-)
* [What are Microservices ?](#what-are-microservices-)
* [What Is Java Message Service ?](#what-is-java-message-service-)
* [ActiveMQ Message Delivery Models](#activemq-message-delivery-models)
  * [Point-to-Point (Queue destination)](#point-to-point-queue-destination)
  * [Publish/Subscribe (Topic destination)](#publishsubscribe-topic-destination)
  * [Virtual Topics (Virtual Destinations)](#virtual-topics-virtual-destinations)
* [Objective](#objective)

# What Is Event-Driven Architecture ?

_Event Driven Architecture (EDA), is the pattern enabling the service to service communication via events and handling data changes as events. It highly supports loosely coupling and autonomous design principles._ [[1]](https://medium.com/google-cloud/different-microservices-cloud-native-architecture-flavors-how-google-cloud-supports-those-de2828fc7e4a)

# What Are Microservices ?
_Microservices (also known as the microservice architecture), is an architectural style that structures an application as a collection of services that are_

* Highly maintainable and testable
* Loosely coupled
* Independently deployable
* Organized around business capabilities
* Owned by a small team

_The microservice architecture enables the rapid, frequent and reliable delivery of large, complex applications._ [[2]](https://microservices.io/)

# What Is Java Message Service ?

_The Java Message Service (JMS) was designed to make it easy to develop business applications that asynchronously send and receive business data and events. JMS defines a set of interfaces and semantics that allow Java applications to communicate with other messaging implementations. A JMS implementation is known as a JMS provider, such as : Apache ActiveMQ._ [[3]](https://www.oracle.com/technical-resources/articles/java/intro-java-message-service.html)

# ActiveMQ Message Delivery Models

### Point-to-Point (Queue destination)
*"In this model, a message is delivered from a producer to one consumer. The messages are delivered to the destination, which is a queue, and then delivered to one of the consumers registered for the queue. 
While any number of producers can send messages to the queue, each message is guaranteed to be delivered, and consumed by one consumer. If no consumers are registered to consume the messages, the queue holds them until a consumer registers to consume them."* [[3]](https://www.oracle.com/technical-resources/articles/java/intro-java-message-service.html) "_So Queues implement a reliable load balancer in JMS_." [[4]](https://activemq.apache.org/how-does-a-queue-compare-to-a-topic.html)

[[images/producer-consumer.PNG]]

### Publish/Subscribe (Topic destination)
*"In this model, a message is delivered from a producer to any number of consumers. Messages are delivered to the topic destination, and then to all active consumers who have subscribed to the topic. In addition, any number of producers can send messages to a topic destination, and each message can be delivered to any number of subscribers. If there are no consumers registered, the topic destination doesn't hold messages unless it has durable subscription for inactive consumers. A durable subscription represents a consumer registered with the topic destination that can be inactive at the time the messages are sent to the topic."* [[3]](https://www.oracle.com/technical-resources/articles/java/intro-java-message-service.html)

[[images/publisher-subscriber.PNG]]

### Virtual Topics (Virtual Destinations)

Virtual topics are a combination of topics and queues.

"_The idea behind virtual topics is that producers send to a topic in the usual JMS way. Consumers can continue to use the Topic semantics in the JMS specification. However if the topic is virtual, consumer can consume from a physical queue for a logical topic subscription, allowing many consumers to be running on many machines & threads to load balance the load._" [[4]](https://activemq.apache.org/virtual-destinations.html)

[[images/publisher-subscriber-virtual-topic.PNG]]

# Objective

The purpose of this study is to implement service to service communication via asynchronous message processing approach [[5]](https://dzone.com/articles/best-practices-for-event-driven-microservice-archi) based on Virtual Topics in the microservices ( [Architecture](https://github.com/lsefiane/publisher-subscriber-microservices/wiki/Architecture) ) context with Java Ecosystem ( [Technology Stack](https://github.com/lsefiane/publisher-subscriber-microservices/wiki/Technology-Stack) ).