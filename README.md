# Eureka Discovery Server

## Purpose
The **Eureka Server** provides **dynamic service discovery**.

Instead of using fixed hostnames or IP addresses:
* Services register themselves with Eureka
* Other services discover them dynamically
* Load balancing and failover work automatically

This is essential for:
* Horizontal scaling
* Instance failover
* Zero-downtime deployments
* Cloud-native behavior

---

## How it works
* Each microservice registers itself at startup
* Eureka maintains a live registry of available instances
* Clients (Gateway, other services) resolve services by name
* Failed instances are automatically removed

---

## Service registration example
```
yaml
spring:
  application:
    name: payment-service

eureka:
  client:
    service-url:
      defaultZone: http://eureka-server:8761/eurek
```
Registered services are accessed by logical name, not IP:
`lb://payment-service`

---

## Eureka Dashboard
The Eureka UI provides real-time visibility into:

* Registered services
* Number of instances
* Instance health status

Access it at: `http://localhost:8761`

---

## Why Eureka is critical in this project
* Enables multiple instances of services (scaling)
* Allows API Gateway load balancing
* Supports failover when an instance crashes
* Eliminates hardcoded service addresses


