# data-app

基于 Spring Cloud 的数据链路微服务套件，包含配置中心、注册中心、网关，以及若干数据接入/转发/输出服务（HTTP → MQ/Kafka → MQTT，Excel → Elasticsearch）。

## 技术栈

- Java 8
- Spring Boot 2.0.4.RELEASE
- Spring Cloud Finchley.SR1
- Spring Cloud Config (native 模式)
- Eureka + Zuul
- Spring Cloud Stream（RabbitMQ Binder / Kafka Binder）

## 模块与端口

- config-server（8888）：配置中心，配置文件位于 `config-server/src/main/resources/properties/`
- eureka-server（8761）：注册中心
- zuul-server（8090）：网关
- lora-data（8801）：HTTP 接入（`POST /lora/uplink`）→ 发送至 RabbitMQ 通道 `data-from-app`
- kafka-client（8811）：消费 RabbitMQ 通道 `data-from-app` → 转发至 Kafka Topic `data-to-kafka`（同时可消费回流）
- data-collect（9081）：HTTP 接入（`/lora/uplink`）→ Feign 调用 data-handle
- data-handle（9082）：数据处理（`/energy/electric/uplink`）→ MQTT 输出
- data-elasticsearch：Excel 扫描/解析 → Elasticsearch 写入（偏一次性导入工具）

## 链路概览

```text
链路 A（MQ/Kafka）:
HTTP(lora-data /lora/uplink)
  -> RabbitMQ (destination: data-from-app)
  -> kafka-client
  -> Kafka (topic: data-to-kafka)

链路 B（HTTP/MQTT）:
HTTP(data-collect /lora/uplink)
  -> Feign -> data-handle /energy/electric/uplink
  -> MQTT
```

## 前置依赖

- JDK 8 + Maven 3.x
- RabbitMQ（默认配置见 [application.yml](file:///workspace/config-server/src/main/resources/properties/application.yml)）
  - host: `localhost`
  - port: `10128`
  - username: `user`
  - password: `123456`
- Kafka（默认 `localhost:9092`）
- MQTT Broker（data-handle 会用到；注意当前代码中存在硬编码，见“已知问题”）
- Elasticsearch（仅 data-elasticsearch 需要；当前代码中存在硬编码，见“已知问题”）

## 快速开始

### 1) 构建

根 POM 当前包含 `security/monitor/manage` 三个缺失模块目录，直接在根目录执行 `mvn package` 可能失败；建议按模块构建：

```bash
mvn -pl config-server -am -DskipTests package
mvn -pl eureka-server -am -DskipTests package
mvn -pl zuul-server -am -DskipTests package
mvn -pl lora-data -am -DskipTests package
mvn -pl kafka-client -am -DskipTests package
mvn -pl data-collect -am -DskipTests package
mvn -pl data-handle -am -DskipTests package
```

### 2) 启动顺序（推荐）

多个服务启用了 Config Client 且 `fail-fast: true`，推荐按以下顺序启动：

1. config-server（8888）
2. eureka-server（8761）
3. zuul-server（8090）
4. 其余业务服务（lora-data / kafka-client / data-collect / data-handle）

以 Maven 方式启动单个服务（示例）：

```bash
mvn -pl config-server spring-boot:run
```

或以 Jar 方式启动（示例）：

```bash
java -jar config-server/target/config-server-*.jar
```

## 配置说明

- Config Server：默认使用 native 模式从 `classpath:properties/` 读取配置（见 [bootstrap.yml](file:///workspace/config-server/src/main/resources/bootstrap.yml)）。
- Config Client：各服务通过 `spring.cloud.config.uri=http://localhost:8888` 拉取配置（例如 [eureka-server bootstrap.yml](file:///workspace/eureka-server/src/main/resources/bootstrap.yml)）。
- data-handle 业务配置：默认 `app.id=123`、`app.name=energy-app`（见 [data-handle.yml](file:///workspace/config-server/src/main/resources/properties/data-handle.yml)）。

可通过环境变量覆盖常用配置（示例）：

```bash
export SPRING_CLOUD_CONFIG_URI=http://localhost:8888
export SPRING_APPLICATION_NAME=data-handle
export SERVER_PORT=9082
```

## API 示例

### lora-data：上报接入

`POST http://localhost:8801/lora/uplink`

```bash
curl -X POST "http://localhost:8801/lora/uplink" \
  -H "Content-Type: application/json" \
  -d '{"data":"hello"}'
```

### data-collect：上报接入（转发至 data-handle）

`POST http://localhost:9081/lora/uplink`

```bash
curl -X POST "http://localhost:9081/lora/uplink" \
  -H "Content-Type: application/json" \
  -d '{"app":{"id":"123"},"data":"..."}'
```

### data-handle：数据处理入口

`POST http://localhost:9082/energy/electric/uplink`

说明：请求体需要包含 `app.id`，且需与配置中的 `app.id` 匹配（默认 `123`），否则会被过滤。

```bash
curl -X POST "http://localhost:9082/energy/electric/uplink" \
  -H "Content-Type: application/json" \
  -d '{"app":{"id":"123"},"payload":{"k":"v"}}'
```

## 已知问题

- 根聚合构建：根 POM 声明了 `security/monitor/manage` 三个模块，但仓库中缺少对应目录（见 [pom.xml](file:///workspace/pom.xml#L69-L81)）。
- data-collect Feign：Feign 声明为 `GET + @RequestBody`，与常见用法不一致，可能导致调用失败（见 [DataHandleClient.java](file:///workspace/data-collect/src/main/java/com/qiny/ycwl/data.collect/service/DataHandleClient.java)）。
- data-handle MQTT 配置：`application.yml` 中的 `spring.mqtt.*` 与代码中的 MQTT 连接信息不一致，且当前代码使用硬编码地址（见 [MqttOutputConfig.java](file:///workspace/data-handle/src/main/java/com/ycwl/qiny/data/handle/config/MqttOutputConfig.java)）。
- data-elasticsearch：扫描目录与 ES 地址目前硬编码（Windows 路径/固定 ES URL），运行前需要按实际环境修改（见 [Application.java](file:///workspace/data-elasticsearch/src/main/java/com/ycwl/qiny/data/elasticsearch/Application.java)）。

## 测试

```bash
mvn -pl data-handle test
```
