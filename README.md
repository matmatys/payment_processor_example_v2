# payment_processor_example_v2

# Backend Architecture & Payments Demo

👉 **Full reference implementation (GitLab):**  
https://gitlab.com/matymatute_code/payment_processor_example_v2

📘 **Project Wiki (architecture, flows, deployment):**  
https://gitlab.com/matymatute_code/payment_processor_example_v2/-/wikis/home

---

## About this repository

This GitHub repository serves as a **technical entry point** for a backend architecture and payments demo project.

The **complete and actively maintained implementation**, including source code, Docker setup, documentation, and runnable services, is hosted on GitLab at the links above.

This repository exists to comply with application requirements that request a GitHub URL, while keeping GitLab as the authoritative source.

---

## Project Architecture Overview

The goal of this project is to simulate a **debit card wallet** and its integration with a **Payment Processor Gateway** using real-world architectural patterns.

The system is composed of two main bounded contexts:

### Wallet Application Context
- **Frontend:** Angular web application
- **Backend:** Java Spring Boot REST API
- **Database:** MySQL
- Features include wallet balance, debit cards, and transaction history

### Payment Gateway Context
- **Gateway Service:** NestJS
- **Processor Simulation Service:** NestJS
- **Database:** MySQL
- Acts as a **facade** between the wallet backend and external payment processors

The Payment Gateway exposes a unified API that allows the wallet backend to interact with:
- A simulated payment processor
- A real **Stripe** integration (configurable via Docker Compose)

Any new external payment processor must be integrated at the Gateway layer, keeping the wallet backend decoupled from provider-specific logic.

All services are containerized using **Docker**, enabling local development, reproducible environments, and scalable deployment.

---

## What this project demonstrates

- Backend system design and bounded contexts
- Payment gateway abstraction and provider decoupling
- Java (Spring Boot) and Node.js (NestJS) services
- REST API design and service-to-service communication
- Docker-based local environments
- Real vs simulated external integrations (Stripe)

---

## Why this setup

The focus of this project is **architecture, system boundaries, and execution quality**, rather than a toy example.

It reflects real-world constraints found in fintech and enterprise systems, including:
- Separation of concerns
- Provider abstraction
- Scalability and deployment readiness
