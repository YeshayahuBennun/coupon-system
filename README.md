# 🎟️ Coupon System — REST API (Java · Spring Boot · JPA · MySQL)

A multi-tenant coupon marketplace back end with **three user roles** — administrators, companies and customers — each with its own login, permissions and business rules.

> Front end: [coupon-system-front](https://github.com/YeshayahuBennun/coupon-system-front) (Angular · TypeScript)

## ✨ Highlights

- **Role-based REST API** — separate controllers, services and login flows for `Admin`, `Company` and `Customer`.
- **Token sessions with expiry** — login returns a session token; sessions are tracked server-side and expire automatically (scheduled check).
- **Business-rule validation** — no empty fields, valid start/end dates, non-negative price, unique coupon title per company, safe username/title updates.
- **Scheduled maintenance job** — `CouponValidityChecker` purges expired coupons on a configurable interval (`@Scheduled`).
- **Typed error handling** — 20 domain exceptions (`CouponNotFound`, `UnviableDates`, `UnviablePrice`, `UsernameUnavailable`…) mapped to clean HTTP responses by a central `@ControllerAdvice`.
- **Relational model with JPA/Hibernate** — companies ↔ coupons (one-to-many), customers ↔ coupons (many-to-many purchases), dynamic queries for customer data.

## 🧱 Architecture

```
rest/controller   →  REST endpoints per role + login controllers
rest/system       →  session creation & authentication per role
service           →  business rules (AdminService, CompanyService, CustomerService)
data/repo         →  Spring Data JPA repositories
data/entity       →  Admin, Company, Coupon, Customer, CustomerInfo
```

## 🛠️ Tech stack

Java · Spring Boot (Web, Data JPA, Scheduling) · Hibernate · MySQL · Maven · JUnit

## 🚀 Run locally

1. Create a MySQL database named `cs`.
2. Set your own database credentials in `src/main/resources/application.properties`.
3. Start the API:
   ```bash
   ./mvnw spring-boot:run
   ```

Example: `POST /api/login-companies?email=…&password=…` returns a session token; `POST /api/companies/add-coupons?token=…` creates a coupon for the logged-in company.

---
Developed by **Yeshayahu Bennun** during the John Bryce Java Full-Stack program.
