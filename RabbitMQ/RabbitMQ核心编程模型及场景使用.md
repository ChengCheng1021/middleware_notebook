# 1.基础概念

![image.png](assets/RabbitMQ核心编程模型及场景使用-1.png)

# 2.RabbitMQ基础编程模型

## 2.1 maven依赖

```xml
<dependency>
    <groupId>com.rabbitmq</groupId>
    <artifactId>amqp-client</artifactId>
    <version>5.9.0</version>
</dependency>
```

## 2.2、基础编程模型

这些各种各样的消息模型其实都对应一个比较统一的基础编程模型。可以参见上一章节的基础示例进行理解。

### step1 首先创建连接，获取Channel

```java
ConnectionFactory factory = new ConnectionFactory();
factory.setHost(HOST_NAME);
factory.setPort(HOST_PORT);
factory.setUsername(USER_NAME);
factory.setPassword(PASSWORD);
factory.setVirtualHost(VIRTUAL_HOST);
Connection connection = factory.newConnection();
Channel channel = connection.createChannel();
```

通常情况下，我们在一个客户端里都只是创建一个Channel就可以了，因为一个Channel只要不关闭，是可以一直复用的。但是，如果你想要创建多个Channel，要注意一下Channel冲突的问题。

在创建channel时，可以在createChannel方法中传入一个分配的int参数channelNumber。这个ChannelNumber就会作为Channel的唯一标识。而RabbitMQ防止ChannelNumber重复的方式是：如果对应的Channel没有创建过，就会创建一个新的Channel。但是如果ChannelNumber已经创建过一个Channel了，这时就会返回一个null。

### step2 声明Exchange-可选

关键代码：

```java
channel.exchangeDeclare(String exchange, String type, boolean durable, boolean autoDelete,Map<String, Object> arguments) throws IOException;
```

api说明：

Declare an exchange.  
Params:  
exchange – the name of the exchange  
type – the exchange type  
durable – true if we are declaring a durable exchange (the exchange will survive a server restart)  
autoDelete – true if the server should delete the exchange when it is no longer in use  
arguments – other properties (construction arguments) for the exchange  
Returns:  
a declaration-confirm method to indicate the exchange was successfully declared  
Throws:  
IOException – if an error is encountered  
See Also:  
AMQP.Exchange.Declare, AMQP.Exchange.DeclareOk

Exchange在消息收发过程中是一个可选的步骤，如果要使用就需要先进行声明。在声明Exchange时需要注意，如果Broker上没有对应的Exchange，那么RabbitMQ会自动创建一个新的交换机。但是如果Broker上已经有了这个Exchange，那么你声明时的这些参数需要与Broker上的保持一致。如果不一致就会报错。

声明Exchange时可以填入很多参数。实际上这些参数，包括最后的arguments中可以传入哪些参数，在管理控制台中都有。关键属性在页面上都有解释。

![image.png](assets/RabbitMQ核心编程模型及场景使用-2.png)

Exchange有四种类型，对应了四种不同的消息分发逻辑。下面介绍消息场景时会详细分析。

### step3 声明queue

关键代码：

```java
channel.queueDeclare(String queue, boolean durable, boolean exclusive, boolean autoDelete, Map<String, Object> arguments);
```

api说明：

Declare a queue  
Parameters:  
**queue** the name of the queue  
**durable** true if we are declaring a durable queue (the queue will survive a server restart)  
**exclusive** true if we are declaring an exclusive queue (restricted to this connection)  
**autoDelete** true if we are declaring an autodelete queue (server will delete it when no longer in use)  
**arguments** other properties (construction arguments) for the queue  
Returns:  
a declaration-confirm method to indicate the queue was successfully declared  
Throws:  
java.io.IOException - if an error is encountered  
See Also:  
com.rabbitmq.client.AMQP.Queue.Declare  
com.rabbitmq.client.AMQP.Queue.DeclareOk

这是应用开发过程中必须要声明的一个组件。与Exchange一样，如果你声明的Queue在Broker上不存在，RabbitMQ会创建一个新的队列。但是如果Broker上已经有了这个队列，那么声明的属性必须和Broker上的队列保持一致，否则也会报错。

声明Queue时，同样大部分的参数是可以从管理平台看到的。比如Durability，AutoDelete以及后面的arguments参数可以传哪些参数，都可以从页面上看到。

![image.png](assets/RabbitMQ核心编程模型及场景使用-3.png)

Durablility表示是否持久化。Durable选项表示会将队列的消息写入硬盘，这样服务重启后这些消息就不会丢失。而另外一个选项Transient表示不持久化，消息只在内存中流转。这样服务重启后这些消息就会丢失。当然这也意味着消息读写的效率会比较高。

但是Queue与Exchange不同的是， 队列类型并没有在API中体现。这是因为不同类型之间的Queue差距是很大的，无法用统一的方式来描述不同类型的队列。比如对于Quorum和Stream类型，根本就没有Durability和AutoDelete属性，他们的消息默认就是会持久化的。后面的属性参数也会有很大的区别。

唯一有点不同的是队列的Type属性。在客户端API中，目前并没有一个单独的字段来表示队列的类型。只能通过后面的arguments参数来区分不同的队列。

如果要声明一个Quorum队列，则只需要在后面的arguments中传入一个参数，**x-queue-type**，参数值设定为**quorum**。

```java
Map<String,Object> params = new HashMap<>();
params.put("x-queue-type","quorum");
//声明Quorum队列的方式就是添加一个x-queue-type参数，指定为quorum。默认是classic
channel.queueDeclare(QUEUE_NAME, true, false, false, params);
```

注意：1、对于Quorum类型，durable参数就必须是true了，设置成false的话，会报错。同样，exclusive参数必须设置为false

如果要声明一个Stream队列，则 **x-queue-type**参数要设置为 **stream** .

```java
 Map<String,Object> params = new HashMap<>();
        params.put("x-queue-type","stream");
        params.put("x-max-length-bytes", 20_000_000_000L); // maximum stream size: 20 GB
        params.put("x-stream-max-segment-size-bytes", 100_000_000); // size of segment files: 100 MB
        channel.queueDeclare(QUEUE_NAME, true, false, false, params);
```

注意：1、同样，durable参数必须是true，exclusive必须是false。 --你应该会想到，对于这两种队列，这两个参数就是多余的了，未来可以直接删除。

2、x-max-length-bytes 表示日志文件的最大字节数。x-stream-max-segment-size-bytes 每一个日志文件的最大大小。这两个是可选参数，通常为了防止stream日志无限制累计，都会配合stream队列一起声明。

实际项目中用得最多的是RabbitMQ的Classic经典队列，但是从RabbitMQ官网就能看到， 目前RabbitMQ更推荐的是使用Quorum队列。至于Stream队列目前企业用得还比较少。

### step4 声明Exchange与Queue的绑定关系-可选

关键代码：

```java
channel.queueBind(String queue, String exchange, String routingKey) throws IOException;
```

api说明：

Bind a queue to an exchange, with no extra arguments.  
Params:  
queue – the name of the queue  
exchange – the name of the exchange  
routingKey – the routing key to use for the binding  
Returns:  
a binding-confirm method if the binding was successfully created  
Throws:  
IOException – if an error is encountered  
See Also:  
AMQP.Queue.Bind, AMQP.Queue.BindOk

如果我们声明了Exchange和Queue，那么就还需要声明Exchange与Queue的绑定关系Binding。有了这些Binding，Exchange才可以知道Producer发送过来的消息将要分发到哪些Queue上。这些Binding涉及到消息的不同分发逻辑，与Exchange和Queue一样，如果Broker上没有建立绑定关系，那么RabbitMQ会按照客户端的声明，创建这些绑定关系。但是如果声明的Binding存在了，那么就需要与Broker上的保持一致。

另外，在声明Binding时，还可以传入两个参数， routingKey和props。这两个参数都是跟Exchange的消息分发逻辑有关。

### step5 Producer根据应用场景发送消息到queue

关键代码：

```java
channel.basicPublish(String exchange, String routingKey, BasicProperties props,message.getBytes("UTF-8")) ;

```

api说明：  
Publish a message. Publishing to a non-existent exchange will result in a channel-level protocol exception, which closes the channel. Invocations of Channel#basicPublish will eventually block if a resource-driven alarm is in effect.  
Parameters:  
**exchange** the exchange to publish the message to  
**routingKey** the routing key  
**props** other properties for the message - routing headers etc  
**body** the message body

这其中Exchange如果不需要，传个空字符串就行了。routingKey跟Exchange的消息分发逻辑有关。

然后关于props参数，可以传入一些消息相关的属性。这些属性你同样不用死记。管理控制台上有明确的说明。

![image.png](assets/RabbitMQ核心编程模型及场景使用-4.png)

props的这些配置项，可以用RabbitMQ中提供的一个Builder对象来构建。

```java
AMQP.BasicProperties.Builder builder = new AMQP.BasicProperties.Builder(); 
  //对应页面上的Properties部分，传入一些预定的参数值。
  builder.deliveryMode(MessageProperties.PERSISTENT_TEXT_PLAIN.getDeliveryMode());
  builder.priority(MessageProperties.PERSISTENT_TEXT_PLAIN.getPriority());
  //builder.headers(headers);对应页面上的Headers部分。传入自定义的参数值
  builder.build()
        AMQP.BasicProperties prop = builder.build();
```

在发送消息时要注意一下消息的持久化问题。MessageProperties.PERSISTENT\_TEXT\_PLAIN是RabbitMQ提供的持久化消息的默认配置。而RabbitMQ中消息是否持久化不光取决于消息，还取决于Queue。通常为了保证消息安全，会将Queue和消息同时声明为持久化。

### step6 Consumer消费消息

定义消费者，消费消息进行处理，并向RabbitMQ进行消息确认。确认了之后就表明这个消息已经消费完了，否则RabbitMQ还会继续发起重试。

Consumer主要有两种消费方式  
**1、被动消费模式**

Consumer等待rabbitMQ 服务器将message推送过来再消费。一般是启一个一直挂起的线程来等待。  
关键代码

```java
channel.basicConsume(String queue, boolean autoAck, Consumer callback);
```

api说明：  
Start a non-nolocal, non-exclusive consumer, with a server-generated consumerTag.  
Parameters:  
**queue** the name of the queue  
**autoAck** true if the server should consider messages acknowledged once delivered; false if the server should expect explicit acknowledgements  
**callback** an interface to the consumer object  
Returns:  
the consumerTag generated by the server

**2、另一种是主动消费模式**

Comsumer主动到rabbitMQ服务器上去拉取messge进行消费。  
关键代码

```java
GetResponse response = channel.basicGet(QUEUE_NAME, boolean autoAck);
```

api说明：  
Retrieve a message from a queue using com.rabbitmq.client.AMQP.Basic.Get  
Parameters:  
**queue** the name of the queue  
**autoAck** true if the server should consider messages acknowledged once delivered; false if the server should expect explicit acknowledgements  
Returns:  
a GetResponse containing the retrieved message data  
Throws:  
java.io.IOException - if an error is encountered  
See Also:  
com.rabbitmq.client.AMQP.Basic.Get  
com.rabbitmq.client.AMQP.Basic.GetOk  
com.rabbitmq.client.AMQP.Basic.GetEmpty

其中需要注意点的是autoAck。autoAck为true则表示消息被Consumer消费成功后，后续就无法再消费了。而如果autoAck设置为false，就需要在处理过程中手动去调用channel的basicAck方法进行应答。如果不应答的话，这个消息同样会继续被Consumer重复处理。所以这里要注意，如果消费者一直不对消息进行应答，那么消息就会不断的发起重试，这就会不断的消耗系统资源，最终造成服务宕机。

但是也要注意，如果autoAck设置成了true，那么在回调函数中就不能再手动进行ack。重复的ack会造成Consumer无法正常消费更多的消息。  
  

### step7 完成以后关闭连接，释放资源

```java
channel.close(); 
conection.clouse();
```

用完之后主动释放资源。如果不主动释放的话，大部分情况下，过一段时间RabbitMQ也会将这些资源释放掉，但是这就需要额外消耗系统资源。

RabbitMQ的客户端对于这些常用的方法，都提供了很多重载方法和扩展方法。例如在消费消息时， channel还有一个重载的方法:

```java
String basicConsume(String queue, DeliverCallback deliverCallback, CancelCallback cancelCallback, ConsumerShutdownSignalCallback shutdownSignalCallback) throws IOException;
```

这些callback实际上就是RabbitMQ在Consumer中保留的业务扩展点。这些拓展的方法，学习的时候可能没有太大的作用。但是，如果没有提前总结，等到真正开发的时候，肯定想不到这些扩展点。

小案例:

```java
public class CallbackConsumer {
    private static final String HOST_NAME="127.0.0.1";
    private static final int HOST_PORT=5672;
    private static final String QUEUE_NAME="test2";
    public static final String USER_NAME="admin";
    public static final String PASSWORD="admin";
    public static final String VIRTUAL_HOST="/mirror";

    public static void main(String[] args) throws Exception {
        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost(HOST_NAME);
        factory.setPort(HOST_PORT);
        factory.setUsername(USER_NAME);
        factory.setPassword(PASSWORD);
        factory.setVirtualHost(VIRTUAL_HOST);
        Connection connection = factory.newConnection();
        Channel channel = connection.createChannel();
        /**
         * 声明一个对列。几个参数依次为： 队列名，durable是否实例化；exclusive：是否独占；autoDelete：是否自动删除；arguments:参数
         * 这几个参数跟创建队列的页面是一致的。
         * 如果Broker上没有队列，那么就会自动创建队列。
         * 但是如果Broker上已经由了这个队列。那么队列的属性必须匹配，否则会报错。
         */
        channel.queueDeclare(QUEUE_NAME, true, false, false, null);

        channel.basicConsume(QUEUE_NAME, new DeliverCallback() {
                    @Override
                    public void handle(String consumerTag, Delivery message) throws IOException {
                        long deliveryTag = message.getEnvelope().getDeliveryTag();
                        System.out.println("received message consumerTag: " + consumerTag + "; message: " + new String(message.getBody())+";delverTag: "+deliveryTag);
                    }
                }
                , new CancelCallback() {
                    @Override
                    public void handle(String consumerTag) throws IOException {
                        System.out.println("canceled message consumerTag: " + consumerTag + "; ");
                    }
                }
                , new ConsumerShutdownSignalCallback() {
                    @Override
                    public void handleShutdownSignal(String consumerTag, ShutdownSignalException sig) {
                        System.out.println("consumer shutdown message consumerTag: " + consumerTag + "; Exception: " + sig);
                    }
                });
    }
}
```

然后往队列里多次发送消息。你能看到这样的结果：

```plain
received message consumerTag: amq.ctag-6d_w_WZWpu66H61kzuUfTw; message: message;deliveryTag: 1
received message consumerTag: amq.ctag-6d_w_WZWpu66H61kzuUfTw; message: message;deliveryTag: 2
received message consumerTag: amq.ctag-6d_w_WZWpu66H61kzuUfTw; message: message;deliveryTag: 3
received message consumerTag: amq.ctag-6d_w_WZWpu66H61kzuUfTw; message: message;deliveryTag: 4
```

这只是从DeliverCallback接口反应出来的结果，consumerTag代表的是与客户端的一个会话。而deliveryTag代表的是这个Channel处理的一条消息。这都是RabbitMQ服务端分配的一些内部参数。日后，如果你希望对Consumer处理的每一条消息增加溯源过功能时，把consumerTag+deliveryTag作为消息编号，保存下来，这就是一个不错的设计。

​  

# 3.RabbitMQ常用的消息场景

具体参见 [https://www.rabbitmq.com/getstarted.html](https://www.rabbitmq.com/getstarted.html) 。

从中可以看到，RabbitMQ官方提供了总共七种典型的使用场景，这其中，6 RPC部分是使用RabbitMQ来实现RPC远程调用，这个场景通常不需要使用MQ来实现.

这一部分是学习以及使用RabbitMQ的重中之重。日常开发过程中RabbitMQ能用到的场景基本都是从这几个场景进行扩展。这些消息模型在具体使用时，其实都是大同小异。主要是对Exchange进行深度使用，所以上手是非常容易的。理解业务场景是最为重要的。

![image.png](assets/RabbitMQ核心编程模型及场景使用-5.png)

  

## 3.1 hello world体验

![image.png](assets/RabbitMQ核心编程模型及场景使用-6.png)

最直接的方式，P端发送一个消息到一个指定的queue，中间不需要任何exchange规则。C端按queue方式进行消费。  
关键代码：(其实关键的区别也就是几个声明上的不同。)

生产者代码:

```java
    private static String QUE_NAME = "hello";

    public static void main(String[] args) throws Exception {
        Channel chanel = RabbitMqClientUtil.getChanel();
        // 创建队列
        chanel.queueDeclare(QUE_NAME, false, false, false, null);
        String message = "helloWorld";

        // 发送消息
        chanel.basicPublish("",QUE_NAME,null,message.getBytes());
        System.out.println("消息发送完毕");
    }
```

  

消费者代码:

```java
 private static String QUE_NAME = "hello";

    public static void main(String[] args) throws Exception {
        Channel chanel = RabbitMqClientUtil.getChanel();
        System.out.println("等待消息接收");

        DeliverCallback callback = (consumerTag, delivery) -> {
            String message = new String(delivery.getBody());
            System.out.println(message);
        };
        CancelCallback cancelCallback = (count) -> {
            System.out.println("消息中断");
        };

        // 接收消息
        chanel.basicConsume(QUE_NAME, true, callback, cancelCallback);
    }
```

## 3.2 Work queues 工作序列

![image.png](assets/RabbitMQ核心编程模型及场景使用-7.png)

工作任务模式，领导部署一个任务，由下面的一个员工来处理。

Producer消息发送给queue，多个Consumer同时往队列上消费消息。

**轮训发送消息**

生产者代码:

```java
  static String WORK_QUE = "workQue";

    public static void main(String[] args) throws Exception {
        // 创建消息
        Channel chanel = RabbitMqClientUtil.getChanel();

        /**
         * 生成一个队列
         * 1.队列名称
         * 2.队列里面的消息是否持久化 默认消息存储在内存中
         * 3.该队列是否只供一个消费者进行消费 是否进行共享 true 可以多个消费者消费
         * 4.是否自动删除 最后一个消费者端开连接以后 该队列是否自动删除 true 自动删除
         * 5.其他参数
         */
        chanel.queueDeclare(WORK_QUE, true, false, false, null);
        /**
         * 发送一个消息
         * 1.发送到那个交换机
         * 2.路由的 key 是哪个
         * 3.其他的参数信息
         * 4.发送消息的消息体
         * */
           Scanner scanner = new Scanner(System.in); 
    	while(scanner.hasNext()){
        String message = scanner.next();
        channel.basicPublish("", WORK_QUE, null, message.getBytes());
        System.out.println("发送消息完成:" + message);
    }
    }
```

  

消费者（启动2个线程消费）

```java
static String WORK_QUE = "workQue";

    public static void main(String[] args) throws Exception {
        Channel chanel = RabbitMqClientUtil.getChanel();

        System.out.println("等待消息接收");
        // 推送的消息如何进行消费的接口回调
        DeliverCallback callback = (test, test1) -> {
            System.out.println(test1.getBody());
            System.out.println("接收成功");
        };
        // 取消消费的一个回调接口 如在消费的时候队列被删除掉了
        CancelCallback cancelCallback = (test) -> {
            System.out.println("失败回调");
        };
        chanel.basicConsume(WORK_QUE,true, callback, cancelCallback);
    }

```

结果展示:

通过程序执行发现生产者总共发送 4 个消息，消费者 1 和消费者 2 分别分得两个消息，并且 是按照有序的一个接收一次消息

![image.png](assets/RabbitMQ核心编程模型及场景使用-8.png)

  

这个模式应该是最常用的模式，也是官网讨论比较详细的一种模式，所以官网上也对这种模式做了重点讲述。

-   首先。Consumer端的autoAck字段设置的是false,这表示consumer在接收到消息后不会自动反馈服务器已消费了message，而要改在对message处理完成了之后，再调用channel.basicAck来通知服务器已经消费了该message.这样即使Consumer在执行message过程中出问题了，也不会造成message被忽略，因为没有ack的message会被服务器重新进行投递。  
    但是，这其中也要注意一个很常见的BUG，就是如果所有的consumer都忘记调用basicAck()了，就会造成message被不停的分发，也就造成不断的消耗系统资源。这也就是 Poison Message(毒消息)
-   其次，官方特意提到的message的持久性。关键的message不能因为服务出现问题而被忽略。还要注意，官方特意提到，所有的queue是不能被多次定义的。如果一个queue在开始时被声明为durable，那在后面再次声明这个queue时，即使声明为 not durable，那这个queue的结果也还是durable的。

### 3.2.1 消息应答

> 消息应答方法
> 
> 消息确认 ：channel.basicAck()
> 
> 消息否定：channel.basicNack()
> 
> 消息拒绝：channel.basicReject()
> 
> Multiple 解释
> 
> 手动应答好处是可以进行批量应答减少网络堵
> 
> channel.basicAck(tage, Multiple(布尔类型)) true代表批量应答

默认消息采用的是自动应答，所以我们要想实现消息消费过程中不丢失，需要把自动应答改 为手动应答，消费者在上面代码的基础上增加下面画红色部分代码。 其他都不变

![image.png](assets/RabbitMQ核心编程模型及场景使用-9.png)

消费者1:

![image.png](assets/RabbitMQ核心编程模型及场景使用-10.png)

消费者2:

![image.png](assets/RabbitMQ核心编程模型及场景使用-11.png)

生产者

```java
 static String WORK_QUE = "workQue";

    public static void main(String[] args) throws Exception {
        // 创建消息
        Channel chanel = RabbitMqClientUtil.getChanel();

        /**
         * 生成一个队列
         * 1.队列名称
         * 2.队列里面的消息是否持久化 默认消息存储在内存中
         * 3.该队列是否只供一个消费者进行消费 是否进行共享 true 可以多个消费者消费
         * 4.是否自动删除 最后一个消费者端开连接以后 该队列是否自动删除 true 自动删除
         * 5.其他参数
         */
        chanel.queueDeclare(WORK_QUE, true, false, false, null);
        /**
         * 发送一个消息
         * 1.发送到那个交换机
         * 2.路由的 key 是哪个
         * 3.其他的参数信息
         * 4.发送消息的消息体
         * */
           Scanner scanner = new Scanner(System.in); 
    	while(scanner.hasNext()){
        String message = scanner.next();
        channel.basicPublish("", WORK_QUE, null, message.getBytes());
        System.out.println("发送消息完成:" + message);
    }
    }
```

效果展示：

![image.png](assets/RabbitMQ核心编程模型及场景使用-12.png)

在发送者发送消息 dd，发出消息之后的把 C2 消费者停掉，按理说该 C2 来处理该消息，但是 由于它处理时间较长，在还未处理完，也就是说 C2 还没有执行 ack 代码的时候，C2 被停掉了， 此时会看到消息被 C1 接收到了，说明消息 dd 被重新入队，然后分配给能处理消息的 C1 处理了

![image.png](assets/RabbitMQ核心编程模型及场景使用-13.png)![image.png](assets/RabbitMQ核心编程模型及场景使用-14.png)

![image.png](assets/RabbitMQ核心编程模型及场景使用-15.png)

### 3.2.2 不公平分发

是中间件最为关键的分发方式。这里，RabbitMQ默认是采用的fair dispatch，也叫round-robin模式，就是把消息轮询，在所有consumer中轮流发送。这种方式，没有考虑消息处理的复杂度以及consumer的处理能力。而他们改进后的方案，是consumer可以向服务器声明一个**prefetchCount**，我把他叫做预处理能力值。**channel.basicQos(prefetchCount)**;表示当前这个consumer可以同时处理几个message。这样服务器在进行消息发送前，会检查这个consumer当前正在处理中的message(message已经发送，但是未收到consumer的basicAck)有几个，如果超过了这个consumer节点的能力值，就不再往这个consumer发布。  
这种模式，官方也指出还是有问题的，消息有可能全部阻塞，所有consumer节点都超过了能力值，那消息就阻塞在服务器上，这时需要自己及时发现这个问题，采取措施，比如增加consumer节点或者其他策略  
Note about queue size If all the workers are busy, your queue can fill up. You will want to keep an eye on that, and maybe add more workers, or have some other strategy.

现在如果2个队列 A和B ，A发消息比较快,B比较慢。如果继续用论序将会浪费A处理消息的效率。所以为了避免这种情况 可以设置参数 **channel.basicQos(prefetchCount）**

![image.png](assets/RabbitMQ核心编程模型及场景使用-16.png)

意思就是我一次至多能处理几条消息,如果是在稳定生产环境下可以将该值进行调整来达到更好的效果

![image.png](assets/RabbitMQ核心编程模型及场景使用-17.png)

  

## 3.3 Publish/Subscribe 订阅 发布 机制

**type为fanout 的exchange：**

![image.png](assets/RabbitMQ核心编程模型及场景使用-18.png)

这个机制是对上面的一种补充。也就是把preducer与Consumer进行进一步的解耦。producer只负责发送消息，至于消息进入哪个queue，由exchange来分配。如上图，就是把producer发送的消息，交由exchange同时发送到两个queue里，然后由不同的Consumer去进行消费。  
producer:只负责往exchange里发消息，后面的事情不管。  
生产者:

```java
public class Producer {

    static String EXCHANGE = "exchange";

    public static void main(String[] args) throws Exception {
        // 创建消息
        Channel chanel = RabbitMqClientUtil.getChanel();

        chanel.exchangeDeclare(EXCHANGE,"fanout");

        String message = "7941414141";

        for (int i = 0; i < 10; i++) {
            chanel.basicPublish( EXCHANGE,"",null,  message.getBytes());
            System.out.println("消息发送成功");
            chanel.basicPublish( EXCHANGE,  "",null,"12313".getBytes());
        }
    }
}

```

消费者1:

```java
public class Consumer1 {
    static String EXCHANGE = "exchange";

    public static void main(String[] args) throws Exception {
        Channel chanel = RabbitMqClientUtil.getChanel();
        chanel.exchangeDeclare(EXCHANGE, "fanout");

        // 生成临时队列
        String queue = chanel.queueDeclare().getQueue();

        // 将交换机和队列绑定
        chanel.queueBind(queue, EXCHANGE, "");
        System.out.println("接收消息");

        DeliverCallback callback = (tag1, tag2) -> {
            System.out.println("接收的消息是:" + new String(tag2.getBody(), "UTF-8"));
            chanel.basicAck(tag2.getEnvelope().getDeliveryTag(), false);
        };

        CancelCallback cancelCallback = (tag) -> {
            System.out.println("消息取消回调:" + tag.getBytes());
        };
        chanel.basicConsume(queue, false, callback, cancelCallback);

    }
}

```

消费者2:

```java
public class Consumer2 {

    static String EXCHANGE = "exchange";

    public static void main(String[] args)throws Exception {
        Channel chanel = RabbitMqClientUtil.getChanel();

        // 声明交换机
        chanel.exchangeDeclare(EXCHANGE,"fanout");

        // 声明随机队列
        String queue = chanel.queueDeclare().getQueue();

        // 绑定关系
        chanel.queueBind(queue, EXCHANGE, "");

        System.out.println("接收消息");

        DeliverCallback callback = (tag,tag1)->{
            System.out.println("接收消息是:" + new String(tag1.getBody(),"UTF-8"));
        };

        CancelCallback cancelCallback = (tag3)->{
            System.out.println("消息取消回调");
        };

        chanel.basicConsume(queue,true,callback,cancelCallback);
    }

}

```

## 3.4 Routing 基于内容的路由

**type为”direct” 的exchange**

![image.png](assets/RabbitMQ核心编程模型及场景使用-19.png)

这种模式一看图就清晰了。 在上一章 exchange 往所有队列发送消息的基础上，增加一个路由配置，指定exchange如何将不同类别的消息分发到不同的queue上

生产者:

```java
public class Producer {

    static String EXCHANGE = "direct";

    public static void main(String[] args) throws Exception {

        Channel chanel = RabbitMqClientUtil.getChanel();

        chanel.exchangeDeclare(EXCHANGE, BuiltinExchangeType.DIRECT);

        //创建多个 bindingKey
        Map<String, String> bindingKeyMap = new HashMap<>(10);
        bindingKeyMap.put("info", "普通 info 信息");
        bindingKeyMap.put("warning", "警告 warning 信息");
        bindingKeyMap.put("error", "错误 error 信息");

        for (Map.Entry<String, String> map : bindingKeyMap.entrySet()) {
            String key = map.getKey();
            String value = map.getValue();
            chanel.basicPublish(EXCHANGE,key,null,value.getBytes("UTF-8"));
        }

    }
}
```

  

消费者1:

```java

/**
 * @author Sole
 * @date 2023-08-18 21:18
 * @description 订阅队列消费者
 */
public class Consumer1 {

    static String EXCHANGE = "direct";

    public static void main(String[] args) throws Exception {

        Channel chanel = RabbitMqClientUtil.getChanel();

        chanel.exchangeDeclare(EXCHANGE, BuiltinExchangeType.DIRECT);

        String queue = chanel.queueDeclare().getQueue();

        chanel.queueBind(queue, EXCHANGE, "error");

        DeliverCallback callback = (tag1, tag2) -> {
            System.out.println("接收的消息是:" + new String(tag2.getBody(), "UTF-8"));
            chanel.basicAck(tag2.getEnvelope().getDeliveryTag(), false);
        };

        CancelCallback cancelCallback = (tag) -> {
            System.out.println("消息取消回调:" + tag.getBytes("UTF-8"));
        };

        chanel.basicConsume(queue, true, callback, cancelCallback);

    }
}

```

消费者2:

```java

/**
 * @author Sole
 * @date 2023-08-18 21:18
 * @description 订阅队列消费者
 */
public class Consumer2 {
    static String EXCHANGE = "direct";

    public static void main(String[] args) throws Exception {

        Channel chanel = RabbitMqClientUtil.getChanel();

        chanel.exchangeDeclare(EXCHANGE, BuiltinExchangeType.DIRECT);

        String queue = chanel.queueDeclare().getQueue();

        chanel.queueBind(queue, EXCHANGE, "info");
        chanel.queueBind(queue, EXCHANGE, "warm");

        DeliverCallback callback = (tag1, tag2) -> {
            System.out.println("接收的消息是:" + new String(tag2.getBody(), "UTF-8"));
            chanel.basicAck(tag2.getEnvelope().getDeliveryTag(), false);
        };

        CancelCallback cancelCallback = (tag) -> {
            System.out.println("消息取消回调:" + tag.getBytes());
        };

        chanel.basicConsume(queue, true, callback, cancelCallback);

    }
}

```

**routingKey的多重绑定**

![image.png](assets/RabbitMQ核心编程模型及场景使用-20.png)

这种**它表现的就和 fanout 有点类似了**，就跟广播差不多

​  

## 3.5 Topics 基于话题的路由

**type为"topic" 的exchange**

![image.png](assets/RabbitMQ核心编程模型及场景使用-21.png)

这个模式也就在上一个模式的基础上，对routingKey进行了模糊匹配  
单词之间用,隔开，\* 代表一个具体的单词。# 代表0个或多个单词。

上图是一个队列绑定关系图，我们来看看他们之间数据接收情况是怎么样的

> quick.orange.rabbit 被队列 Q1Q2 接收到
> 
> lazy.orange.elephant 被队列 Q1Q2 接收到
> 
> quick.orange.fox 被队列 Q1 接收到
> 
> lazy.brown.fox Q2接收
> 
> lazy.pink.rabbit 只会接收一次
> 
> quick.brown.fox 无绑定会被丢弃
> 
> quick.orange.male.rabbit 四个单词不会绑定被丢弃
> 
> lazy.orange.male.rabbit 四个单词匹配Q2

如果队列是以下情况要注意

**当一个队列绑定的是 # 那么这个队列将接收所有数据类似 fannout**

**如果绑定没有 #和\*出现 那么绑定的类型就是 direct**

**生产者：**

```java
public class EmitLogTopic {
    private static final String EXCHANGE_NAME = "topic_logs";

    public static void main(String[] argv) throws Exception {
        try (Channel channel = RabbitMqClientUtil.getChanel()) {
            channel.exchangeDeclare(EXCHANGE_NAME, "topic");
            /**
             Q1-- > 绑定的是
             中间带 orange 带 3 个单词的字符串( *.orange. *)
             Q2-- > 绑定的是
             最后一个单词是 rabbit 的 3 个单词( *.*.rabbit)第一个单词是 lazy 的多个单词(lazy.#)
             **/
            Map<String, String> bindingKeyMap = new HashMap<>();
            bindingKeyMap.put("quick.orange.rabbit", "被队列 Q1Q2 接收到");
            bindingKeyMap.put("lazy.orange.elephant", "被队列 Q1Q2 接收到");
            bindingKeyMap.put("quick.orange.fox", "被队列 Q1 接收到");
            bindingKeyMap.put("lazy.brown.fox", "被队列 Q2 接收到");

            bindingKeyMap.put("lazy.pink.rabbit", "虽然满足两个绑定但只被队列 Q2 接收一次");
            bindingKeyMap.put("quick.brown.fox", "不匹配任何绑定不会被任何队列接收到会被丢弃");
            bindingKeyMap.put("quick.orange.male.rabbit", "是四个单词不匹配任何绑定会被丢弃");
            bindingKeyMap.put("lazy.orange.male.rabbit", "是四个单词但匹配 Q2");
            for (Map.Entry<String, String> bindingKeyEntry : bindingKeyMap.entrySet()) {
                String bindingKey = bindingKeyEntry.getKey();
                String message = bindingKeyEntry.getValue();
                channel.basicPublish(EXCHANGE_NAME, bindingKey, null,
                        message.getBytes("UTF-8"));
                System.out.println("生产者发出消息" + message);
            }
        }
    }
}      
```

消费者1：

```java

public class ReceiveLogsTopic01 {
    private static final String EXCHANGE_NAME = "topic_logs";

    public static void main(String[] argv) throws Exception {
        Channel channel = RabbitMqClientUtil.getChanel();
        channel.exchangeDeclare(EXCHANGE_NAME, "topic");
        //声明 Q1 队列与绑定关系
        String queueName = "Q1";
        channel.queueDeclare(queueName, false, false, false, null);
        channel.queueBind(queueName, EXCHANGE_NAME, "*.orange.*");
        System.out.println("等待接收消息.....");
        DeliverCallback deliverCallback = (consumerTag, delivery) -> {
            String message = new String(delivery.getBody(), "UTF-8");
            System.out.println(" 接 收 队 列 :" + queueName + " 绑 定 键:" + delivery.getEnvelope().getRoutingKey() + ",消息:" + message);
        };
        channel.basicConsume(queueName, true, deliverCallback, consumerTag -> {
        });
    }
}
```

消费者2:

```java

public class ReceiveLogsTopic02 {
    private static final String EXCHANGE_NAME = "topic_logs";

    public static void main(String[] argv) throws Exception {
        Channel channel = RabbitMqClientUtil.getChanel();
        channel.exchangeDeclare(EXCHANGE_NAME, "topic"); //声明 Q2 队列与绑定关系
        String queueName = "Q2";
        channel.queueDeclare(queueName, false, false, false, null);
        channel.queueBind(queueName, EXCHANGE_NAME, "*.*.rabbit");
        channel.queueBind(queueName, EXCHANGE_NAME, "lazy.#");
        System.out.println("等待接收消息.....");
        DeliverCallback deliverCallback = (consumerTag, delivery) -> {
            String message = new String(delivery.getBody(), "UTF-8");
            System.out.println(" 接 收 队 列 :" + queueName + " 绑 定 键:" + delivery.getEnvelope().getRoutingKey() + ",消息:" + message);
        };
        channel.basicConsume(queueName, true, deliverCallback, consumerTag -> {
        });
    }
}
```

## 3.6 Publisher Confirms 发送者消息确认

RabbitMQ的消息可靠性是非常高的，但是他以往的机制都是保证消息发送到了MQ之后，可以推送到消费者消费，不会丢失消息。但是发送者发送消息是否成功是没有保证的。我们可以回顾下，发送者发送消息的基础API：Producer.basicPublish方法是没有返回值的，也就是说，一次发送消息是否成功，应用是不知道的，这在业务上就容易造成消息丢失。而这个模块就是通过给发送者提供一些确认机制，来保证这个消息发送的过程是成功的。

发送者确认模式默认是不开启的，所以如果需要开启发送者确认模式，需要手动在channel中进行声明。

```java
channel.confirmSelect();
```

​**1、发布单条消息**

即发布一条消息就确认一条消息。核心代码：

```java
for (int i = 0; i < MESSAGE_COUNT; i++) {
    String body = String.valueOf(i);
    channel.basicPublish("", queue, null, body.getBytes());
    channel.waitForConfirmsOrDie(5_000);
}
```

![image.png](assets/RabbitMQ核心编程模型及场景使用-22.png)

channel.waitForConfirmsOrDie(5\_000);这个方法就会在channel端等待RabbitMQ给出一个响应，用来表明这个消息已经正确发送到了RabbitMQ服务端。但是要注意，这个方法会同步阻塞channel，在等待确认期间，channel将不能再继续发送消息，也就是说会明显降低集群的发送速度即吞吐量。

官方说明了，其实channel底层是异步工作的，会将channel阻塞住，然后异步等待服务端发送一个确认消息，才解除阻塞。但是我们在使用时，可以把他当作一个同步工具来看待。

然后如果到了超时时间，还没有收到服务端的确认机制，那就会抛出异常。然后通常处理这个异常的方式是记录错误日志或者尝试重发消息，但是尝试重发时一定要注意不要使程序陷入死循环。

​**2、发送批量消息**

之前单条确认的机制会对系统的吞吐量造成很大的影响，所以稍微中和一点的方式就是发送一批消息后，再一起确认。

核心代码：

```java
 int batchSize = 100;
            int outstandingMessageCount = 0;
            long start = System.nanoTime();
            for (int i = 0; i < MESSAGE_COUNT; i++) {
                String body = String.valueOf(i);
                ch.basicPublish("", queue, null, body.getBytes());
                outstandingMessageCount++;

                if (outstandingMessageCount == batchSize) {
                    ch.waitForConfirmsOrDie(5_000);
                    outstandingMessageCount = 0;
                }
            }
            if (outstandingMessageCount > 0) {
                ch.waitForConfirmsOrDie(5_000);
            }
```

![image.png](assets/RabbitMQ核心编程模型及场景使用-23.png)

  

**3、异步确认消息**

实现的方式也比较简单，Producer在channel中注册监听器来对消息进行确认。核心代码就是一个：

```plain
channel.addConfirmListener(ConfirmCallback var1, ConfirmCallback var2);
```

按说监听只要注册一个就可以了，那为什么这里要注册两个呢？成功一个，失败一个

然后关于这个ConfirmCallback，这是个监听器接口，里面只有一个方法： void handle(long sequenceNumber, boolean multiple) throws IOException; 这方法中的两个参数，

-   sequenceNumer：这个是一个唯一的序列号，代表一个唯一的消息。在RabbitMQ中，他的消息体只是一个二进制数组，默认消息是没有序列号的。那么在回调的时候，Producer怎么知道是哪一条消息成功或者失败呢？RabbitMQ提供了一个方法int sequenceNumber = channel.getNextPublishSeqNo();来生成一个全局递增的序列号，这个序列号将会分配给新发送的那一条消息。然后应用程序需要自己来将这个序列号与消息对应起来。没错！是的！需要客户端自己去做对应！
-   multiple：这个是一个Boolean型的参数。如果是false，就表示这一次只确认了当前一条消息。如果是true，就表示RabbitMQ这一次确认了一批消息，在sequenceNumber之前的所有消息都已经确认完成了。

生产者

```java

/**
 * @author Sole
 * @date 2023-08-18 22l:56
 * @description 异步消息确认
 */
public class test {

    public static void publishMessageAsync() throws Exception {
        int MESSAGE_COUNT = 1000;
        try (Channel channel = RabbitMqClientUtil.getChanel();) {
            String queueName = UUID.randomUUID().toString();
            // 开启发布确认
            channel.confirmSelect();
            /**
             * 线程安全有序的一个哈希表，适用于高并发的情况 * 1.轻松的将序号与消息进行关联
             * 2.轻松批量删除条目 只要给到序列号
             * 3.支持并发访问
             */
            ConcurrentSkipListMap<Long, String> outstandingConfirms = new ConcurrentSkipListMap<>();
            /**
             * 确认收到消息的一个回调
             * 1.消息序列号
             * 2.true 可以确认小于等于当前序列号的消息 * 
             * false确认当前序列号消息
             */
            ConfirmCallback ackCallback = (sequenceNumber, multiple) -> {
                if (multiple) {
                    // 返回的是小于等于当前序列号的未确认消息 是一个map
                    ConcurrentNavigableMap<Long, String> confirmed = outstandingConfirms.headMap(sequenceNumber, true);
                    // 清除该部分未确认消息
                    confirmed.clear();
                } else {
                    //只清除当前序列号的消息
                    outstandingConfirms.remove(sequenceNumber);
                }
            };
            ConfirmCallback nackCallback = (sequenceNumber, multiple) -> {
                String message = outstandingConfirms.get(sequenceNumber);
                System.out.println("发布的消息" + message + "未被确认，序列号" + sequenceNumber);
            };
            /**
             * 添加一个异步确认的监听器
             * 1.确认收到消息的回调
             * 2.未收到消息的回调
             */
            channel.addConfirmListener(ackCallback, null);
            long begin = System.currentTimeMillis();
            for (int i = 0; i < MESSAGE_COUNT; i++) {
                String message = "消息" + i;
                /**
                 * channel.getNextPublishSeqNo()获取下一个消息的序列号
                 * 通过序列号与消息体进行一个关联
                 * 全部都是未确认的消息体
                 */
                outstandingConfirms.put(channel.getNextPublishSeqNo(), message);
                channel.basicPublish("", queueName, null, message.getBytes());
            }
            long end = System.currentTimeMillis();
            System.out.println("发布" + MESSAGE_COUNT + "个异步确认消息,耗时" 
                               + (end - begin) + "ms");
        }
    }
}

```

**4、三种确认机制的区别**

这三种确认机制都能够提升Producer发送消息的安全性。通常情况下，第三种异步确认机制的性能是最好的。

实际上，在**3.11** 版本中，Publisher不光可以确认消息是否到了Exchange，还可以确认消息是否从Exchange成功路由到了Queue。在Channel中可以添加一个ReturnListener。这个ReturnListener就会监控到这一部分发送成功了，但是无法被Consumer消费到的消息。

那接下来，更进一步，这部分消息要如何处理呢？还记得在Web控制台声明Exchange交换机的时候，还可以添加一个属性吗？是的。当前版本在Exchange交换机中可以添加一个属性**alternate-exchange**。这个属性可以指向另一个Exchange。其作用，就是将这些无法正常路由的消息转到另外的Exchange进行兜底处理。

​  

# 4.SpringBoot集成RabbitMQ

SpringBoot官方就集成了RabbitMQ，所以RabbitMQ与SpringBoot的集成是非常简单的。不过，SpringBoot集成RabbitMQ的方式是按照Spring的一套统一的MQ模型创建的，因此SpringBoot集成插件中对于生产者、消息、消费者等重要的对象模型，与RabbitMQ原生的各个组件有对应关系，但是并不完全相同。这一点需要在后续试验过程中加深理解。

## 1：引入依赖

SpringBoot官方集成了RabbitMQ，只需要快速引入依赖包即可使用。RabbitMQ与SpringBoot集成的核心maven依赖就下面一个。

```plain
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

要特别注意下版本。不同版本下的配置方式会有变化。

然后所有的基础运行环境都在application.properties中进行配置。所有配置以spring.rabbitmq开头。通常按照示例进行一些基础的必要配置就可以跑了。

## 2： 配置关键参数

基础的运行环境参数以及生产者的一些默认属性配置都集中到了application.properties配置文件中。所有配置项都以spring.rabbitmq开头。

![image.png](assets/RabbitMQ核心编程模型及场景使用-24.png)

如果需要更详细的配置资料，那就需要去官方的github仓库上去查了。github地址： [https://github.com/spring-projects/spring-amqp](https://github.com/spring-projects/spring-amqp) 。

## 3： 声明Exchange，Queue和Binding

所有的exchange, queue, binding的配置，都需要以对象的方式声明。默认情况下，这些业务对象一经声明，应用就会自动到RabbitMQ上常见对应的业务对象。但是也是可以配置成绑定已有业务对象的。​

详细的属性声明，同样参见github仓库。

## 4：使用RabbitmqTemplate对象发送消息

生产者的所有属性都已经在application.properties配置文件中进行配置。项目启动时，就会在Spring容器中初始化一个RabbitmqTemplate对象，然后所有的发送消息操作都通过这个对象来进行。

## 5：使用@RabbitListener注解声明消费者

消费者都是通过@RabbitListener注解来声明。在@RabbitMQListener注解中包含了非常多对Queue进行定制的属性，大部分的属性都是有默认值的。例如ackMode默认是null，就表示自动应答。在日常开发过程中，通常都会简化业务模型，让消费者只要绑定队列消费即可。

使用SpringBoot框架集成RabbitMQ后，开发过程可以得到很大的简化，所以使用过程并不难，对照一下示例就能很快上手。但是，需要理解一下的是，SpringBoot集成后的RabbitMQ中的很多概念，虽然都能跟原生API对应上，但是这些模型中间都是做了转换的，比如Message，就不是原生RabbitMQ中的消息了。使用SpringBoot框架，尤其需要加深对RabbitMQ原生API的理解，这样才能以不变应万变，深入理解各种看起来简单，但是其实坑很多的各种对象声明方式。