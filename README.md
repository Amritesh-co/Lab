# Hadoop + Hive + Hue Lab (Docker)

Single-node local lab for Hadoop + Hive, backed by PostgreSQL metastore, with a browser-based SQL interface using Hue.

This project gives you:
- Hadoop HDFS + YARN services
- Hive Metastore + HiveServer2
- PostgreSQL as persistent Hive metastore backend
- Hue web UI for interactive query and table browsing

## Stack Overview

Core services are defined in [docker-compose.yml](docker-compose.yml).
Hue is defined in [docker-compose.hue.yml](docker-compose.hue.yml).

### Services and Ports

- NameNode UI: http://localhost:9870
- DataNode UI: http://localhost:9864
- YARN ResourceManager UI: http://localhost:8088
- Job History UI: http://localhost:8188
- HiveServer2 (JDBC/Beeline): localhost:10000
- HiveServer2 Web UI endpoint: localhost:10002
- Hive Metastore Thrift: localhost:9083
- PostgreSQL (metastore DB): localhost:5432
- Hue Web UI: http://localhost:8888

## Prerequisites

- Docker Desktop running
- Docker Compose available
- Node.js + npm installed (for convenience scripts)

## Project Files

- [docker-compose.yml](docker-compose.yml): Hadoop, Hive, PostgreSQL services
- [docker-compose.hue.yml](docker-compose.hue.yml): Hue service
- [hadoop.env](hadoop.env): Hadoop environment configuration
- [hive-site.xml](hive-site.xml): Hive metastore and connection settings
- [package.json](package.json): npm helper scripts

## Quick Start

Run from this project directory:

```bash
npm run start:hive
npm run start:hue
```

Check status:

```bash
npm run status:hive
npm run status:hue
```

Open Hue:

http://localhost:8888

## npm Scripts

Available commands from [package.json](package.json):

```bash
npm run start:hive     # Start Hadoop + Hive + Postgres stack
npm run stop:hive      # Stop and remove Hadoop + Hive + Postgres containers
npm run status:hive    # Show status of Hadoop + Hive + Postgres containers
npm run logs:hive      # Tail logs for hive-metastore and hive-server

npm run start:hue      # Start Hue together with the main compose context
npm run stop:hue       # Stop only the Hue container
npm run status:hue     # Show Hue status
npm run logs:hue       # Tail Hue logs
```

## How Components Connect

- Hive Metastore uses PostgreSQL database named metastore.
- Hive Metastore and HiveServer2 read configuration from [hive-site.xml](hive-site.xml).
- HiveServer2 talks to metastore at thrift://hive-metastore:9083.
- Hue connects to HiveServer2 for SQL execution.

## Accessing Hive via Beeline (CLI)

```bash
docker exec -it hive-server bash
beeline -u jdbc:hive2://localhost:10000/default -n hive
```

### Sample Hive Commands

```sql
SHOW DATABASES;

CREATE DATABASE IF NOT EXISTS labdb;
USE labdb;

CREATE TABLE IF NOT EXISTS students (
	id INT,
	name STRING
)
STORED AS TEXTFILE;

INSERT INTO students VALUES (1, 'Asha'), (2, 'Ravi');
SELECT * FROM students;
```

## Accessing HDFS

```bash
docker exec -it namenode bash
hdfs dfs -mkdir -p /lab/input
hdfs dfs -ls /lab
```

## Using Hue UI

1. Open http://localhost:8888
2. Log in or create the first admin user if prompted
3. Open the SQL editor (Hive)
4. Run queries, browse databases/tables, and inspect results visually

If Hive editor does not appear immediately, wait for hive-server and hive-metastore to become healthy, then refresh Hue.

## Stop and Cleanup

Stop only Hue:

```bash
npm run stop:hue
```

Stop main Hadoop/Hive stack:

```bash
npm run stop:hive
```

Full cleanup including persistent data volumes (destructive):

```bash
docker-compose -f docker-compose.yml -f docker-compose.hue.yml down -v
```

## Troubleshooting

### 1) Hue not opening on port 8888

Check container state:

```bash
npm run status:hue
```

Check logs:

```bash
npm run logs:hue
```

If image pull was interrupted earlier, pull and recreate:

```bash
docker pull gethue/hue:4.10.0
docker-compose -f docker-compose.yml -f docker-compose.hue.yml up -d --force-recreate hue
```

### 2) Hive metastore issues

Symptoms:
- Hive fails to start
- Errors about schema not found or connection issues

Checks:

```bash
docker logs hive-metastore --tail 120
docker logs hive-metastore-postgres --tail 120
```

Verify metastore DB settings in [hive-site.xml](hive-site.xml) match [docker-compose.yml](docker-compose.yml).

### 3) Port conflicts

If any service fails to bind, update port mappings in [docker-compose.yml](docker-compose.yml) or [docker-compose.hue.yml](docker-compose.hue.yml), then recreate containers.

### 4) Fresh reset

If state is broken and you want a clean restart:

```bash
docker-compose -f docker-compose.yml -f docker-compose.hue.yml down -v
npm run start:hive
npm run start:hue
```

## Notes for Apple Silicon (M1/M2/M3)

Hue is pinned to image gethue/hue:4.10.0 and uses linux/amd64 platform in [docker-compose.hue.yml](docker-compose.hue.yml) for stability.

## Security Note

This setup is intended for local development/lab use only.
Default credentials and exposed ports are not hardened for production.
