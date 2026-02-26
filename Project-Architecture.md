# 🏗️ Project Architecture

**Social-Commerce-App**

This document provides a system-level breakdown of the architectural design, component boundaries, and data flow patterns used in the project.

The system follows a **modular client–server architecture** with clear separation of concerns and scalability in mind.

---

# 1️⃣ High-Level Architecture

```
┌──────────────────────┐
│   Mobile Frontend    │
│ (React Native + Expo)│
└──────────┬───────────┘
           │ REST API (HTTP)
           ▼
┌──────────────────────┐
│      FastAPI         │
│  Backend Service     │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   Data Layer         │
│ (Mock Data / Future DB)
└──────────────────────┘
```

The architecture is intentionally layered:

* **Presentation Layer** → React Native UI
* **Application Layer** → FastAPI services
* **Data Layer** → Mock storage (DB-ready abstraction)

---

# 2️⃣ Frontend Architecture

## Technology Stack

* React Native
* Expo
* TypeScript
* React Navigation

## Structural Layout

```
Frontend/
 ├── screens/
 ├── components/
 ├── navigation/
 ├── services/
 ├── types/
 └── App.tsx
```

### Design Principles

### 🔹 Component-Based Architecture

Reusable UI components:

* ProductCard
* PostCard
* CartItem
* ProfileHeader

### 🔹 Screen Segmentation

Each domain has dedicated screens:

* Social Feed
* Product Marketplace
* Cart & Checkout
* Financial Dashboard

### 🔹 Service Abstraction

API calls are centralized in a service layer:

```
services/api.ts
```

This ensures:

* Cleaner UI components
* Easier migration to production endpoints
* Better testability

---

# 3️⃣ Backend Architecture

## Technology Stack

* Python
* FastAPI
* Uvicorn ASGI server

## Structural Layout

```
backend/
 ├── main.py
 ├── routes/
 ├── models/
 ├── schemas/
 ├── services/
 └── mock_data/
```

---

## 🔹 API Layer (Routing)

Each feature domain has independent route grouping:

* `/feed`
* `/posts`
* `/products`
* `/cart`
* `/stocks`
* `/forex`
* `/orders`

This enforces domain separation and scalability.

---

## 🔹 Business Logic Layer

Service modules handle:

* Cart calculations
* Portfolio simulations
* Order processing
* Data transformations

This keeps route handlers thin and maintainable.

---

## 🔹 Data Layer (Current State)

Currently:

* In-memory mock data
* Static JSON-like structures

Future-ready for:

* PostgreSQL
* MongoDB
* Redis caching

---

# 4️⃣ Data Flow Model

### Social Post Creation Example

```
User → Create Post Screen
     → POST /posts
     → Backend Validation
     → Store in Data Layer
     → Response → UI Update
```

### Add to Cart Example

```
User → Product Screen
     → POST /cart/{user_id}/add
     → Business Logic Calculation
     → Update Cart State
     → Return Updated Cart
```

---

# 5️⃣ Scalability Considerations

The architecture supports:

* Database replacement without UI rewrite
* Authentication middleware injection
* Payment gateway integration
* WebSocket integration for real-time chat
* Containerization (Docker-ready)
* CI/CD pipelines

---

# 6️⃣ Security Expansion Path

Planned improvements:

* JWT Authentication
* Role-Based Access Control (RBAC)
* Rate limiting
* Input validation hardening
* HTTPS enforcement
* Environment variable configuration

---

# 7️⃣ Deployment Model (Future)

Recommended production architecture:

```
Mobile App
   ↓
API Gateway
   ↓
FastAPI App (Docker)
   ↓
PostgreSQL
   ↓
Redis (Caching)
```

Cloud candidates:

* AWS
* Azure
* GCP

---

# 8️⃣ Architectural Strengths

✔ Modular separation
✔ Domain-driven endpoint grouping
✔ Clear scaling path
✔ Suitable for MVP → Production transition
✔ Clean service abstraction

