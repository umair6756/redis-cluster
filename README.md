# Redis High Availability Cluster
### Docker Compose Setup | 1 Master + 2 Slaves

## 1. What Is This?

This is a Redis high-availability replication setup using Docker Compose:

- 1 `MASTER` node for writes
- 2 `SLAVE` (replica) nodes for redundancy and read scaling
- Shared `redis.conf` mounted into all nodes
- Password-protected replication and client access

This is Redis replication (not Redis Cluster sharding).

---

## 2. Architecture

```text
┌─────────────────────────────────────────────────────┐
│                 Redis Replication                   │
│                                                     │
│   redis-master (MASTER)   172.21.0.10:6379         │
│       ├──▶ redis-slave1   172.21.0.11:6379         │
│       └──▶ redis-slave2   172.21.0.12:6379         │
│                                                     │
│ Writes: master only                                 │
│ Reads:  master or replicas                          │
└─────────────────────────────────────────────────────┘
```

---

## 3. File Structure

```bash
mongodb-cluster/
├── docker-compose.yml   # Redis master + replicas
├── redis.conf           # Shared Redis config
├── .env                 # REDIS_PASSWORD lives here
└── README.md            # This documentation
```

---

## 4. Prerequisites

```bash
docker --version
docker compose version
```

---

## 5. Setup and Run

### Step 1 - Set password in `.env`

Add this variable in `.env`:

```env
REDIS_PASSWORD=SuperStrongRedisPass@2026
```

### Step 2 - Start cluster

```bash
docker compose up -d
```

### Step 3 - Check services

```bash
docker compose ps
```

Expected containers:

- `redis-master`
- `redis-slave1`
- `redis-slave2`

### Step 4 - Verify replication

Check roles from each node:

```bash
docker exec -it redis-master redis-cli -a "$REDIS_PASSWORD" INFO replication
docker exec -it redis-slave1 redis-cli -a "$REDIS_PASSWORD" INFO replication
docker exec -it redis-slave2 redis-cli -a "$REDIS_PASSWORD" INFO replication
```

Expected:

- Master: `role:master`
- Slave nodes: `role:slave`

Also check all nodes can respond:

```bash
docker exec -it redis-master redis-cli -a "$REDIS_PASSWORD" PING
docker exec -it redis-slave1 redis-cli -a "$REDIS_PASSWORD" PING
docker exec -it redis-slave2 redis-cli -a "$REDIS_PASSWORD" PING
```

---

## 6. Connect to Redis

### From host machine

Use localhost exposed port:

```bash
redis-cli -h 127.0.0.1 -p 6379 -a "SuperStrongRedisPass@2026"
```

### From another container in same Docker network

```bash
redis-cli -h redis-master -p 6379 -a "SuperStrongRedisPass@2026"
```

### Connection URL format

```text
redis://:PASSWORD@redis-master:6379
```

Examples:

- Node.js (`ioredis`): `new Redis('redis://:PASSWORD@redis-master:6379')`
- Python (`redis-py`): `redis.Redis.from_url('redis://:PASSWORD@redis-master:6379')`

---

## 7. Add Another Slave (Replica)

### Option A - Add in `docker-compose.yml` (recommended)

Duplicate `redis-slave2` service and rename it, for example `redis-slave3`:

- change container/hostname/IP (example `172.21.0.13`)
- keep command with:
  - `--replicaof redis-master 6379`
  - `--masterauth ${REDIS_PASSWORD}`
  - `--requirepass ${REDIS_PASSWORD}`

Then run:

```bash
docker compose up -d
```

### Option B - Add runtime replica manually

```bash
docker run -d --name redis-slave3 \
  --network mongodb-cluster_redis-cluster-net \
  redis:7.2 \
  redis-server /usr/local/etc/redis/redis.conf \
  --replicaof redis-master 6379 \
  --masterauth "$REDIS_PASSWORD" \
  --requirepass "$REDIS_PASSWORD"
```

---

## 8. Failover Notes

This setup provides replication but no automatic master election by itself.

For true automatic failover, add Redis Sentinel (3 sentinel nodes recommended). Without Sentinel:

- if master fails, replicas keep old data
- writes stop until one replica is promoted manually

Manual promotion example:

```bash
docker exec -it redis-slave1 redis-cli -a "$REDIS_PASSWORD" REPLICAOF NO ONE
```

Then point your app to new master.

---

## 9. Useful Commands

```bash
# View logs
docker compose logs -f redis-master
docker compose logs -f redis-slave1
docker compose logs -f redis-slave2

# Stop cluster
docker compose down

# Stop and remove volumes (DANGER: removes data)
docker compose down -v
```

---

## 10. Production Recommendations

- Enable Redis Sentinel for automatic failover
- Keep `protected-mode yes` when network is locked down properly
- Use firewall/security groups to allow only trusted app hosts
- Rotate `REDIS_PASSWORD` periodically
- Add monitoring (Prometheus + Grafana, Redis exporter)
