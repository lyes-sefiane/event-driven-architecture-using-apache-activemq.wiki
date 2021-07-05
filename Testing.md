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

# Spring Sleuth

```
publisher-service_1   | 2021-07-01 16:30:53.952  INFO [publisher-service,60ddedbd213cef24bbd86ac9170f1de5,2e122e7038daee84] 1 --- [nio-8081-exec-3] com.lsefiane.publisher.jms.JmsSender     : Sending : Message(timestamp=01-07-2021 16:30:53, messageBody=Hello Virtual Topic !) to : VirtualTopic.message

subscriber-service_3  | 2021-07-01 16:30:54.048  INFO [subscriber-service,60ddedbd213cef24bbd86ac9170f1de5,82b17b28269a5b5e] 1 --- [ntContainer#0-1] com.lsefiane.subscriber.jms.JmsReceiver  : Received : Message(timestamp=01-07-2021 16:30:53, messageBody=Hello Virtual Topic !)

```