# [How to Subscribe a Kafka Consumer to Multiple Topics] (https://examples.javacodegeeks.com/how-to-subscribe-a-kafka-consumer-to-multiple-topics/?utm_source=newsletter&utm_medium=email&utm_term=2026-11-24&utm_campaign=JCG+Weekly+Get+AI+SEO+For+Dummies+Strategic+Analytics+for+FREE+News+Updates+Fresh+Tutorials+Code+Snippets)

*Java Code Geeks*

[Apache Kafka](https://kafka.apache.org/quickstart) is a leading distributed streaming platform that enables the building of real-time data pipelines and streaming applications. One of Kafka’s core components is its consumer API, which allows applications to subscribe to and process streams of records in real time. Handling data from multiple topics concurrently is a common requirement in many Kafka-based systems. This article will guide us through the process of subscribing a Kafka consumer to multiple topics.

## 1\. Setting Up Kafka

There are several ways to run Apache Kafka. This article uses the manual installation. Docker also provides a convenient option for local development. Here’s how to get started:

### 1.1 Setting Up Kafka Manually

Download [Apache Kafka](https://kafka.apache.org/downloads) from the official website and extract the downloaded archive. Next, we must start Zookeeper and Kafka servers manually using the command line.

#### 1.1.1 Start the ZooKeeper Service

Kafka depends on Zookeeper for coordination, so we must start Zookeeper first. Navigate into the extracted Kafka directive and enter the following command:

| 1 | `bin``/zookeeper-server-start``.sh config``/zookeeper``.properties` |
|-----|-----------------------------------------------------------|

This command starts the Zookeeper server (default port is 2181).

#### 1.1.2 Start Kafka Server

Once Zookeeper is running, we can start the Kafka server (default port is 9092). Open a new terminal window and execute the following command:

| 1 | `bin``/kafka-server-start``.sh config``/server``.properties` |
|-----|----------------------------------------------------|

This creates a basic Kafka environment running and ready to use.

## 2\. Subscribing to Multiple Topics Using Kafka Consumer API

The `pom.xml` below are dependencies for the Kafka client library and our JSON library (Jackson in this example).

**pom.xml:**

| 1<br>2<br>3<br>4<br>5<br>6<br>7 | `<``dependencies``>`<br>`<``dependency``>`<br>`<``groupId``>org.apache.kafka</``groupId``>`<br>`<``artifactId``>kafka-clients</``artifactId``>`<br>`<``version``>3.6.1</``version``>`<br>`</``dependency``>`<br>`</``dependencies``>` |
|---------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

### 2.1 Initialize Kafka Consumer

First, we need to initialize a Kafka consumer instance. This involves configuring properties such as `bootstrap servers`, `group ID`, `key` and `value` deserializers, etc. Here’s a Java example using the `KafkaConsumer` class from the Kafka client library:

| 1<br>2<br>3<br>4<br>5<br>6<br>7 | `Properties props =` `new` `Properties();`<br>`props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, BOOTSTRAP_SERVERS);`<br>`props.put(ConsumerConfig.GROUP_ID_CONFIG,` `"test-group"``);`<br>`props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.``class``.getName());`<br>`props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.``class``.getName());`<br>`KafkaConsumer<String, String> consumer =` `new` `KafkaConsumer<>(props);` |
|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

### 2.2 Subscribe to Topics

Once the consumer is initialized, we can subscribe it to one or more topics using the `subscribe()` method:

| 1 | `consumer.subscribe(Arrays.asList(``"transactions"``,` `"financial-events"``));` |
|-----|-------------------------------------------------------------------------|

### 2.3 Poll for Records

The consumer needs to poll Kafka for new records continuously. This is done using the `poll()` method in a loop like this:

| 1<br>2<br>3<br>4<br>5<br>6<br>7<br>8 | `while` `(``true``) {`<br>`ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(``100``));`<br>`for` `(ConsumerRecord<String, String> record : records) {`<br>`String message = record.value();`<br>`System.out.printf(``"Received message: key = %s, value = %s, topic = %s%n"``,`<br>`record.key(), message, record.topic());`<br>`}`<br>`}` |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

The code snippet below is a full Java class with a `main` method to test the Kafka consumer configuration and publish one message on each of the topics. This class also utilize the Kafka producer library to send messages to the Kafka topics.

| 01<br>02<br>03<br>04<br>05<br>06<br>07<br>08<br>09<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>37<br>38<br>39<br>40<br>41<br>42<br>43<br>44<br>45<br>46<br>47<br>48<br>49<br>50<br>51<br>52<br>53<br>54<br>55<br>56<br>57<br>58<br>59<br>60<br>61<br>62<br>63<br>64<br>65<br>66<br>67<br>68<br>69<br>70<br>71<br>72<br>73 | `import` `org.apache.kafka.clients.consumer.ConsumerConfig;`<br>`import` `org.apache.kafka.clients.consumer.KafkaConsumer;`<br>`import` `org.apache.kafka.clients.consumer.ConsumerRecord;`<br>`import` `org.apache.kafka.clients.consumer.ConsumerRecords;`<br>`import` `org.apache.kafka.clients.producer.KafkaProducer;`<br>`import` `org.apache.kafka.clients.producer.ProducerConfig;`<br>`import` `org.apache.kafka.clients.producer.ProducerRecord;`<br>`import` `java.time.Duration;`<br>`import` `java.util.Arrays;`<br>`import` `java.util.Properties;`<br>`import` `java.util.concurrent.ExecutionException;`<br>`import` `org.apache.kafka.common.serialization.StringDeserializer;`<br>`import` `org.apache.kafka.common.serialization.StringSerializer;`<br>`public` `class` `KafkaConsumerExample {`<br>`private` `static` `final` `String BOOTSTRAP_SERVERS =` `"localhost:9092"``;`<br>`public` `static` `void` `main(String[] args)`  `throws` `ExecutionException, InterruptedException {`<br>`testKafkaConsumer();`<br>`}`<br>`private` `static` `void` `testKafkaConsumer() {`<br>`Properties props =` `new` `Properties();`<br>`props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, BOOTSTRAP_SERVERS);`<br>`props.put(ConsumerConfig.GROUP_ID_CONFIG,` `"test-group"``);`<br>`props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.``class``.getName());`<br>`props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.``class``.getName());`<br>`KafkaConsumer<String, String> consumer =` `new` `KafkaConsumer<>(props);`<br>`consumer.subscribe(Arrays.asList(``"transactions"``,` `"financial-events"``));`<br>`Properties producerProps =` `new` `Properties();`<br>`producerProps.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, BOOTSTRAP_SERVERS);`<br>`producerProps.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.``class``.getName());`<br>`producerProps.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.``class``.getName());`<br>`KafkaProducer<String, String> producer =` `new` `KafkaProducer<>(producerProps);`<br>`sendMessage(producer,` `"transactions"``,` `"100"``);`<br>`sendMessage(producer,` `"financial-events"``,` `"200"``);`<br>`try` `{`<br>`while` `(``true``) {`<br>`ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(``100``));`<br>`for` `(ConsumerRecord<String, String> record : records) {`<br>`String message = record.value();`<br>`System.out.printf(``"Received message: key = %s, value = %s, topic = %s%n"``,`<br>`record.key(), message, record.topic());`<br>`}`<br>`}`<br>`}` `finally` `{`<br>`consumer.close();`<br>`producer.close();`<br>`}`<br>`}`<br>`private` `static` `void` `sendMessage(KafkaProducer<String, String> producer, String topic, String message) {`<br>`producer.send(``new` `ProducerRecord<>(topic, message));`<br>`System.out.printf(``"Published message '%s' to topic '%s'%n"``, message, topic);`<br>`}`<br>`}` |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

Output is:

[![Fig 1.0 Output - subscribe consumers to multiple topics using Kafka Consumer API](https://examples.javacodegeeks.com/wp-content/uploads/2024/04/consumerapiapachekafka.png)](https://examples.javacodegeeks.com/wp-content/uploads/2024/04/consumerapiapachekafka.png)

Fig 1.0 Output – subscribe consumers to multiple topics using Kafka Consumer API

## 3\. Subscribing to Multiple Topics Using Spring Kafka

Using Spring Kafka simplifies the process of working with Kafka consumers in Spring-based applications. Below are the steps to subscribe to multiple topics using Spring Kafka:

**Dependencies in pom.xml**

| 01<br>02<br>03<br>04<br>05<br>06<br>07<br>08<br>09<br>10<br>11<br>12<br>13<br>14 | `<dependencies>`<br>`<dependency>`<br>`<groupId>org.springframework.boot<``/groupId``>`<br>`<artifactId>spring-boot-starter-web<``/artifactId``>`<br>`<``/dependency``>`<br>`<dependency>`<br>`<groupId>org.springframework.kafka<``/groupId``>`<br>`<artifactId>spring-kafka<``/artifactId``>`<br>`<``/dependency``>`<br>`<dependency>`<br>`<groupId>com.fasterxml.jackson.core<``/groupId``>`<br>`<artifactId>jackson-databind<``/artifactId``>`<br>`<``/dependency``>`<br>`<``/dependencies``>` |
|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

### 3.1 Create a Model Class

Let’s define a model class `Transaction` to represent these messages. Each instance of this class will correspond to a message in a Kafka topic.

**Transaction** **class**:

| 01<br>02<br>03<br>04<br>05<br>06<br>07<br>08<br>09<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>37<br>38<br>39<br>40<br>41<br>42 | `public` `class` `Transaction {`<br>`private` `String id;`<br>`private` `String type;`<br>`private` `double` `amount;`<br>`public` `Transaction(String id, String type,` `double` `amount) {`<br>`this``.id = id;`<br>`this``.type = type;`<br>`this``.amount = amount;`<br>`}`<br>`public` `String getId() {`<br>`return` `id;`<br>`}`<br>`public` `void` `setId(String id) {`<br>`this``.id = id;`<br>`}`<br>`public` `String getType() {`<br>`return` `type;`<br>`}`<br>`public` `void` `setType(String type) {`<br>`this``.type = type;`<br>`}`<br>`public` `double` `getAmount() {`<br>`return` `amount;`<br>`}`<br>`public` `void` `setAmount(``double` `amount) {`<br>`this``.amount = amount;`<br>`}`<br>`@Override`<br>`public` `String toString() {`<br>`return` `"Transaction{"` `+` `"id="` `+ id +` `", type="` `+ type +` `", amount="` `+ amount +` `'}'``;`<br>`}`<br>`}` |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

**application.properties configuration**

| 01<br>02<br>03<br>04<br>05<br>06<br>07<br>08<br>09<br>10 | `spring.kafka.consumer.bootstrap-servers: localhost:9092`<br>`spring.kafka.consumer.group-id: my-group`<br>`spring.kafka.consumer.auto-offset-reset: earliest`<br>`spring.kafka.consumer.key-deserializer: org.apache.kafka.common.serialization.StringDeserializer`<br>`spring.kafka.consumer.value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer`<br>`spring.kafka.consumer.properties.spring.json.trusted.packages=*`<br>`spring.kafka.producer.bootstrap-servers: localhost:9092`<br>`spring.kafka.producer.key-serializer: org.apache.kafka.common.serialization.StringSerializer`<br>`spring.kafka.producer.value-serializer: org.springframework.kafka.support.serializer.JsonSerializer` |
|----------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

This configuration sets up Kafka consumers and producers to communicate with a Kafka broker running on localhost, with specific **serialization** and **deserialization** settings for `keys` and `values`. It also sets up JSON deserialization for consumers and serialization for producers.

**For the Kafka Consumer:**

-   `spring.kafka.consumer.bootstrap-servers`: Specifies the Kafka server to connect to, in this case, it’s `localhost:9092`.
-   `spring.kafka.consumer.group-id`: Defines the consumer group ID, which is set to `my-group`.
-   `spring.kafka.consumer.value-deserializer`: Specifies the deserializer class for values, which is `org.springframework.kafka.support.serializer.JsonDeserializer`.
-   `spring.kafka.consumer.properties.spring.json.trusted.packages=*`: Configures trusted packages for the JSON deserializer.

**For the Kafka Producer:**

-   `spring.kafka.producer.bootstrap-servers`: Specifies the Kafka server to connect to, in this case, it’s `localhost:9092`.
-   `spring.kafka.producer.value-serializer`: Specifies the serializer class for values, which is `org.springframework.kafka.support.serializer.JsonSerializer`.

### 3.2 Configure Spring Kafka

| 01<br>02<br>03<br>04<br>05<br>06<br>07<br>08<br>09<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22<br>23<br>24<br>25<br>26<br>27<br>28<br>29<br>30<br>31<br>32<br>33<br>34<br>35<br>36<br>37<br>38<br>39<br>40<br>41<br>42 | `import` `org.apache.kafka.clients.consumer.ConsumerConfig;`<br>`import` `org.apache.kafka.common.serialization.StringDeserializer;`<br>`import` `org.springframework.beans.factory.annotation.Value;`<br>`import` `org.springframework.boot.SpringApplication;`<br>`import` `org.springframework.boot.autoconfigure.SpringBootApplication;`<br>`import` `org.springframework.context.annotation.Bean;`<br>`import` `org.springframework.kafka.config.ConcurrentKafkaListenerContainerFactory;`<br>`import` `org.springframework.kafka.core.ConsumerFactory;`<br>`import` `org.springframework.kafka.core.DefaultKafkaConsumerFactory;`<br>`import` `org.springframework.kafka.support.serializer.JsonDeserializer;`<br>`import` `java.util.Map;`<br>`import` `java.util.HashMap;`<br>`@SpringBootApplication`<br>`@EnableKafka`<br>`public` `class` `KafkaconfigApplication {`<br>`public` `static` `void` `main(String[] args) {`<br>`SpringApplication.run(KafkaconfigApplication.``class``, args);`<br>`}`<br>`@Value``(``"${spring.kafka.consumer.bootstrap-servers}"``)`<br>`private` `String bootstrapServers;`<br>`@Bean`<br>`public` `ConsumerFactory consumerFactory() {`<br>`Map props =` `new` `HashMap();`<br>`props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);`<br>`props.put(ConsumerConfig.GROUP_ID_CONFIG,` `"my-group"``);`<br>`props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.``class``);`<br>`props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.``class``);`<br>`return` `new` `DefaultKafkaConsumerFactory(props,` `new` `StringDeserializer(),` `new` `JsonDeserializer(Transaction.``class``));`<br>`}`<br>`@Bean`<br>`public` `ConcurrentKafkaListenerContainerFactory kafkaListenerContainerFactory() {`<br>`ConcurrentKafkaListenerContainerFactory factory =` `new` `ConcurrentKafkaListenerContainerFactory();`<br>`factory.setConsumerFactory(consumerFactory());`<br>`return` `factory;`<br>`}`<br>`}` |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

### 3.3 Create Kafka Consumer Listener

Here, we create a listener method in the application to consume messages from a Kafka topic.

| 01<br>02<br>03<br>04<br>05<br>06<br>07<br>08<br>09<br>10<br>11<br>12<br>13 | `@Service`<br>`public` `class` `KafkaConsumer {`<br>`@KafkaListener``(topics = {``"transaction"``,` `"financial-events"``}, groupId =` `"my-group"``)`<br>`public` `void` `listen(Transaction message,` `@Header``(KafkaHeaders.RECEIVED_TOPIC) String topic) {`<br>`System.out.printf(``"Received message: topic = %s, id = %s, type = %s, amount = %s%n"``, topic, message.getId(), message.getType(), message.getAmount());`<br>`log.info(``"Event on topic={}, payload={}"``, topic, message);`<br>`}`<br>`}` |
|----------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

-   **Annotated method** `@KafkaListener`: This annotation marks the method as a listener for Kafka messages.
-   **Specify Topic:** We use the `topics` attribute of the `@KafkaListener` annotation to specify the Kafka topic(s) from which the method should consume messages.

### 3.4 Create Kafka Producer

Here, our Kafka Producer (REST controller) receives HTTP POST requests to create transactions, constructs `Transaction` objects from the request parameters, and delegates the saving of transactions to the `ProducerService`, which then sends the transactions to Kafka topics using a `KafkaTemplate`.

| 01<br>02<br>03<br>04<br>05<br>06<br>07<br>08<br>09<br>10<br>11<br>12<br>13<br>14<br>15<br>16<br>17<br>18<br>19<br>20<br>21<br>22 | `@RestController`<br>`@RequestMapping``(``"/api"``)`<br>`public` `class` `KafkaProducer {`<br>`@Autowired`<br>`ProducerService producerService;`<br>`@PostMapping``(value =` `"/createTransaction"``)`<br>`public` `void` `sendMessageTopic(`<br>`@RequestParam``(``"id"``) String id,`<br>`@RequestParam``(``"type"``) String type,`<br>`@RequestParam``(``"amount"``) Double amount) {`<br>`Transaction message =` `new` `Transaction();`<br>`message.setId(id);`<br>`message.setType(type);`<br>`message.setAmount(amount);`<br>`this``.producerService.saveTransaction(message);`<br>`}`<br>`}` |
|----------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

**ProducerService.java class**

| 01<br>02<br>03<br>04<br>05<br>06<br>07<br>08<br>09<br>10<br>11<br>12<br>13 | `@Service`<br>`public` `class` `ProducerService {`<br>`@Autowired`<br>`private` `KafkaTemplate kafkaTemplate;`<br>`public` `void` `saveTransaction(Transaction message) {`<br>`System.out.println(``"Transaction created "` `+ message);`<br>`this``.kafkaTemplate.send(``"transaction"``, message);`<br>`this``.kafkaTemplate.send(``"financial-events"``, message);`<br>`}`<br>`}` |
|----------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

-   `@Autowired private KafkaTemplate<String, Object> kafkaTemplate`: Autowires an instance of `KafkaTemplate` to produce messages to Kafka topics.
-   `saveTransaction` method is responsible for saving a transaction. It receives a `Transaction` object and then sends it to two Kafka topics: `"transaction"` and `"financial-events"`, using the injected `KafkaTemplate`.

Let’s post a new message to the API endpoint `http://localhost:8080/api/createTransaction` using `curl` with the following command:

Output on a Terminal console log is:

[![](https://examples.javacodegeeks.com/wp-content/uploads/2024/04/springkafkaoutput.png)](https://examples.javacodegeeks.com/wp-content/uploads/2024/04/springkafkaoutput.png)

Fig 2.

## 4\. Subscribing to Multiple Topics Using Kafka CLI

Kafka also provides a command-line interface (CLI) for interacting with topics and consuming messages. We use the Kafka producer tool `kafka-console-producer.sh` to publish test messages by navigating to the Kafka installation directory and running the `kafka-console-producer.sh` script like this:

| 1<br>2 | `bin``/kafka-console-producer``.sh --bootstrap-server localhost:9092 --topic transactions`<br>`>{``"id"``:` `"txn-123"``,` `"type"``:` `"purchase"``,` `"amount"``: 100.50}` |
|--------|--------------------------------------------------------------------------------------------------------------------------------------------------|

This command starts the `kafka-console-producer.sh` tool to publish messages to the `transactions` topic. We can then type messages directly into the terminal window and press Enter to publish them.

### 4.1 Subscribe to Topics

Below is an example of subscribing to multiple topics using Kafka CLI:

| 1 | `bin/kafka-console-consumer.sh --bootstrap-server localhost:``9092` `--topic transactions,financial-events --from-beginning` |
|-----|-------------------------------------------------------------------------------------------------------------------------|

In this command:

-   `--bootstrap-server`: Specifies the Kafka broker(s) to connect to.
-   `--topic`: Specifies the name of the topic(s) to subscribe to, separated by commas.
-   `--from-beginning`: Starts consuming from the beginning of the topic(s).

## 5\. Conclusion

This article has explored different approaches for configuring a Kafka consumer to subscribe to multiple topics. Whether through the Kafka Consumer API, Spring Kafka, or Kafka CLI, these methods offer flexibility and scalability for efficiently managing Kafka topics in diverse applications.

## 6\. Download the Source Code

This was an example of How to Subscribe a Kafka Consumer to Multiple Topics.

[![Photo of Omozegie Aziegbe](https://examples.javacodegeeks.com/wp-content/uploads/2023/05/cropped-jcg_profile_pic-180x180.jpg)](https://examples.javacodegeeks.com/author/omozegie-aziegbe/)

### [Omozegie Aziegbe](https://examples.javacodegeeks.com/author/omozegie-aziegbe/)

Omos holds a Master degree in Information Engineering with Network Management from the Robert Gordon University, Aberdeen. Omos is currently a freelance web/application developer who is currently focused on developing Java enterprise applications with the Jakarta EE framework.

-   [Facebook](https://web.facebook.com/omos.aziegbe)
-   [X](https://twitter.com/OAziegbe)
-   [LinkedIn](https://www.linkedin.com/in/omosaziegbe/)

### Related Articles

[![](https://examples.javacodegeeks.com/wp-content/uploads/2012/12/spring-logo.jpg.webp)](https://examples.javacodegeeks.com/testing-json-in-spring-boot-with-mockmvc-and-jsonpath/)

### [Testing JSON in Spring Boot with MockMvc and JsonPath](https://examples.javacodegeeks.com/testing-json-in-spring-boot-with-mockmvc-and-jsonpath/)

December 10th, 2023

[![](https://examples.javacodegeeks.com/wp-content/uploads/2012/12/spring-logo.jpg.webp)](https://examples.javacodegeeks.com/securing-spring-boot-3-applications-using-ssl-bundles/)

### [Securing Spring Boot 3 applications using SSL Bundles](https://examples.javacodegeeks.com/securing-spring-boot-3-applications-using-ssl-bundles/)

January 26th, 2024

[![](https://examples.javacodegeeks.com/wp-content/uploads/2012/12/enterprise-java-logo.jpg.webp)](https://examples.javacodegeeks.com/java-development/enterprise-java/jpa-named-query-example/)

### [JPA Named Query Example](https://examples.javacodegeeks.com/java-development/enterprise-java/jpa-named-query-example/)

December 21st, 2015

[![](https://examples.javacodegeeks.com/wp-content/uploads/2012/12/spring-logo.jpg.webp)](https://examples.javacodegeeks.com/image-display-and-upload-with-thymeleaf-spring-mvc-and-mysql/)

### [Image Display and Upload with Thymeleaf, Spring MVC, and MySQL](https://examples.javacodegeeks.com/image-display-and-upload-with-thymeleaf-spring-mvc-and-mysql/)

January 19th, 2024

[![](https://examples.javacodegeeks.com/wp-content/uploads/2012/12/enterprise-java-logo.jpg.webp)](https://examples.javacodegeeks.com/rabbitmq-tutorial-for-beginners/)

### [RabbitMQ Tutorial for Beginners](https://examples.javacodegeeks.com/rabbitmq-tutorial-for-beginners/)

July 20th, 2020

[![](https://examples.javacodegeeks.com/wp-content/uploads/2012/12/spring-logo.jpg.webp)](https://examples.javacodegeeks.com/accessing-values-from-application-properties-in-spring-boot/)

### [Accessing Values from application.properties in Spring Boot](https://examples.javacodegeeks.com/accessing-values-from-application-properties-in-spring-boot/)

November 30th, 2023

[![](https://examples.javacodegeeks.com/wp-content/uploads/2012/12/spring-logo.jpg.webp)](https://examples.javacodegeeks.com/spring-boot-conditionalonproperty-example/)

### [Spring Boot @ConditionalOnProperty Example](https://examples.javacodegeeks.com/spring-boot-conditionalonproperty-example/)

February 19th, 2024

[![](https://examples.javacodegeeks.com/wp-content/uploads/2012/12/enterprise-java-logo.jpg.webp)](https://examples.javacodegeeks.com/swagger-core-tutorial/)

### [Swagger Core Tutorial](https://examples.javacodegeeks.com/swagger-core-tutorial/)

May 19th, 2021

Subscribe

Notify of

new follow-up commentsnew replies to my comments

![guest](https://secure.gravatar.com/avatar/fe4614ea7dd40d90c9d96dff2c8d6aa7479242ae422cdf61dc6473dfcebb266b?s=56&d=mm&r=g)

Label

  

[](about:blank)

{} \[+\]

 Name\*

 Email\*

 Website

 I agree to the [Terms](https://www.javacodegeeks.com/about/terms-of-use) and [Privacy Policy](https://www.javacodegeeks.com/about/privacy-policy)

The comment form collects your name, email and content to allow us keep track of the comments placed on the website. Please read and accept our website Terms and Privacy Policy to post a comment.

 

Δ

![guest](data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI1NiIgaGVpZ2h0PSI1NiIgdmlld0JveD0iMCAwIDU2IDU2Ij48cmVjdCB3aWR0aD0iMTAwJSIgaGVpZ2h0PSIxMDAlIiBmaWxsPSJ0cmFuc3BhcmVudCIvPjwvc3ZnPg==)

Label

{} \[+\]

 Name\*

 Email\*

 Website

 I agree to the [Terms](https://www.javacodegeeks.com/about/terms-of-use) and [Privacy Policy](https://www.javacodegeeks.com/about/privacy-policy)

The comment form collects your name, email and content to allow us keep track of the comments placed on the website. Please read and accept our website Terms and Privacy Policy to post a comment.

 

Δ

This site uses Akismet to reduce spam. [Learn how your comment data is processed.](https://akismet.com/privacy/)

0 Comments

Oldest

Newest Most Voted