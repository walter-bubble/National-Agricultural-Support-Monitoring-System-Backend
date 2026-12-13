# NASMS Backend — National Agricultural Support & Monitoring System

A RESTful backend built with **Java 25** and **Spring Boot 4** for **NASMS**, supporting agricultural administration, farmer financing, input distribution, harvest sales, and M-Pesa collections in Kenya.

---

## Architecture Overview

NASMS uses a layered Spring Boot architecture with ACID transactions, role-based access control, and payment webhook verification:

* **Core Modules**:
  * **Authentication & Roles (`ADMIN`, `FARMER`, `AGROVET`)**: Stateless JWT auth, BCrypt hashing, CORS filtering, and rate limiting.
  * **Seasonal Financing**: `CASH_LOAN` and `INPUT_LOAN` packages matched to farmer acreage and planting seasons.
  * **Agrovet Input Distribution**: Agrovet onboarding, stock tracking (`IN_STOCK`, `LOW_STOCK`, `OUT_OF_STOCK`), fulfillment, and Ministry payouts.
  * **Harvest Marketplace**: Produce listings, delivery/collection tracking, and M-Pesa checkout.
  * **M-Pesa Daraja Integration**: STK Push initiation, STK query verification, and callback endpoints for loans and marketplace purchases.
  * **Ministry Analytics**: Utilization metrics, cross-season comparisons, and audit logs.

* **Tech Stack**: Java 25, Spring Boot 4.0.3, PostgreSQL (Neon Serverless with HikariCP), Caffeine Cache, Safaricom Daraja API, and Docker (Render deployment).

---

## Prerequisites & Environment Setup

* **Requirements**: JDK 25, Maven 3.9+ (or `./mvnw`), PostgreSQL 15+ (or Neon PostgreSQL), and Safaricom Daraja Developer Credentials.
* **Neon PostgreSQL**: Create a project on `neon.tech` and configure `jdbc:postgresql://<host>/neondb?sslmode=require`. Hibernate auto-creates tables and seeds the initial admin account.
* **Key Environment Variables**:
  * `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`
  * `JWT_SECRET`, `NASMS_ADMIN_USERNAME`, `NASMS_ADMIN_EMAIL`, `NASMS_ADMIN_PASSWORD`
  * `TOOLKIT_SECURITY_CORS_ALLOWED_ORIGINS`
  * `MPESA_CONSUMER_KEY`, `MPESA_CONSUMER_SECRET`, `MPESA_PASSKEY`, `MPESA_SHORTCODE`, `MPESA_CALLBACK_BASE_URL`, `MPESA_CALLBACK_SECRET`, `MPESA_MARKETPLACE_CALLBACK_URL`

---

## Running Locally & Docker

1. **Clone & Run**:
   ```bash
   git clone https://github.com<your-username>/National-Agricultural-Support-Monitoring-System-Backend.git
   cd National-Agricultural-Support-Monitoring-System-Backend
   ./mvnw spring-boot:run
   ```
   Runs on `http://localhost:8080`.

2. **Docker Deployment**:
   ```bash
   ./mvnw clean package -DskipTests
   docker build -t nasms-backend .
   docker run -p 8080:8080 --env-file .env nasms-backend
   ```

---

## Core API Endpoints Summary

* **Public / Auth**: `POST /api/auth/login`, `POST /api/auth/register`, `POST /api/agrovets/apply`
* **Farmer Operations (`ROLE_FARMER`)**: `GET /api/farmers/me`, `GET /api/loan-packages`, `POST /api/loans/apply`, `GET /api/loans/my-loans`, `POST /api/loan-payments/mpesa/stk-push`, `POST /api/input-requests`, `GET /api/input-requests/my`, `GET /api/marketplace/products`, `POST /api/marketplace/orders`
* **Agrovet Operations (`ROLE_AGROVET`)**: `GET /api/agrovet/products`, `POST /api/agrovet/products`, `GET /api/agrovet/orders`, `PATCH /api/agrovet/orders/{id}/accept`, `PATCH /api/agrovet/orders/{id}/fulfill`, `GET /api/agrovet/earnings`
* **Ministry Admin (`ROLE_ADMIN`)**: `GET /api/admin/analytics/season/{id}`, `GET /api/admin/analytics/compare`, `GET /api/admin/agrovets/pending`, `PATCH /api/admin/agrovets/{id}/approve`, `GET /api/admin/payouts`, `POST /api/admin/payouts/{agrovetId}/disburse`, `POST /api/admin/seasons`, `POST /api/admin/loan-packages`
* **M-Pesa Webhooks**: `POST /api/loan-payments/mpesa/callback/{secret}`, `POST /api/marketplace/mpesa/callback`

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.
