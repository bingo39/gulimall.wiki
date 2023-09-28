消息队列
==

## 简介
消息队列（Message queue）是一种进程间通信或同一进程的不同线程间的通信方式，软件的伫列[^1]用来处理一系列的输入。通常是来自使用者。
消息队列提供了异步的通信协议，每一个贮列中的纪录包含详细说明的资料。

也就是说，每一个贮列中的纪录包含详细说明的资料

+ 消息服务有两个重要概念：

  --- 消息代理和目的地都是在消息队列中间件中的逻辑概念。

  + 消息代理（message broker）

  + 目的地（destination）

    消息队列主要有两种形式的目的地

    + 队列（queue）:点对点消息通信（point-to-point）
      + 消息发送者发送消息，消息代理将其放入一个队列中，消息接收者从队列中获取消息内容，消息读取后被移出队列【消息对应一个发送者和接受者，但可以有多个接收者，即接收者通过抢消息的形式，得到消息的接收者即为接受者。消息被移出队列】
    + 主题（topic）:发布（publish）/订阅（subscribe）消息通信
      + 发布者发送消息到主题，多个订阅者监听（订阅）这个主题，在消息到达队列的时候同时收到消息。即多个接受者。

+ 消息队列的通信协议：

  + JMS（Java Message Service）java消息服务

    -- 基于JVM消息代理的规范。ActiveMQ、HornetMQ是JMS实现的

  + AMQP（Advanced Message Queuing Protocol）高级消息队列协议

    -- 兼容JMS，RabbitMQ就是通过AMQP实现

+ 对比 JMS 和 AMQP 

  ||JVM|AMQP|
  |--|--|--|
  |定义|java api|网络线级协议|
  |跨语言|否|是|
  |跨平台（指的是.net之类的开放平台）|否|是|
  |Model|提供两种消息模型<br />① peer-2-peer 【点对点】<br />② pub/sub 【发布订阅】|提供五种消息模型<br />① direct exchange 【点对点】<br />② fanout exchange 【发布订阅】<br />③ topic exchange 【发布订阅】<br />④ headers exchange 【发布订阅】<br />⑤ system  exchange 【发布订阅】|
  |支持消息类型|多种消息类型：<br />TextMessage<br />MapMessage<br />BytesMessage<br />StreamMessge<br />ObjectMessage<br />Message（只有消息头和属性）|byte[]  流<br />当实际应用时，有复杂的消息，可以将消息序列化后发送|
  |综合评价|JMS定义了java api层面的标准；在java体系中，多个client均可以通过JMS进行交互，不需要应用修改代码，但是其对跨平台支持较差|AMQP定义了wire-level层的协议标准；天然具有跨平台、跨语言特性|

  

## 消息队列的使用场景
+ 异步处理请求
    + 假设`用户注册`需要发送`邮箱注册`和`短信验证`两个请求，正常请求模式是
    
      ```mermaid
      flowchart LR
      用户--> 注册信息写入数据库;
      注册信息写入数据库 -->注册邮件服务 & 验证码服务;
      ```
    
      问题：这样的请求方式需要经过数据库再进行业务操作，而数据库处理时间通常很长，这导致异步处理效率降低。
    
    + 加入消息队列：在`数据库`与业务操作之间加入了消息队列，业务服务只需要直接监听消息队列并向消息队列发送请求即可，无须再经过数据库的响应，提高效率。
    
    ```mermaid
    flowchart LR
    用户--> 注册信息写入数据库 --> 消息队列;
    验证码服务 & 注册邮件服务-->消息队列;
    ```

+ 应用解耦

  + 假设`订单系统` 和 `库存系统` 应用不解耦，而是接口调用（订单系统 -->库存系统），若`库存接口`升级，`订单系统`也要迁就着升级，很不方便。

    ```mermaid
    flowchart LR
    订单系统 --> |调用库存接口| 库存系统
    ```

    

  + 加入消息队列：两边系统不调用对方接口，不需要关心对方系统接口。只需要在业务发生时候，订阅方监听到并作出响应即可。（也即是，`订单系统`在用户下单后，写入信息给消息队列。库存系统`订阅消息队列信息，根据消息队列内容在系统中做业务操作即可。）

    ```mermaid
    flowchart LR
    订单系统 -->|写入|消息队列
    库存系统 --> |订阅|消息队列
    ```

+ 流量控制

  + 海量请求直接放入业务服务，会导致服务器宕机等事故。将请求写入消息队列，秒杀服务只需要根据规则，再去消息队列中获取“中奖”请求即可。【流量消峰】

  ```mermaid
  flowchart LR
  用户请求 -->|写入|消息队列
  秒杀业务处理 -->|根据规则读取秒杀请求|消息队列
  ```

  

> [^1]: 伫列:queue 是一种抽象资料型式。指的是先进先出（FIFO）的线性表

## Spring支持

（spring框架母公司：Pivotal也是RabbitMQ的母公司）

+ Spring-jms提供了对JMS的支持
+ Spring-rabbit提供了对AMQP的支持
+ 需要ConnectionFactory的实现来连接消息代理
+ 提供JmsTemplate、RabbitTemplate来发送消息
+ @JmsListener(JMS)、@RabbitListener(AMQP)注解在方法上监听消息代理发布消息
+ @EnableJms、@EnableRabbit开启支持

### SpringBoot自动配置

+ JmsAutoConfiguration
+ RabbitAutoConfiguration

> 市面上常用的MQ产品：
>
> ActiveMQ、RabbitMQ、RocketMQ、Kafka

### Springboot整合RabbitMQ

+ 引入 spring-boot-starter-amqp
+ application.yml配置
  + host、virtual-host、port等信息
+ 启动类注解开启：@EnableRabbit
+ 测试RabbitMQ
  + AmqpAdmin：管理组件
  + RabbitTemplate：消息发送处理组件

## RabbitMQ

**概念：**

+ Meessage 
  消息是由消息头和消息体组成。消息体是不透明的，而消息头则由一系列的可选属性性组成，这些属性包括**<font color=red>routing-key (路由键)、priority(相对于其他消息的优先权)、delivery-mode(指出该消息可能需要持久性存储) </font>**等。

+ Publisher 

  消息的生产者，也是一个向交换器发布消息的客户端应用程序。

+ Exchange 

  交换器，用来接收生产者发送的消息并且将这些消息路由给服务器中的队列。

  Exchange有4种类型：**<font color=red>direct(默认)，fanout，topic，和headers</font>**，不同类型的Exchange转发消息的策略有所区别

+ Queue

  消息队列，用来保存消息直到发送给消费者。它是消息的容器，也是消息的终点。一个消息可投入一个或多个队列。消息一直在队列里面，等待消费者连接到这个队列将其取走。

+ Binding

  绑定，用于消息队列和交换器之间的关联。一个绑定就是基于路由键将交换器和消息队列连接起来的路由规则，所以可以将交换器理解成一个由绑定构成的路由表。Exchange 和Queue的绑定可以是多对多的关系。

+ Connection

  网络连接。如TCP

+ ChannelD

  信道，多路复用连接中的一条独立的双向数据流通道。信道是建立在真实的TCP连接内的虚拟连接，AMQP 命令都是通过信道发出去的，不管是发布消息、订阅队列还是接收消息，这些动作都是通过信道完成。因为对于操作系统来说建立和销毁 TCP 都是非常昂贵的开销，所以引入了信道的概念，以复用一条 TCP 连接【即Connection上有多个Channel】。

+ Consumer

  消息的消费者，表示一个从消息队列中取得消息的客户端应用程序。

+ Virtual Host

  虚拟主机，表示一批交换器、消息队列和相关对象。虚拟主机是共享相同的身份认证和加密环境的独立服务器域。每个 vhost 本质上就是一个 mini 版的 RabbitMQ 服务器，拥有自己的队列、交换器、绑定和权限机制。vhost 是 AMQP 概念的基础，必须在连接时指定，RabbitMQ 默认的 vhost 是 / 。

+ Broker

  表示消息队列服务器实体

概念图：
![RabbitMQ概念](https://github.com/bingo39/gulimall/blob/supplement/%E7%AC%94%E8%AE%B0/image/MQ/%E5%88%86%E5%B8%83%E5%BC%8F-RabbitMQ%E6%A6%82%E5%BF%B5.drawio.png)

### RabbitMQ环境配置

#### docker安装RabbitMO

+ Ubuntu指令安装：

  ```shell
  docker run -d --name rabbitmq -p 5671:5671 -p 5672:5672 -p 4369:4369 -p
  25672:25672 -p 15671:15671 -p 15672:15672 rabbitmq:management
  ```

  解释：

  4369, 25672 (Erlang发现&集群端口)
  5672, 5671 (AMQP端口)
  15672 (web管理后台端口)
  61613, 61614 (STOMP协议端口)
  1883, 8883 (MQTT协议端口)

  [rabbitmq网络文档](https://www.rabbitmq.com/networking.html)

+ 设置rabbitmq随开机启动

  ` docker update rabbitmq --restart=always`

#### Exchange类型

Exchange分发消息时根据类型的不同分发策略有区别。有四种类型：

+ direct

  + 直接类型。需要routing key与queue完全一致。是点对点

+ fanout

  + 广播类型。每个发到fanout类型交换机的消息都会分到所有绑定（binding）的队列上，不关心routingkey是什么。

    ![rabbitmq-fanout](https://github.com/bingo39/gulimall/blob/supplement/%E7%AC%94%E8%AE%B0/image/MQ/rabbitmq-fanout.png)

+ topic

  + （主题）发布/订阅模式。topic交换机通过模式匹配分配消息的路由键属性，将路由键和某个模式进行匹配，此时队列需要绑定到一个模式上。

  + 模式：routing key 和 binding 的字符串切成单词，这些单词之间用点隔开。

    + 通配符：符号"#"和符号"*"，#匹配0个或多个单词，\*匹配一个单词。

    ![rabbitmq-topic](https://github.com/bingo39/gulimall/blob/supplement/%E7%AC%94%E8%AE%B0/image/MQ/rabbitmq-topic.png)

+ headers 

> headers 匹配 AMQP 消息的 header 而不是路由键，headers 交换器和 direct 交换器完全一致，但性能差很多，目前几乎用不到了

### 测试RabbitMQ

+ 创建交换机、队列、绑定

  ```java
   @Autowired
      private AmqpAdmin amqpAdmin;
  /**
   * 创建交换机
   */
  @Test
  public void createExchange(){
      //创建交换机
      DirectExchange directExchange = new DirectExchange("hello-java-exchange",true,false);
      amqpAdmin.declareExchange(directExchange);
      System.out.println(directExchange);
      log.info("Exchange[{}]创建成功","hello-java-exchange");
  }
  
  /**
   * 创建队列
   */
  @Test
  public void creatQueue(){
      // public Queue(String name, boolean durable, boolean exclusive, boolean autoDelete, Map<String, Object> arguments)
      Queue queue = new Queue("hello-java-queue",true,false,false);
      amqpAdmin.declareQueue(queue);
      log.info("queue[{}]创建成功","hello-java-queue");
  }
  
  /**
   * 创建绑定
   * 将exchange指定的交换机和destination目的地进行绑定，使用routingKey作为指定的路由键
   */
  @Test
  public void creatBinging(){
      //public Binding(String destination, Binding.DestinationType destinationType, String exchange, String routingKey, Map<String, Object> arguments)
      Binding binding = new Binding("hello-java-queue",Binding.DestinationType.QUEUE,"hello-java-exchange","hello.java",null);
      amqpAdmin.declareBinding(binding);
      log.info("binging[{}]创建成功","hello-java-binging");
  }
  ```

+ RabbitTemplate的使用

  测试发送实体类的消息

  因为通过序列化机制进行消息传输，需要修改实体类实现Serializable

  ```java
  /**
   * 设置消息收发
   */
  @Test
  public void sendMessageTest(){
      //1.发送消息【实体类--订单退货】
      OrderReturnReasonEntity orderReturnReasonEntity = new OrderReturnReasonEntity();
      orderReturnReasonEntity.setId(1L);
      orderReturnReasonEntity.setCreateTime(new Date());
      orderReturnReasonEntity.setName("测试消息发送&消息序列化");
          //发送消息，如果发送的消息是一个对象，就必须使用序列化机制，将对象写出去，对象必须实现serializable
      rabbitTemplate.convertAndSend("hello-java-exchange","hello.java",orderReturnReasonEntity);
      log.info("消息发送完成{}",orderReturnReasonEntity);
  }
  ```

<img src="https://github.com/bingo39/gulimall/blob/supplement/%E7%AC%94%E8%AE%B0/image/MQ/MQ%E5%8F%91%E9%80%81%E6%B6%88%E6%81%AF1.png" alt="MQ发送消息1" style="zoom:50%;" />



### RabbitMQ 源码分析

#### 修改序列化机制为JSON

+ `RabbitAutoConfiguration`类处理`RabbitTemple`的发送逻辑。

  ![消息转换器逻辑1](https://github.com/bingo39/gulimall/blob/supplement/%E7%AC%94%E8%AE%B0/image/MQ/%E6%B6%88%E6%81%AF%E8%BD%AC%E6%8D%A2%E5%99%A8%E9%80%BB%E8%BE%911.png)

  `RabbitAutoConfiguration`会在创建时候，获取所有的消息转换器并且注入到类中，如果消息转换器在bean容器中没有，则通过`RabbitTemplate`获取

+ `RabbitTemplate`

  ![消息转换器-rabbitTemplate](https://github.com/bingo39/gulimall/blob/supplement/%E7%AC%94%E8%AE%B0/image/MQ/%E6%B6%88%E6%81%AF%E8%BD%AC%E6%8D%A2%E5%99%A8-rabbitTemplate.png)

+ `SimpleMessageConverter`就是处理默认序列化机制

+ 想要将消息改为JSON序列化形式，可以在`MessageConverter`设置。官方已经提供了`jacksonMessageConverter`的转换方式，只需要在配置中设置提取即可

  ![MessageConverter结构组成](https://github.com/bingo39/gulimall/blob/supplement/%E7%AC%94%E8%AE%B0/image/MQ/MessageConverter%E7%BB%93%E6%9E%84%E7%BB%84%E6%88%90.png)

**<font color=red>总结：</font>**想要修改掉发送消息序列化的形式为json，只要在配置类中设置MessageConverter为JacksonMessageConverter形式即可

```java
import org.springframework.amqp.support.converter.Jackson2JsonMessageConverter;
import org.springframework.amqp.support.converter.MessageConverter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MyRabbitConfig {
    /**
     * 消息转换器
     * --RabbitTemplate发送消息需要的序列化机制
     * 将消息构造器转换为json形式放入容器中，RabbitAutoConfiguration创建时候就会得到该bean
     */
    @Bean
    public MessageConverter messageConverter(){
        return new Jackson2JsonMessageConverter();
    }
}
```

### RabittMQ消息确认机制-可靠抵达

<font color=red>消息确认机制概念图</font>

![RabbitMQ消息确认机制](https://github.com/bingo39/gulimall/blob/supplement/%E7%AC%94%E8%AE%B0/image/MQ/RabbitMQ%E6%B6%88%E6%81%AF%E7%A1%AE%E8%AE%A4%E6%9C%BA%E5%88%B6.png)

保证消息不丢失，可靠抵达，可以使用事务消息，性能下降250倍，为此引入确认机制

+ publisher confirmCallback 确认模式

  + 配置文件开启消息确认：`spring.rabbitmq.publisher-confirms=true`

  + 设置确认消息回调的ConfirmCallback

    ```java
    @PostConstruct      //MyRabbitConfig对象创建完成以后【即构造器调用以后】，执行这个方法
    public void initRabbitTemplate(){
    //设置消息确认回调
    rabbitTemplate.setConfirmCallback(new RabbitTemplate.ConfirmCallback(){
    
        /**
         *1.只要消息抵达brock,ack就会变为true
         * @param correlationData 当前消息的唯一关联数据（这个是消息的唯一id）
         * @param ack 消息是否成功收到
         * @param cause     失败的原因
         */
        @Override
        public void confirm(CorrelationData correlationData,boolean ack,String cause){
            System.out.println("confirm......"+correlationData+"ack..."+ack+"cause...."+cause);
        }
    });
    }
    ```

+ publisher returnCallback 未投递到queue 退回模式

  + ```properties
    ### 开启发送端消息抵达队列的确认
     spring.rabbitmq.publisher-returns = true
    ### 只要抵达队列，以异步发送优先回调这个returnConfirm
     spring.rabbitmq.template.mandatory = true
    ```

  + 设置发送端消息抵达队列的ConfirmCallback

    ```java
    @PostConstruct      //MyRabbitConfig对象创建完成以后【即构造器调用以后】，执行这个方法
    public void initRabbitTemplate(){
    //设置消息抵达队列的确认回调
    rabbitTemplate.setReturnCallback(new RabbitTemplate.ReturnCallback() {
        /**
         * 只要消息没有投递给指定的队列，就触发这个失败回调
         * @param message 投递失败的消息详细信息
         * @param replyCode 恢复的状态码
         * @param replyText 回复的文本内容
         * @param exchange 当时这个消息发给哪个交换机
         * @param routingKey 当时这个消息用哪个路由键
         */
        @Override
        public void returnedMessage(Message message, int replyCode, String replyText, String exchange, String routingKey) {
            System.out.println("fail message==>"+message+"replyCode==>"+replyCode+"replyText==>"+replyText+"exchange==>"+exchange+"routingKey==>"+routingKey);
        }
    });}
    ```

+ consumer ack机制

  + 消费者获取到消息，成功处理，可以回复ACK给Broker

    + basic.ack用于肯定确认；broker将移除此消息
    + basic.nack用于否定确认；可以指定broker是否丢弃此消息，可以批量
    + basic.reject用于否定确认；同上，但不能批量

    >① 默认，消息被消费者收到，就会从broker的queue中移除queue
    >② 无消费者，消息依然会被存储，直到消费者消费
    >
    >③ 消费者收到消息，默认会自动ack。但是如果无法确定此消息是否被处理完成，或者成功处理，可以开启ack模式
    >
    >--消息处理成功，akc()，接收下一个消息，此消息broker就会移除
    >
    >-- 消息处理失败，nack()/reject()，重新发送给其他人进行处理，或者容错处理后ack
    >
    >-- 消息一直没有调用akc/nack方法，broker认为此消息正在被处理，不会投递给别人。如果此时对应客户端断开，消息不会被broker移除，会投递给别人。
