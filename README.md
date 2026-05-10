# Investigación sobre Apache Kafka

**Curso:** Cloud Computing - Semana 08
**Tema:** Apache Kafka

---

## 1. ¿Qué es Kafka?, ¿Para qué sirve?, ¿Qué empresas lo usan?

### ¿Qué es?

Apache Kafka es una **plataforma distribuida de streaming de eventos** de código abierto, desarrollada originalmente por LinkedIn en 2011 y donada posteriormente a la Apache Software Foundation. Está escrita en Scala y Java.

Kafka funciona bajo el modelo **publicador / suscriptor (pub-sub)**, donde los mensajes se organizan en **topics** (temas), los **producers** escriben mensajes y los **consumers** los leen. Internamente, Kafka almacena los mensajes de forma persistente en un log distribuido y particionado, lo que le permite escalar horizontalmente y tolerar fallos.

**Componentes principales:**

- **Broker:** servidor Kafka que almacena los mensajes.
- **Topic:** categoría/canal donde se publican los mensajes.
- **Partition:** subdivisión de un topic para paralelismo.
- **Producer:** aplicación que envía mensajes.
- **Consumer:** aplicación que lee mensajes.
- **Zookeeper / KRaft:** coordinación del clúster (KRaft reemplaza a Zookeeper desde Kafka 3.x).

### ¿Para qué sirve?

Kafka se utiliza principalmente para:

1. **Mensajería en tiempo real** entre microservicios (alternativa a RabbitMQ, ActiveMQ).
2. **Procesamiento de streams** de datos en tiempo real (con Kafka Streams o Apache Flink).
3. **Ingesta de logs y métricas** a gran escala.
4. **Pipelines de datos (ETL)** entre bases de datos, data lakes y data warehouses.
5. **Event sourcing** y arquitecturas orientadas a eventos (EDA).
6. **Tracking de actividad de usuarios** (clickstream, analítica).
7. **Integración entre sistemas heterogéneos** mediante Kafka Connect.

### ¿Qué empresas lo usan?

| Empresa     | Uso                                                                  |
|-------------|----------------------------------------------------------------------|
| LinkedIn    | Creador original. Procesa más de 7 billones de mensajes por día.     |
| Netflix     | Monitoreo en tiempo real, recomendaciones y procesamiento de eventos.|
| Uber        | Trip events, surge pricing, analítica en tiempo real.                |
| Airbnb      | Pipelines de datos y métricas.                                       |
| Spotify     | Eventos de reproducción y analítica de usuarios.                     |
| Twitter (X) | Procesamiento de timelines y eventos.                                |
| PayPal      | Transacciones y detección de fraude en tiempo real.                  |
| Cisco       | Telemetría de red.                                                   |
| Goldman Sachs | Procesamiento de transacciones financieras.                        |
| Walmart     | Inventario y eventos de retail en tiempo real.                       |
| Tesla       | Telemetría de vehículos.                                             |
| BBVA / Banco Santander | Procesamiento bancario de eventos.                        |

---

## 2. Ejemplo práctico: "Hola Mundo" con Kafka

### Repositorio en GitHub

Repo del ejemplo (docker-compose + scripts):
**https://github.com/4rturos549-tech/evaluacioncloud**

### Imagen Docker utilizada (Docker Hub)

- **Apache Kafka oficial (Bitnami):** https://hub.docker.com/r/bitnami/kafka
- **Zookeeper (Bitnami):** https://hub.docker.com/r/bitnami/zookeeper

### Archivo `docker-compose.yml`

```yaml
version: "3.8"

services:
  zookeeper:
    image: bitnami/zookeeper:3.9
    container_name: zookeeper
    ports:
      - "2181:2181"
    environment:
      - ALLOW_ANONYMOUS_LOGIN=yes

  kafka:
    image: bitnami/kafka:3.7
    container_name: kafka
    ports:
      - "9092:9092"
    environment:
      - KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper:2181
      - ALLOW_PLAINTEXT_LISTENER=yes
      - KAFKA_CFG_LISTENERS=PLAINTEXT://:9092
      - KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092
    depends_on:
      - zookeeper
```

### Pasos para ejecutar el "Hola Mundo"

**1) Levantar el clúster:**

```bash
docker compose up -d
```

**2) Crear el topic `hola-mundo`:**

```bash
docker exec -it kafka kafka-topics.sh \
  --create --topic hola-mundo \
  --bootstrap-server localhost:9092 \
  --partitions 1 --replication-factor 1
```

**3) Abrir un PRODUCER (terminal 1) y enviar mensajes:**

```bash
docker exec -it kafka kafka-console-producer.sh \
  --topic hola-mundo \
  --bootstrap-server localhost:9092
```

Escribir:
```
Hola Mundo desde Kafka
Mensaje 2 - Tecsup Cloud Sem08
```

**4) Abrir un CONSUMER (terminal 2) y leer los mensajes:**

```bash
docker exec -it kafka kafka-console-consumer.sh \
  --topic hola-mundo \
  --from-beginning \
  --bootstrap-server localhost:9092
```

### Evidencia esperada (capturas a adjuntar)

1. `docker compose up -d` mostrando los contenedores `kafka` y `zookeeper` corriendo (`docker ps`).
2. Creación exitosa del topic `hola-mundo`.
3. Terminal del **producer** enviando los mensajes.
4. Terminal del **consumer** mostrando los mensajes recibidos:
   ```
   Hola Mundo desde Kafka
   Mensaje 2 - Tecsup Cloud Sem08
   ```

> Las capturas deben guardarse en la carpeta `evidencias/` del repositorio.

### Detener el entorno

```bash
docker compose down -v
```

---

## Conclusiones

- Kafka es una pieza central en arquitecturas modernas orientadas a eventos.
- Su modelo distribuido permite manejar millones de mensajes por segundo con baja latencia.
- Docker facilita levantar un entorno Kafka local en minutos para pruebas y aprendizaje.
