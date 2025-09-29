# 🚀 Kafka Cluster - Production Ready Setup

High-performance Apache Kafka cluster with KRaft mode (Zookeeper-free) optimized for 10,000+ requests per second.

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Usage Examples](#usage-examples)
- [Monitoring](#monitoring)
- [Scaling](#scaling)
- [Troubleshooting](#troubleshooting)
- [Performance Tuning](#performance-tuning)

---

## 🎯 Overview

This setup provides a production-ready Kafka cluster with:

- **3 Kafka brokers** in combined mode (broker + controller)
- **KRaft consensus** (no Zookeeper dependency)
- **High availability** with replication factor 3
- **Optimized for 10K+ RPS** with proper tuning
- **Web UI** for monitoring and management

### Why KRaft?

✅ **Simpler architecture** - No separate Zookeeper cluster  
✅ **Faster metadata operations** - 2-3x faster than Zookeeper  
✅ **Better scalability** - Supports millions of partitions  
✅ **Lower operational overhead** - Fewer components to manage  

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   Kafka Cluster                         │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │   Broker 1   │  │   Broker 2   │  │   Broker 3   │ │
│  │  (kafka-1)   │  │  (kafka-2)   │  │  (kafka-3)   │ │
│  │              │  │              │  │              │ │
│  │ Port: 9092   │  │ Port: 9094   │  │ Port: 9095   │ │
│  │ Controller   │  │ Controller   │  │ Controller   │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│         │                 │                 │          │
│         └─────────────────┴─────────────────┘          │
│                    KRaft Quorum                        │
└─────────────────────────────────────────────────────────┘
                           │
                           ↓
                   ┌───────────────┐
                   │   Kafka UI    │
                   │  Port: 8080   │
                   └───────────────┘
```

### Cluster Specifications

| Component | Specification |
|-----------|--------------|
| **Brokers** | 3 nodes (combined mode) |
| **Replication Factor** | 3 (high availability) |
| **Min In-Sync Replicas** | 2 (data safety) |
| **Default Partitions** | 12 (parallelism) |
| **Retention** | 7 days (168 hours) |
| **Compression** | LZ4 (fast) |
| **Heap Size** | 2GB per broker |

---

## ✨ Features

### High Availability
- **3x replication** - Data replicated across all brokers
- **Auto failover** - Automatic leader election on broker failure
- **No single point of failure** - Cluster continues even if 1 broker fails

### Performance
- **10K+ RPS capability** - Optimized for high throughput
- **12 default partitions** - Parallel processing
- **LZ4 compression** - Fast compression algorithm
- **Tuned I/O threads** - 8 network + 16 I/O threads

### Data Safety
- **Min ISR: 2** - At least 2 replicas must acknowledge writes
- **Durable storage** - Data persisted to disk
- **7-day retention** - Messages stored for a week by default

### Management
- **Kafka UI** - Web-based cluster monitoring
- **Docker Compose** - Easy deployment and scaling
- **Health monitoring** - Container restart policies

---

## 📦 Prerequisites

- **Docker**: 20.10+
- **Docker Compose**: 2.0+
- **RAM**: Minimum 8GB (16GB recommended)
- **Disk**: 50GB+ free space
- **OS**: Linux, macOS, or Windows with WSL2

---

## 🚀 Quick Start

### 1. Clone or Download

Save the `docker-compose.yml` file to your project directory.

### 2. Start the Cluster

```bash
# Start all services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f
```

### 3. Wait for Startup

The cluster takes about 60-90 seconds to fully initialize. You'll know it's ready when:

```bash
docker-compose logs kafka-1 | grep "Kafka Server started"
```

### 4. Access Kafka UI

Open your browser: **http://localhost:8080**

---

## ⚙️ Configuration

### Ports

| Service | Internal Port | External Port | Description |
|---------|--------------|---------------|-------------|
| kafka-1 | 9092 | 19092 | Broker 1 (internal/external) |
| kafka-2 | 9094 | 19094 | Broker 2 (internal/external) |
| kafka-3 | 9095 | 19095 | Broker 3 (internal/external) |
| kafka-ui | 8080 | 8080 | Web UI |

**Note**: Use internal ports (9092, 9094, 9095) for container-to-container communication. Use external ports (19092, 19094, 19095) from your host machine.

### Environment Variables

Key configuration parameters:

```yaml
KAFKA_NUM_PARTITIONS: 12              # Default partitions per topic
KAFKA_LOG_RETENTION_HOURS: 168       # 7 days retention
KAFKA_COMPRESSION_TYPE: lz4          # Fast compression
KAFKA_HEAP_OPTS: "-Xmx2G -Xms2G"    # JVM memory
```

To modify, edit `docker-compose.yml` and restart:

```bash
docker-compose down
docker-compose up -d
```

---

## 📝 Usage Examples

### Create a Topic

```bash
docker exec -it kafka-1 kafka-topics --create \
  --bootstrap-server localhost:9092 \
  --topic orders \
  --partitions 12 \
  --replication-factor 3
```

### List Topics

```bash
docker exec -it kafka-1 kafka-topics --list \
  --bootstrap-server localhost:9092
```

### Describe a Topic

```bash
docker exec -it kafka-1 kafka-topics --describe \
  --bootstrap-server localhost:9092 \
  --topic orders
```

### Produce Messages

```bash
docker exec -it kafka-1 kafka-console-producer \
  --bootstrap-server localhost:9092 \
  --topic orders
```

Type messages and press Enter. Press Ctrl+C to exit.

### Consume Messages

```bash
docker exec -it kafka-1 kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic orders \
  --from-beginning
```

### Check Cluster ID

```bash
docker exec -it kafka-1 kafka-cluster cluster-id \
  --bootstrap-server localhost:9092
```

### Consumer Groups

```bash
# List all consumer groups
docker exec -it kafka-1 kafka-consumer-groups --list \
  --bootstrap-server localhost:9092

# Describe a consumer group
docker exec -it kafka-1 kafka-consumer-groups --describe \
  --bootstrap-server localhost:9092 \
  --group my-consumer-group
```

---

## 📊 Monitoring

### Kafka UI (Recommended)

Access the web interface at **http://localhost:8080**

Features:
- 📈 Real-time metrics
- 📋 Topics management
- 👥 Consumer groups monitoring
- 🔍 Message browser
- ⚙️ Broker configuration

### CLI Monitoring

```bash
# Check broker logs
docker-compose logs -f kafka-1

# Monitor all brokers
docker-compose logs -f kafka-1 kafka-2 kafka-3

# Check resource usage
docker stats kafka-1 kafka-2 kafka-3
```

### Health Check

```bash
# Test connectivity
docker exec -it kafka-1 kafka-broker-api-versions \
  --bootstrap-server localhost:9092

# Check if port is listening
nc -zv localhost 9092
```

---

## 📈 Scaling

### Vertical Scaling (More Resources)

Edit `docker-compose.yml`:

```yaml
KAFKA_HEAP_OPTS: "-Xmx4G -Xms4G"  # Increase from 2G to 4G
KAFKA_NUM_IO_THREADS: 32          # Increase from 16
```

### Horizontal Scaling (Add Brokers)

1. Add new broker to `docker-compose.yml`:

```yaml
kafka-4:
  image: confluentinc/cp-kafka:7.5.0
  hostname: kafka-4
  container_name: kafka-4
  ports:
    - "9096:9096"
  environment:
    KAFKA_NODE_ID: 4
    KAFKA_CONTROLLER_QUORUM_VOTERS: '1@kafka-1:9093,2@kafka-2:9093,3@kafka-3:9093,4@kafka-4:9093'
    # ... rest of configuration
```

2. Update existing brokers' `KAFKA_CONTROLLER_QUORUM_VOTERS`

3. Restart cluster:

```bash
docker-compose down
docker-compose up -d
```

### Partition Reassignment

After adding brokers, rebalance partitions:

```bash
docker exec -it kafka-1 kafka-reassign-partitions \
  --bootstrap-server localhost:9092 \
  --generate \
  --topics-to-move-json-file topics.json \
  --broker-list "1,2,3,4"
```

---

## 🔧 Troubleshooting

### Brokers Not Starting

**Check logs:**
```bash
docker-compose logs kafka-1
```

**Common issues:**
- Port already in use → Change ports in docker-compose.yml
- Insufficient memory → Reduce `KAFKA_HEAP_OPTS` or increase Docker memory
- Network issues → Check `docker network ls` and recreate if needed

**Solution:**
```bash
docker-compose down -v
docker network prune -f
docker-compose up -d
```

### "Unhealthy" Status in Docker

This is normal! The cluster is running. Docker's health check is informational only.

**Verify actual health:**
```bash
docker exec -it kafka-1 kafka-broker-api-versions \
  --bootstrap-server localhost:9092
```

### Cannot Connect from Host

**Use external ports:**
- ❌ `localhost:9092` (internal)
- ✅ `localhost:19092` (external)

**Example:**
```bash
kafka-console-producer \
  --bootstrap-server localhost:19092 \
  --topic test
```

### Disk Space Full

**Check retention settings:**
```bash
docker exec -it kafka-1 kafka-configs --describe \
  --bootstrap-server localhost:9092 \
  --entity-type topics \
  --entity-name orders
```

**Reduce retention:**
```bash
docker exec -it kafka-1 kafka-configs --alter \
  --bootstrap-server localhost:9092 \
  --entity-type topics \
  --entity-name orders \
  --add-config retention.ms=86400000  # 1 day
```

### Slow Performance

1. **Check resources:**
```bash
docker stats kafka-1 kafka-2 kafka-3
```

2. **Increase heap size** (if RAM available):
```yaml
KAFKA_HEAP_OPTS: "-Xmx4G -Xms4G"
```

3. **Add more partitions:**
```bash
kafka-topics --alter \
  --bootstrap-server localhost:9092 \
  --topic orders \
  --partitions 24
```

### Reset Cluster (Caution: Data Loss!)

```bash
docker-compose down -v
docker volume prune -f
docker-compose up -d
```

---

## ⚡ Performance Tuning

### For Higher Throughput (100K+ RPS)

```yaml
KAFKA_HEAP_OPTS: "-Xmx8G -Xms8G"
KAFKA_NUM_NETWORK_THREADS: 16
KAFKA_NUM_IO_THREADS: 32
KAFKA_SOCKET_SEND_BUFFER_BYTES: 1048576
KAFKA_SOCKET_RECEIVE_BUFFER_BYTES: 1048576
```

### For Lower Latency

```yaml
KAFKA_COMPRESSION_TYPE: 'none'  # No compression
KAFKA_LINGER_MS: 0              # Send immediately
```

### For Better Durability

```yaml
KAFKA_MIN_INSYNC_REPLICAS: 3    # All replicas must ack
KAFKA_LOG_FLUSH_INTERVAL_MS: 1000
```

### Batch Size Tuning

For producers (in your application):
```javascript
const producer = new Kafka.Producer({
  'batch.size': 100000,
  'linger.ms': 10,
  'compression.type': 'lz4'
});
```

---

## 🛑 Stopping the Cluster

### Graceful Shutdown

```bash
docker-compose down
```

### Stop and Remove Volumes (⚠️ Data Loss)

```bash
docker-compose down -v
```

### Restart

```bash
docker-compose restart
```

---

## 📚 Additional Resources

- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [KRaft Mode Guide](https://kafka.apache.org/documentation/#kraft)
- [Kafka Performance Tuning](https://kafka.apache.org/documentation/#hwandos)
- [Confluent Platform](https://docs.confluent.io/)

---

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

---

## 📄 License

This configuration is provided as-is for educational and production use.

---

## 💡 Quick Reference

```bash
# Start cluster
docker-compose up -d

# Stop cluster
docker-compose down

# View logs
docker-compose logs -f

# Create topic
docker exec -it kafka-1 kafka-topics --create \
  --bootstrap-server localhost:9092 \
  --topic my-topic --partitions 12 --replication-factor 3

# Produce messages
docker exec -it kafka-1 kafka-console-producer \
  --bootstrap-server localhost:9092 --topic my-topic

# Consume messages
docker exec -it kafka-1 kafka-console-consumer \
  --bootstrap-server localhost:9092 --topic my-topic --from-beginning

# Access Kafka UI
open http://localhost:8080
```

---

**🎉 Happy Streaming!**