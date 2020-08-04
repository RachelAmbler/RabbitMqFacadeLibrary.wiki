# Welcome to the RabbitMqFacadeLibrary wiki!

## Connecting to a Rabbit Broker is easy:

`RabbitMqEndpoint.ConnectToRabbit(broker, "/", login, password, 0, "RabbitMqFacadeTest1", cts);`

The facade has two factory methods, one to create a publisher, the other a consumer:

### Creating a publisher

```
var mp = new MessageParameters()
            {
                    AutoAck = false,
                    Durable = true,
                    Mandatory = true,
                    Persistent = true,
                    Priority = 3,
                    Resilient = true,
                    TimeOut = 32000
            };

var ep = new PublisherParameters()
            {
                    AutoDelete = false,
                    Durable = true,
                    AcceptReplies = true,
                    ReplyQueueTtl = 8000,
                    Ttl = 8000,
                    EnableConfirmSelect = true
            };

var publisher = RabbitMqEndpoint.NewOutboundPublisher("test", "d",  "d", ep, mp);
```

### Creating a consumer

```
var cp = new ConsumerParameters()
            {
                    AutoAckMode = ConsumerParameters.AutoAckModeEnum.Manual,
                    AutoDelete = false,
                    Durable = true
            };
var consumer = RabbitMqEndpoint.NewInboundConsumer("test", "d", "d", cp);

consumer.IncomingMessage += OnIncomingMessage;
            
consumer.Listen();
```

### Publishing a RPC message is easy!:

```
 var response = await publisher.SendRpcMessageAsync("My name is Bob");
 if(response == null)
     Console.WriteLine("No one there!");
 else
     Console.WriteLine(RabbitMqEndpoint.ConvertMessageToString(response));
```