# Vahn360

Software that used-car dealerships run on. A dealer types a registration number, gets the car's details, lists it, follows up leads, tracks insurance and publishes to Facebook, Instagram and WhatsApp.

Client work at Runtime Solutions, so the code is private. This page covers what it does and what I built.

## What I built

- **Most of the backend.** I am its main backend engineer, from the database tables to deployment and monitoring.
- **Vehicle lookup.** Every lookup costs money, so results are cached, and if one provider fails the next one is asked.
- **Car photo studio.** Removing a background takes seconds. A Python worker does it from a queue, so an upload returns at once.
- **Billing.** Credits, rate cards, refunds and Razorpay autopay.
- **Deploys without downtime.** The new version starts beside the old one, and Nginx switches only when it is healthy. The first tries ran out of memory while both were running; a smaller Java heap and swap fixed that.
- **Monitoring.** Grafana dashboards for speed, errors and suspicious requests.

## How it fits together

```mermaid
flowchart LR
  A[Web and mobile apps] --> N[Nginx]
  N --> S[Spring Boot API]
  S --> PG[(PostgreSQL)]
  S --> R[(Redis)]
  S --> Q[[RabbitMQ]] --> IMG[Python photo worker]
  S --> EXT[Vehicle lookup, Razorpay, Meta, WhatsApp]
```

## Stack

Java 21, Spring Boot, PostgreSQL, Flyway, Redis, RabbitMQ, Python, Azure, GitHub Actions, Nginx, Prometheus, Grafana, Loki

---

Priyansu Chowdhury · [GitHub](https://github.com/Pr1yansu) · [LinkedIn](https://linkedin.com/in/priyansu-chowdhury)
