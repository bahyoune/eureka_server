# Eureka Discovery Server — Dynamic Service Registry (v3)

> Cloud-native service registry responsible for dynamic service discovery, instance registration, load balancing support, and failover detection across the microservices platform.

![Java](https://img.shields.io/badge/Java-17+-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-Eureka-blue)
![Architecture](https://img.shields.io/badge/Architecture-Microservices-blue)

---

# Table of Contents

- Overview
- Key Features
- Architecture Role
- Service Discovery Flow
- Service Registration
- Service Resolution
- Eureka Dashboard
- Platform Integration
- Why Service Discovery Matters
- Run Locally
- Run with Docker
- Version History
- Author

---

# Overview

The **Eureka Discovery Server** provides **dynamic service discovery** for the entire microservices platform.

Instead of using fixed IP addresses or hostnames, services locate each other through the discovery server.

This enables:

- dynamic service lookup
- horizontal scaling
- instance failover
- cloud-native communication patterns

All services register themselves with the discovery server during startup.

---

# Key Features

- Dynamic service registration
- Automatic service discovery
- Instance health monitoring
- Failover detection
- Horizontal scaling support
- Integration with Spring Cloud ecosystem
- Load balancing support through logical service names

---

# Architecture Role

The Eureka server acts as the **central registry of services**.

```

Microservices
↓ register
Eureka Discovery Server
↓ lookup
API Gateway / Other Services

```

All services communicate using **logical service names** instead of fixed network addresses.

Example:

```

lb://payment-service

```

This allows services to scale and relocate without breaking communication.

---

# Service Discovery Flow

The service discovery lifecycle follows this sequence:

```

Service starts
↓
Registers with Eureka
↓
Eureka stores instance metadata
↓
Clients query Eureka for service location
↓
Client connects to discovered instance

````

This mechanism allows the platform to remain flexible and resilient.

---

# Service Registration

Each microservice registers itself at startup using the Eureka client configuration.

Example configuration:

```yaml
spring:
  application:
    name: payment-service

eureka:
  client:
    service-url:
      defaultZone: http://eureka-server:8761/
````

Once registered, the service becomes available to other services in the platform.

---

# Service Resolution

When a service needs to communicate with another service, it does not use fixed IP addresses.

Instead it resolves the service through Eureka.

Example:

```
lb://payment-service
```

The client library then:

1. queries Eureka for available instances
2. selects an instance
3. forwards the request

This enables automatic **load balancing and failover**.

---

# Eureka Dashboard

The Eureka server includes a built-in dashboard that provides real-time insight into the system.

The dashboard displays:

* registered services
* number of service instances
* instance health status
* service metadata

Access the dashboard at:

```
http://localhost:8761
```

This UI is useful during development and debugging.

---

# Platform Integration

The discovery server is used by multiple components in the platform.

| Component       | Role                          |
| --------------- | ----------------------------- |
| API Gateway     | Resolves services dynamically |
| User Service    | Registers itself              |
| Order Service   | Registers itself              |
| Payment Service | Registers itself              |
| Load Balancer   | Retrieves instance list       |

The gateway uses this registry to route traffic dynamically.

---

# Why Service Discovery Matters

In microservice architectures, services may:

* scale horizontally
* restart automatically
* move across infrastructure
* fail unexpectedly

Without service discovery, every service would require hardcoded addresses.

Eureka eliminates this problem by allowing services to **discover each other dynamically**.

Benefits include:

* simplified service communication
* automatic failover
* flexible scaling
* improved system resilience

---

# Run Locally

Prerequisites:

* Java 17+
* Maven

Start the server:

```
mvn clean spring-boot:run
```

Default port:

```
8761
```

---

# Run with Docker

Build image:

```
docker build -t eureka-server:3.0 .
```

Run container:

```
docker run -p 8761:8761 eureka-server:3.0
```

---

# Version History

## v3

* Updated documentation structure
* Aligned README with platform template
* Improved service discovery explanation

## v2

* Added Principe of Clean Code

## v1

* Initial Eureka server setup
* Added service registry integration
* Gateway discovery support

---

# Author

**Bah Youne**

Founder & Backend / Full Stack Java Developer

* GitHub: [http://github.com/bahyoune]
* LinkedIn: [http://linkedin.com/in/younoussa-bah]

