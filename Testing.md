# Postman

```
POST : localhost:8080/publisher/publish/virtual-topic

Body
{
    "description": "description sample..."
}
```
<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images/usecase-1.PNG" width="100%"/>
</p>

# Case 1 : Message Delivered & Consumed Properly

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images//activemq-v-topic.PNG" width="100%"/>
<img src="https://raw.githubusercontent.com/wiki/lsefiane/publisher-subscriber-microservices/images//activemq-c-queue.PNG" width="100%"/>
</p>

## Logs

```
publisher-service_1   | INFO [publisher-service,60e31cb29f11360497323595e099d30c,c4f8c16deb696fa3] 1 --- [nio-8081-exec-5] com.lsefiane.publisher.jms.JmsSender     : Sending : Order(id=e5e729f1-b515-42d8-98ee-1d9c1f777acb, timestamp=05-07-2021 14:52:34, description=description sample...) to : VirtualTopic.order
subscriber-service_2  | INFO [subscriber-service,60e31cb29f11360497323595e099d30c,05a7e3f3e788c9ac] 1 --- [ntContainer#0-1] com.lsefiane.subscriber.jms.JmsReceiver  : Received : Order(id=e5e729f1-b515-42d8-98ee-1d9c1f777acb, timestamp=05-07-2021 14:52:34, description=description sample...)
subscriber-service_2  | INFO [subscriber-service,60e31cb29f11360497323595e099d30c,05a7e3f3e788c9ac] 1 --- [ntContainer#0-1] c.l.s.service.SubscriberService          : Creation Process invocation...
```

# Case 2 : Message Delivered Properly & An Exception Occurred While Consuming it