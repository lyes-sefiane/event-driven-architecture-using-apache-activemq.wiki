# Pub/Sub Microservices Architecture

[[images/PubSub Microservices Architecture.PNG]]

# Publisher Service Class Diagram

[[images/publisher-service-uml.PNG]]

# Subscriber Service Class Diagram

[[images/subscriber-service-uml.PNG]]

# ActiveMQ XML Configuration

## Vitual Topic Naming Convention

```
VirtualTopic.<name>
```
[More Details](https://activemq.apache.org/virtual-destinations)


## Consumer (of Virtual Topic) Naming Convention

```
Consumer.<name>.VirtualTopic.<name>
```
[More Details](https://activemq.apache.org/virtual-destinations)

## Dead-Letter Strategy

Individual Dead-Letter Strategy (One Queue Per Consumer)

```
<policyEntry queue=">">
  <deadLetterStrategy>
      <individualDeadLetterStrategy queuePrefix="DLQ." useQueueForQueueMessages="true"/>
  </deadLetterStrategy>
</policyEntry>
```
[More Details](https://activemq.apache.org/message-redelivery-and-dlq-handling.html)


## Re-delivery Policy

```
maximumRedeliveries = 6 (Default)
```
Maximum number of times a message will be redelivered before it is considered a poisoned pill and returned to the broker so it can go to a Dead Letter Queue. [More Details](https://activemq.apache.org/redelivery-policy.html)