# Kafka 환경 구축하기

* 윈도우 로컬에 Kafka를 설치하여 테스트하지 않고, Docker Desktop 환경에서 테스트를 진행하도록 하였습니다.
* 실무적인 환경과 비슷한 구성을 하기 위함과 윈도우 로컬 환경에서는 자원 사용에 대한 이슈가 있을 수 있기 때문에 Docker에서 진행하였습니다.

## Docker Kafka 설정

* Kafka를 사용하기 위해서는 zookeeper과 kafka 이미지가 필요합니다.
* KAFKA_CREATE_TOPICS : 파티션 10개와 한개의 복제본을 생성합니다.(자유롭게)
  - 병렬 처리가 늘어나게 되면 동시성 이슈도 쉽게 해결이 됩니다.
  - 대용량 트래픽이 발생 시 부하에 대한 처리가 분산 되기 때문에 특정 파티션에 부하가 집중되는 것을 막을 수 있습니다.
<pre>
<code>
  # kafka 설정 파일들
  zookeeper:
    image: wurstmeister/zookeeper:latest
    container_name: zookeeper
    restart: always
    ports:
      - "2181:2181"
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000

  kafka:
    image: wurstmeister/kafka:latest
    container_name: kafka
    restart: always
    ports:
      - "9092:9092"
    environment:
#      KAFKA_BROKER_ID : 1
      KAFKA_ADVERTISED_HOST_NAME: host.docker.internal
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://host.docker.internal:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_CREATE_TOPICS: "coupon_create:10:1"
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
    depends_on:
      - zookeeper
</code>
</pre> 

## Spring Boot Kafka 환경 설정
> 환경 세팅 기준 : Gradle



* **아파치 카프카 라이브러리 선언**
<pre>
<code>
 dependencies {
    //카프카 사용 설정
    implementation 'org.springframework.kafka:spring-kafka'
    
    ...
   }
</code>
</pre>



* **application.yml 설정**
<pre>
<code>
// 카프카 서버 호스트 설정
kafka:
bootstrap-servers: http://localhost:9092 //만약 도커인 경우 http://host.docker.internal:9092
</code>
</pre>



* **카프카 Config 설정**
<pre>
<code>
@Configuration
public class KafkaConfig {

    @Value("${spring.kafka.bootstrap-servers}")
    private String serverHost;

    /**
     * Kafka 프로듀서 설정
     * @return
     */
    public ProducerFactory<String,String> producerFactory() {
        Map<String,Object> configProds = new HashMap<>();
        configProds.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG,serverHost);
        configProds.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        configProds.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        return new DefaultKafkaProducerFactory<>(configProds);
    }

    @Bean
    public KafkaTemplate<String,String> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }

    /**
     * Kafka 컨슈머 설정
     * @return
     */
    public ConsumerFactory<String,String> consumerFactory() {
        Map<String,Object> configProps = new HashMap<>();
        configProps.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG,serverHost);
        //쿠폰에 대한 그룹이 생성
        configProps.put(ConsumerConfig.GROUP_ID_CONFIG,"couponGroup");
        configProps.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        configProps.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,StringDeserializer.class);

        return new DefaultKafkaConsumerFactory<>(configProps);
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String,String> kafkaListenerContainerFactory() {
        ConcurrentKafkaListenerContainerFactory<String,String> factory = new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory());
        return factory;
    }
}
</code>
</pre>


* **ProducerFacotry 설정된 코드에 대한 설명**
<pre>
<code>
configProds.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG,serverHost);
configProds.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
configProds.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
</code>
</pre>


**BOOTSTRAP_SERVERS_CONFIG** : 프로듀서에서 카프카로 데이터를 전달할떄 어느 호스트로 전달할지에 대한 정보 입니다.

**KEY_SERIALIZER_CLASS_CONFIG** : 프로듀서가 메세지 키를 직렬화하기 위한 설정입니다.

**VALUE_SERIALIZER_CLASS_CONFIG** : 프로듀서가 메세지 값을 직렬화하기 위한 설정입니다.

여기 `StringSerializer.class`로 지정함으로서 문자열에 대한 정보를 바이트 단위로 직렬화하여 전달하게 됩니다. 직렬화 과정을 통해 네트워크에서 카프카 클러스터로 이동하게 됩니다.


* **ConsumerFactory 설정된 코드에 대한 설명**
<pre>
<code>
 configProps.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG,serverHost);
 //쿠폰에 대한 그룹이 생성
 configProps.put(ConsumerConfig.GROUP_ID_CONFIG,"couponGroup");
 configProps.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
 configProps.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,StringDeserializer.class);
</code>
</pre>


**BOOTSTRAP_SERVERS_CONFIG** : 프로듀서와 동일하게 카프카에 등록된 데이터를 받기 위한 카프카에 대한 호스트 정보입니다.

**KEY_SERIALIZER_CLASS_CONFIG** : 컨슈머가 메세지 키를 역직렬화하기 위한 설정입니다.

**VALUE_SERIALIZER_CLASS_CONFIG** : 컨슈머가 메세지 값을 역직렬화하기 위한 설정입니다.

`StringDeserializer.class`로 지정함으로서 프로듀서로 부터 받은 바이트 직렬화 정보를 다시 문자열로 역직렬화를 하게 됩니다.