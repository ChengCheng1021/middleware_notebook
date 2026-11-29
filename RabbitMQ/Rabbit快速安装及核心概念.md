# 1.MQ介绍

## 1.1 什么是MQ,为什么要使用它

什么是消息队列  
  
消息队列是一种在应用程序之间传递消息的技术。它提供了一种异步通信模式，允许应用程序在不同的时间处理消息。  
消息队列通常用于解耦应用程序，以便它们可以独立地扩展和修改。在消息队列中，消息发送者将消息发送到队列中，然后消息接收者从队列中接收消息。  
这种模式允许消息接收者按照自己的节奏处理消息，而不必等待消息发送者处理完消息。常见的消息队列包括RabbitMQ、Kafka和ActiveMQ等。

MQ：MessageQueue，消息队列。这东西分两个部分来理解：队列，是一种FIFO 先进先出的数据结构。消息：在不同应用程序之间传递的数据。**将消息以队列的形式存储起来，并且在不同的应用程序之间进行传递，这就成了MessageQueue**。而MQ的作用，从刚才ChatGPT的介绍中就能够抽象出三个关键字：异步、解耦、削峰。但是这什么意思呢？跟开发有什么关系？我们从一个简单的SpringBoot应用开始说起。

首先搭建一个普通的Maven项目，在pom.xml中引入SpringBoot的依赖：

```java
 <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>2.4.5</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
    </dependencies>
```

然后，添加一个监听器类

```java
public class MyApplicationListener implements ApplicationListener<ApplicationEvent> {
    @Override
    public void onApplicationEvent(ApplicationEvent applicationEvent) {
        System.out.println("=====> MyApplicationListener: "+applicationEvent);
    }
}
```

接下来，添加一个SpringBoot启动类。在启动类中加入自己的这个监听器。

```java
@SpringBootApplication
public class AppDemo implements CommandLineRunner {
    public static void main(String[] args) {
        SpringApplication application = new SpringApplication(AppDemo.class);
        application.addListeners(new MyApplicationListener());
        application.run(args);
    }

    @Resource
    private ApplicationContext applicationContext;
    @Override
    public void run(String... args) throws Exception {
        applicationContext.publishEvent(new ApplicationEvent("myEvent"){
        });
    }
}

```

可以看到这样的结果：

![image.png](assets/Rabbit快速安装及核心概念-1.png)

扩展问题：MyApplicationListener使用@Component注解加入Spring容器和这样手动添加监听有什么区别？

从这个例子中可以看到，在run方法中，我们使用applicationContext发布了一个myEvent事件，然后通过自定义的监听器MyApplicationListener，就监听了到这个myEvent事件。这个过程中，applicationContext担任了发布消息的功能，称为消息生产者Producer，而MyApplicationListener担任了消费处理这个消息的功能，称为消息消费者Consumer。Producer和Consumer他们的运行状况互不干涉，没有Consumer，Producer一样正常运行，反过来也一样。也就是说，推送Producer和Consumer正常工作的，只有发布的这些事件。这种方式就称为事件驱动。

从这个简单的例子中你可以看到，SpringBoot内部就是集成了事件驱动机制的。SpringBoot会将自己应用过程中发生的每一个重要的运行步骤都通过事件发送出来。你会发现这些事件对于监控一个SpringBoot应用挺有用的。如果我想要另外搭建一个监控系统，也像MyApplicationListener一样监听SpringBoot的这些事件，应该要怎么做呢？

直接监听肯定是不行的，因为SpringBoot中的这些事件只在应用内部有效。因此，需要独立出一个中间服务，这样才可以去统一接收SpringBoot应用的这些事件。

![image.png](assets/Rabbit快速安装及核心概念-2.png)

这时这个神秘的中间服务要保证这些系统可以正常工作，应该要有哪些特性呢？

1、SpringBoot应用和监控服务应该是**解耦**的。不管有没有监控服务，SpringBoot应用都要是可以正常运行的。同时，不管监控服务是用什么语言开发的，同样不应该影响SpringBoot应用的正常运行。更进一步，不管监控服务要部署多少个，同样也不应该影响SpringBoot应用的正常运行。反过来，从监控服务看SpringBoot应用也应该是一样的。这就需要这个中间服务可以提供不同语言的客户端，通过不同客户端让消息生产者和消息消费者之间彻底解耦。

2、SpringBoot应用和监控服务之间处理消息应该是**异步**的。基于解耦的关系，SpringBoot应用并不需要知道监控服务有没有运行。所以他并不需要将消息直接发送到监控服务，也不需要保证消息一定会被监控服务处理。他只要将消息发到中间服务就可以了。而监控服务可以在SpringBoot应用发布了时间之后，随时去接收处理这些消息。

3、这个中间服务需要可以协调双方的事件处理速度，产生**削峰填谷**的效果。监控服务一般都是希望每五分钟接收到SpringBoot发布过来的消息，然后进行一次统计，但是SpringBoot应用发布的事件频率却是不确定的。如果SpringBoot应用在五分钟内产生了海量的消息，就有可能让监控服务内存撑爆，处理不过来。而监控服务如果加大内存，SpringBoot应用又有可能在五分钟内根本没有消息，监控服务的内存就白加了。监控服务的内存配大配小都不合适。这时候，就需要这个中间服务能够这些消息暂存起来，让监控服务可以按照自己的能力慢慢处理问题。这就是中间服务的削峰填谷的作用。

而MQ也就是为了这样的场景创建的中间服务。MQ中间件在很多业务场景中都扮演着很重要的角色。例如下图是一个典型的秒杀场景业务图

![image.png](assets/Rabbit快速安装及核心概念-3.png)

在这其中，对于后端最重要的优化就是使用MQ。在典型的秒杀场景，瞬间产生的大量下单请求很容易让后端的下单服务崩溃。这时，就可以让下单系统将订单消息发送到MQ中间暂存起来，而后端的下单服务就可以从MQ中获取数据，按照自己的处理能力，慢慢进行下单。另外，下单是一个比较复杂的业务，需要通知支付系统、库存系统、物流系统、营销系统等大量的下游系统。下单系统光一个个通知这些系统，就会需要很长时间。这时，就可以将下单完成的消息发送到MQ，然后下游的各种系统可以从MQ中获取下单完成的消息，进行异步处理。这样也能极大提高下单系统的性能。

# 2.MQ的缺点

这时候你可能在想，SpringBoot已经提供了本地的事件驱动支持。 那么我是不是给SpringBoot应用加上一些web接口，基于这些web接口不就可以将本地的这些系统事件以及自己产生的这些事件往外部应用推送，那这不就成了一个MQ服务了吗？单其实上面列出了MQ的的很多优点。 但是在具体使用MQ时，也会带来很多的缺点：

-   系统可用性降低

系统引入的外部依赖增多，系统的稳定性就会变差。一旦MQ宕机，对业务会产生影响。这就需要考虑如何保证MQ的高可用。

-   系统复杂度提高

引入MQ后系统的复杂度会大大提高。以前服务之间可以进行同步的服务调用，引入MQ后，会变为异步调用，数据的链路就会变得更复杂。并且还会带来其他一些问题。比如：消息如何高效存储、如何定期维护、如何监控、如何溯源等等。如何保证消费不会丢失？不会被重复调用？怎么保证消息的顺序性等问题。

-   消息安全性问题

引入MQ后，消息需要在MQ中存储起来。这时就会带来很多网络造成的数据安全问题。比如如何快速保存海量消息？如何保证消息不丢失？不被重复处理？怎么保证消息的顺序性？如何保证消息事务完整等问题。

所以MQ的应用场景虽然比较简单，但是随着深度分析业务场景，也会随之产生非常多的问题。甚至为此指定的业务标准都出现过好几套，比如JMX，AMQP等。因此，这才需要构建出RabbitMQ等这些中间件，来完整的处理MQ遇到的这些问题。

# 3.主流MQ特点比较

所以MQ通常用起来比较简单，但是实现上是非常复杂的。基本上MQ代表了业界高可用、高并发、高可扩展三高架构的所有设计精髓。在MQ长期发展过程中，诞生了很多MQ产品，但是有很多MQ产品都已经逐渐被淘汰了。比如早期的ZeroMQ,ActiveMQ等。目前最常用的MQ产品包括Kafka、RabbitMQ和RocketMQ。我们对这三个产品做下简单的比较，重点需要理解他们的适用场景。

![image.png](assets/Rabbit快速安装及核心概念-4.png)

这里的优缺点并不是绝对的，因为每个产品都在不管演进。比如Kafka现在基本可以做到数据不丢失。RabbitMQ的Stream队列就是模拟Kafka的实现机制，消息吞吐量也提升了非常多。另外也还有很多新的MQ产品体现了更强大的竞争力，比如Pulsar。

  

# 4.关于RabbitMQ

RabbitMQ的历史可以追溯到2006年，是一个非常老牌的MQ产品，使用非常广泛。同时期的很多MQ产品都已经逐渐被业界淘汰了，比如2003年诞生的ActiveMQ，2012年诞生的ZeroMQ，但是RabbitMQ却依然稳稳占据一席之地，足可见他的经典。官网地址 [https://www.rabbitmq.com/](https://www.rabbitmq.com/) 。

  
![image.png](assets/Rabbit快速安装及核心概念-5.png)

![image.png](assets/Rabbit快速安装及核心概念-6.png)

Asynchronous Message(异步消息)、Developer Experience(开发体验)、Distributed Deployment(分布式部署)、Enterprise & Cloud Ready(企业云部署)、Tools & Plugins(工具和插件)、Management & Monitoring(管理和监控)六大部分

  

## 4.1 RabbitMQ安装

RabbitMQ版本，通常与他的大的功能是有关系的。3.8.x版本主要是围绕Quorum Queue功能，而3.9.x版本主要是围绕Streams功能。后面的3.10.x版本和3.11.x版本，没有太多新功能，主要是对Quorum Queue和Stream功能做一些修复以及增强，另外，开始增加了一些功能插件，比如OAuth2，MQTT。我们这次就选择目前最新的3.11.10版本。

RabbitMQ是基于Erlang语言开发，所以安装前需要安装Erlang语言环境。需要注意下的是RabbitMQ与ErLang是有版本对应关系的。3.11.10版本的RabbitMQ只支持25.0以上到25.2版本的Erlang。这里要注意一下，如果使用CentOS搭建RabbitMQ服务，Erlang25.0~25.2这几个版本建议的CentOS版本要升级到CentOS8或者CentOS9。

  
本机适用CentOS7进行装。⚠️注意**CentOS7系统最多下载****RabbitMQ 3.8版本后续版本必须为CentOS8以上。**

RabbitMQ服务安装的方式很多，现在企业级服务多偏向于使用Docker安装。Duchub上已经上传了当前版本的RabbitMQ镜像。用以下docker指令可以安装。

```shell
docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3.11-management
```

进入MQ官网

**下载地址**：[https://www.rabbitmq.com/download.html](https://www.rabbitmq.com/download.html)

![image.png](assets/Rabbit快速安装及核心概念-7.png)

选择3.8版本下载后会得到 .rpm文件

​  

![image.png](assets/Rabbit快速安装及核心概念-8.png)

**下载Erlang**

> RabbitMQ是采用 Erlang语言开发的，所以系统环境必须提供 Erlang环境，需要是安装 Erlang
> Erlang和RabbitMQ版本对照：[https://www.rabbitmq.com/which-erlang.html](https://www.rabbitmq.com/which-erlang.html)
> 
> ![image.png](assets/Rabbit快速安装及核心概念-9.png)

下载erlang-23.2.7-2.el7.x86\_64.rpm

其中的el7表示Red Hat 7.x，即CentOS 7.x

![image.png](assets/Rabbit快速安装及核心概念-10.png)  
接下来就是上传到linux服务器了

首先创建好目录

```shell
mkdir /usr/local/rabbitMQ
```

将下载好的两个文件上传到刚创建的目录中,解压安装erlang

```shell
# 解压
rpm -Uvh erlang-23.2.7-2.el7.x86_64.rpm

# 安装
yum install -y erlang
```

![image.png](assets/Rabbit快速安装及核心概念-11.png)

完成后查看版本号

```shell
erl -v
```

![image.png](assets/Rabbit快速安装及核心概念-12.png)

**安装RabbitMQ**

在RabiitMQ安装过程中需要依赖socat插件，首先安装该插件

```shell
yum install -y socat
```

然后解压安装RabbitMQ的安装包

```shell
# 解压
rpm -Uvh rabbitmq-server-3.8.14-1.el7.noarch.rpm

# 安装
yum install -y rabbitmq-server

```

启动服务

```shell
# 启动rabbitmq
systemctl start rabbitmq-server

# 查看rabbitmq状态
systemctl status rabbitmq-server
```

显示active则表示服务安装并启动成功

![image.png](assets/Rabbit快速安装及核心概念-13.png)

其他命令：

```shell
# 设置rabbitmq服务开机自启动
systemctl enable rabbitmq-server

# 关闭rabbitmq服务
systemctl stop rabbitmq-server

# 重启rabbitmq服务
systemctl restart rabbitmq-server

```

安装Web管理界面

默认情况下，rabbitmq没有安装web端的客户端软件，需要安装才可以生效

```shell
# 打开RabbitMQWeb管理界面插件
rabbitmq-plugins enable rabbitmq_management
```

![image.png](assets/Rabbit快速安装及核心概念-14.png)

打开浏览器访问器地址 web端口为 **15672,服务端口为 5672 防火墙端口记得开放或者关闭**

![image.png](assets/Rabbit快速安装及核心概念-15.png)

rabbitmq有一个默认的账号密码guest，但该情况仅限于本机localhost进行访问，所以需要添加一个远程登录的用户

**添加远程用户**

```shell
# 添加用户
rabbitmqctl add_user 用户名 密码

# 设置用户角色,分配操作权限
rabbitmqctl set_user_tags 用户名 角色

# 为用户添加资源权限(授予访问虚拟机根节点的所有权限)
rabbitmqctl set_permissions -p / 用户名 ".*" ".*" ".*"
```

**角色有四种**：

-   administrator：可以登录控制台、查看所有信息、并对rabbitmq进行管理
-   monToring：监控者；登录控制台，查看所有信息
-   policymaker：策略制定者；登录控制台指定策略
-   managment：普通管理员；登录控制

创建admin账号

```shell
[root@worker1 ~]# rabbitmqctl add_user admin admin
Adding user "admin" ...
Done. Don't forget to grant the user permissions to some virtual hosts! See 'rabbitmqctl help set_permissions' to learn more.
[root@worker1 ~]# rabbitmqctl set_permissions -p / admin "." "." ".*"
Setting permissions for user "admin" in vhost "/" ...
[root@worker1 ~]# rabbitmqctl set_user_tags admin administrator
Setting tags for user "admin" to [administrator] ...
```

其他指令：

```shell
# 修改密码
rabbitmqctl change_ password 用户名 新密码

# 删除用户
rabbitmqctl delete_user 用户名

# 查看用户清单
rabbitmqctl list_users
```

​  

​  

创建完成后，访问服务器公网ip:15672进行登录，然后便可进入到后台

![image.png](assets/Rabbit快速安装及核心概念-16.png)

登录控制台后上方就能看到RabbitMQ的主要功能。其中Overview是概述，主要展示RabbitMQ服务的一些整体运行情况。后面Conections、Channels、Exchanges和Queues就是RabbitMQ的核心功能。最后的Admin则是一些管理功能。

![image.png](assets/Rabbit快速安装及核心概念-17.png)

实际上RabbitMQ几乎所有的后台管理指令，都可以在管理页面上进行操作。

接下来可以尝试创建一个Veirtual Hosts虚拟机。

![image.png](assets/Rabbit快速安装及核心概念-18.png)

这里就创建了一个名为/mirror的虚拟机，并配置了admin用户拥有访问的权限。在RabbitMQ中，不同虚拟机之间的资源是完全隔离的。不考虑资源分配的情况下，每个虚拟机就可以当成一个独立的RabbitMQ服务来使用。

​  

## 4.2 理解Exchange和Queue

  
Exchange和Queue是RabbitMQ中用来传递消息的核心组件。我们可以简单体验一下。

1、在Queues菜单，创建一个经典队列

![image.png](assets/Rabbit快速安装及核心概念-19.png)

创建完成后，选择这个test1队列，就可以在页面上直接发送消息以及消费消息了。

![image.png](assets/Rabbit快速安装及核心概念-20.png)

从这里可以看到，RabbitMQ中的消息都是通过Queue队列传递的，这个Queue其实就是一个典型的FIFO的队列数据结构。而Exchange交换机则是用来辅助进行消息分发的。Exchange与Queue之间会建立一种绑定关系，通过绑定关系，Exchange交换机里发送的消息就可以分发到不同的Queue上。

在整体使用过程中你会发现，对于队列，有Classic、Quorum类型，其中，Classic和Quorum两种类型，使用上几乎是没有什么区别的。并且每种不同类型的队列可选的参数也有很多不同。这种区别也会带到后面的使用过程中。

队列Queue即可以发消息，也可以收消息，那旁边的Exchange交换机是干什么的呢？其实他也是用来辅助发送消息的。

进入Exchanges菜单，可以看到针对每个虚拟机，RabbitMQ都预先创建了多个Exchange交换机。

![image.png](assets/Rabbit快速安装及核心概念-21.png)  
这里我们选择amq.direct交换机，进入交换机详情页，选择Binding，并将test1队列绑定到这个交换机上。

![image.png](assets/Rabbit快速安装及核心概念-22.png)

绑定完成后，可以在Exchange详情页以及Queue详情页都看到绑定的结果。

![image.png](assets/Rabbit快速安装及核心概念-23.png)

接下来就可以在Exchange的详情页里发送消息。然后在test1这个queue里就能消费到这条消息。

![image.png](assets/Rabbit快速安装及核心概念-24.png)

Exchange交换机既然可以绑定一个队列，当然也可以绑定更多的队列。而Exchange的作用，就是将发送到Exchange的消息转发到绑定的队列上。在具体使用时，通常只有消息生产者需要与Exchange打交道。而消费者，则并不需要与Exchange打交道，只要从Queue中消费消息就可以了。

另外，Exchange并不只是简单的将消息全部转发给Queue，在实际使用中，Exchange与Queue之间可以建立不同类型的绑定关系，然后通过一些不同的策略，选择将消息转发到哪些Queue上。这时候，Messaage上几个没有用上的参数，像Routing Key ,Headers，Properties这些参数就能派上用场了。

在这个过程中，我们都是通过页面操作完成的消息发送与接收。在实际应用时，其实就是通过RabbitMQ提供的客户端API来完成这些功能。但是整个执行的过程，其实跟页面操作是相同的。

## 4.3 理解Connection和Channel

这两个概念实际上是跟客户端应用的对应关系。一个Connection可以理解为一个客户端应用。而一个应用可以创建多个Channel，用来与RabbitMQ进行交互。

我们可以来搭建一个客户端应用了解一下。

1、创建一个Maven项目，在pom.xml中引入RabbitMQ客户端的依赖：

```plain
    <dependency>
            <groupId>com.rabbitmq</groupId>
            <artifactId>amqp-client</artifactId>
            <version>5.9.0</version>
        </dependency>
```

2、然后就可以创建一个消费者实例，尝试从RabbitMQ上的test1这个队列上拉取消息。

```shell
public class FirstConsumer {
    private static final String HOST_NAME="192.168.**.*";
    private static final int HOST_PORT=5672;
    private static final String QUEUE_NAME="test2";
    public static final String USER_NAME="admin";
    public static final String PASSWORD="admin";
    public static final String VIRTUAL_HOST="/mirror";

    public static void main(String[] args) throws Exception{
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
        //每个worker同时最多只处理一个消息
        channel.basicQos(1);
        //回调函数，处理接收到的消息
        Consumer myconsumer = new DefaultConsumer(channel) {
            @Override
            public void handleDelivery(String consumerTag, Envelope envelope,
                                       AMQP.BasicProperties properties, byte[] body)
                    throws IOException {
                System.out.println("========================");
                String routingKey = envelope.getRoutingKey();
                System.out.println("routingKey >"+routingKey);
                String contentType = properties.getContentType();
                System.out.println("contentType >"+contentType);
                long deliveryTag = envelope.getDeliveryTag();
                System.out.println("deliveryTag >"+deliveryTag);
                System.out.println("content:"+new String(body,"UTF-8"));
                // (process the message components here ...)
                channel.basicAck(deliveryTag, false);
            }
        };
        //从test1队列接收消息
        channel.basicConsume(QUEUE_NAME, myconsumer);
    }
```

执行这个应用程序后，就会在RabbitMQ上新创建一个test2的队列(如果你之前没有创建过的话)，并且启动一个消费者，处理test2队列上的消息。这时，我们可以从管理平台页面上往test2队列发送一条消息，这个消费者程序就会及时消费消息。

  
![image.png](assets/Rabbit快速安装及核心概念-25.png)

然后在管理平台的Connections和Channels里就能看到这个消费者程序与RabbitMQ建立的一个Connection连接与一个Channel通道。

![image.png](assets/Rabbit快速安装及核心概念-26.png)

这里可以看到Connection就是与客户端的一个连接。只要连接还通着，他的状态就是running。而Channel是RabbitMQ与客户端进行数据交互的一个通道，没有数据交互时，状态就是idle闲置。有数据交互时，就会变成running。在他们后面，都会展示出数据交互的状态。

另外，从这个简单示例中可以看到，Channel是从Connection中创建出来的，这也意味着，一个Connection中可以创建出多个Channel。从这些Connection和Channel中可以很方面的了解到RabbitMQ当前的服务运行状态。

# 5.RabbitMQ中的核心概念总结

通过这些操作，我们就可以了解到RabbitMQ的消息流转模型。

![image.png](assets/Rabbit快速安装及核心概念-27.png)

这里包含了很多RabbitMQ的重要概念：

**1、服务主机Broker**

一个搭建RabbitMQ Server的服务器称为Broker。这个并不是RabbitMQ特有的概念，但是却是几乎所有MQ产品通用的一个概念。未来如果需要搭建集群，就需要通过这些Broker来构建。

**2、虚拟主机 virtual host**

RabbitMQ出于服务器复用的想法，可以在一个RabbitMQ集群中划分出多个虚拟主机，每一个虚拟主机都有全套的基础服务组件，可以针对每个虚拟主机进行权限以及数据分配。不同虚拟主机之间是完全隔离的，如果不考虑资源分配的情况，一个虚拟主机就可以当成一个独立的RabbitMQ服务使用。

**2、连接 Connection**

客户端与RabbitMQ进行交互，首先就需要建立一个TPC连接，这个连接就是Connection。既然是通道，那就需要尽量注意在停止使用时要关闭，释放资源。

**3、信道 Channel**

一旦客户端与RabbitMQ建立了连接，就会分配一个AMQP信道 Channel。每个信道都会被分配一个唯一的ID。也可以理解为是客户端与RabbitMQ实际进行数据交互的通道，我们后续的大多数的数据操作都是在信道 Channel 这个层面展开的。

RabbitMQ为了减少性能开销，也会在一个Connection中建立多个Channel，这样便于客户端进行多线程连接，这些连接会复用同一个Connection的TCP通道，所以在实际业务中，对于Connection和Channel的分配也需要根据实际情况进行考量。

**4、交换机 Exchange**

这是RabbitMQ中进行数据路由的重要组件。消息发送到RabbitMQ中后，会首先进入一个交换机，然后由交换机负责将数据转发到不同的队列中。RabbitMQ中有多种不同类型的交换机来支持不同的路由策略。从Web管理界面就能看到，在每个虚拟主机中，RabbitMQ都会默认创建几个不同类型的交换机来。

![image.png](assets/Rabbit快速安装及核心概念-28.png)

交换机多用来与生产者打交道。生产者发送的消息通过Exchange交换机分配到各个不同的Queue队列上，而对于消息消费者来说，通常只需要关注自己感兴趣的队列就可以了。

**5、队列 Queue**

Queue是实际保存数据的最小单位。Queue不需要Exchange也可以独立工作，只不过通常在业务场景中，会增加Exchange实现更复杂的消息分配策略。Queue结构天生就具有FIFO的顺序，消息最终都会被分发到不同的Queue当中，然后才被消费者进行消费处理。这也是最近RabbitMQ功能变动最大的地方。最为常用的是经典队列Classic。RabbitMQ 3.8.X版本添加了Quorum队列，3.9.X又添加了Stream队列。