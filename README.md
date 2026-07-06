# Infrastructure

This directory contains the complete infrastructure stack for the Video Processing Platform. It provides all required services for local development, including the API Gateway, Go microservices, databases, message broker, monitoring, tracing, mail testing, and reverse proxy.

---

# Architecture

```
                        +-------------+
                        |   Nginx     |
                        +------+------+
                               |
                               |
                    +----------+-----------+
                    |                      |
                    |                      |
          Laravel Gateway          Go Services
                    |                      |
                    |                      |
        +-----------+-----------+----------+
        |           |           |
      MySQL       Redis     RabbitMQ
                                  |
                                  |
                        Video Processor
                                  |
                                  |
                     Notification Service
                                  |
                              MailHog

-------------------------------------------------------

Monitoring

Prometheus
      |
Grafana
      |
Jaeger
```

---

# Services

| Service              | Description                    | Port         |
| -------------------- | ------------------------------ | ------------ |
| Nginx                | Reverse Proxy                  | 80, 443      |
| Laravel Gateway      | Main API Gateway               | Internal     |
| Video Processor      | Go Video Processing Service    | 50054        |
| Notification Service | Go Notification Service (gRPC) | 50051, 50053 |
| RabbitMQ             | Message Broker                 | 5672         |
| RabbitMQ Dashboard   | Management UI                  | 15672        |
| MySQL                | Database                       | 3306         |
| Redis                | Cache                          | 6379         |
| phpMyAdmin           | Database Management            | 8081         |
| Prometheus           | Metrics Collection             | 9090         |
| Grafana              | Metrics Dashboard              | 3000         |
| Jaeger               | Distributed Tracing            | 16686        |
| MailHog SMTP         | SMTP Server                    | 1025         |
| MailHog UI           | Mail Viewer                    | 8025         |

---

# Directory Structure

```
infrastructure/

├── docker-compose.yml
├── nginx/
├── php-fpm/
├── mysql/
├── rabbitmq/
├── prometheus/
├── redis/
├── data/
│   ├── mysql/
│   ├── redis/
│   ├── rabbitmq/
│   ├── grafana/
│   ├── prometheus/
│   └── videos/
└── README.md
```

---

# Requirements

* Docker Engine
* Docker Compose

Verify installation:

```bash
docker --version
docker compose version
```

---

# Environment Variables

Create a `.env` file inside the infrastructure directory.

Example:

```env
MYSQL_ROOT_PASSWORD=root

MYSQL_DATABASE=app_db
MYSQL_USER=app_user
MYSQL_PASSWORD=secret
```

---

# Start Infrastructure

Build and start all containers:

```bash
docker compose up -d --build
```

View running containers:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

---

# Stop Infrastructure

```bash
docker compose down
```

Remove volumes:

```bash
docker compose down -v
```

---

# Access URLs

| Service            | URL                    |
| ------------------ | ---------------------- |
| Application        | http://localhost       |
| phpMyAdmin         | http://localhost:8081  |
| RabbitMQ Dashboard | http://localhost:15672 |
| Prometheus         | http://localhost:9090  |
| Grafana            | http://localhost:3000  |
| Jaeger             | http://localhost:16686 |
| MailHog            | http://localhost:8025  |

---

# Default Credentials

## RabbitMQ

```
Username: guest
Password: guest
```

---

## phpMyAdmin

Use values from your `.env` file.

```
Host: mysql
Port: 3306
```

---

## Grafana

```
Username: admin
Password: admin
```

(You will be prompted to change the password after the first login.)

---

# Shared Volumes

The following directories are shared between services.

```
./data/mysql
```

Persistent MySQL database.

```
./data/redis
```

Persistent Redis storage.

```
./data/rabbitmq
```

RabbitMQ data.

```
./data/prometheus
```

Prometheus TSDB.

```
./data/grafana
```

Grafana dashboards and configuration.

```
./data/videos
```

Shared video storage between Laravel and Go services.

---

# Monitoring Stack

## Prometheus

Collects metrics from all services.

Configuration:

```
prometheus/prometheus.yml
```

---

## Grafana

Visualizes metrics from Prometheus.

Typical dashboards:

* Go Runtime
* RabbitMQ
* MySQL
* Redis
* Laravel
* Docker
* System Metrics

---

## Jaeger

Distributed tracing for all microservices.

Supports:

* OTLP gRPC
* OTLP HTTP
* Zipkin

---

# Mail Testing

MailHog captures all outgoing emails.

SMTP

```
Host: mailhog
Port: 1025
```

Web Interface

```
http://localhost:8025
```

---

# RabbitMQ

Ports

| Port  | Purpose          |
| ----- | ---------------- |
| 5672  | AMQP             |
| 15672 | Management UI    |
| 15671 | HTTPS Management |
| 15674 | Web STOMP        |

---

# Useful Commands

Restart a service

```bash
docker compose restart gateway-service
```

Restart all services

```bash
docker compose restart
```

Stop one service

```bash
docker compose stop rabbitmq
```

Start one service

```bash
docker compose start rabbitmq
```

Open a shell inside a container

Laravel

```bash
docker compose exec gateway-service bash
```

Go Processor

```bash
docker compose exec go-processor bash
```

Notification Service

```bash
docker compose exec go-notification-service bash
```

MySQL

```bash
docker compose exec mysql bash
```

Redis

```bash
docker compose exec redis sh
```

---

# Clean Everything

Remove all containers, networks, images, and volumes:

```bash
docker compose down -v
docker system prune -af
docker volume prune -af
```

---

# Included Components

* Nginx Reverse Proxy
* Laravel Gateway
* Go Video Processor
* Go Notification Service
* RabbitMQ
* MySQL
* Redis
* phpMyAdmin
* Prometheus
* Grafana
* Jaeger
* MailHog

---

# Notes

* All services communicate through the Docker bridge network (`app`).
* Video files are shared through `./data/videos`.
* MySQL, Redis, RabbitMQ, Prometheus, and Grafana data are persisted using Docker volumes.
* Prometheus collects metrics from the application stack.
* Grafana visualizes collected metrics.
* Jaeger provides distributed tracing across microservices.
* MailHog is intended for development only and should not be used in production.
