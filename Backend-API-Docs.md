# 📡 Backend API Documentation

**Social-Commerce-App**

This document defines the REST API contract, endpoint structure, request/response formats, and extension paths.

The backend is built using **FastAPI**, exposing RESTful endpoints grouped by domain.

Base URL (development):

```
http://localhost:8000
```

Interactive API Docs:

```
/docs
```

---

# 1️⃣ Social Module API

## 🔹 Get Feed

**Endpoint**

```
GET /feed
```

**Response**

```json
[
  {
    "id": 1,
    "user": "john_doe",
    "content": "New product just dropped!",
    "likes": 15,
    "comments": 3
  }
]
```

---

## 🔹 Create Post

**Endpoint**

```
POST /posts
```

**Request Body**

```json
{
  "user": "john_doe",
  "content": "Excited about this platform!"
}
```

**Response**

```json
{
  "message": "Post created successfully",
  "post_id": 12
}
```

---

# 2️⃣ Commerce Module API

## 🔹 Get Products

```
GET /products
```

**Response**

```json
[
  {
    "id": 101,
    "name": "Wireless Headphones",
    "price": 79.99,
    "stock": 25
  }
]
```

---

## 🔹 Add to Cart

```
POST /cart/{user_id}/add
```

**Path Parameter**

* `user_id` (integer)

**Request Body**

```json
{
  "product_id": 101,
  "quantity": 2
}
```

**Response**

```json
{
  "message": "Product added to cart",
  "cart_total": 159.98
}
```

---

## 🔹 View Cart

```
GET /cart/{user_id}
```

Returns full cart structure including calculated totals.

---

## 🔹 Create Order

```
POST /orders/{user_id}
```

Triggers checkout simulation.

---

# 3️⃣ Financial Module API

## 🔹 Get Stocks

```
GET /stocks
```

**Response**

```json
[
  {
    "symbol": "AAPL",
    "price": 185.34,
    "change": "+1.2%"
  }
]
```

---

## 🔹 Get Forex Pairs

```
GET /forex
```

**Response**

```json
[
  {
    "pair": "EUR/USD",
    "rate": 1.09
  }
]
```

---

# 4️⃣ Response Standards

All endpoints follow:

* JSON format
* HTTP status codes
* Structured success/error responses

### Success Pattern

```json
{
  "message": "Operation successful",
  "data": {}
}
```

### Error Pattern

```json
{
  "detail": "Resource not found"
}
```

---

# 5️⃣ Validation & Schemas

FastAPI uses Pydantic models to enforce:

* Type validation
* Required fields
* Structured request bodies
* Automatic OpenAPI documentation

Future enhancements:

* Response models
* Strict schema versioning
* API versioning (`/api/v1`)

---

# 6️⃣ Performance Considerations

Planned improvements:

* Async database calls
* Redis caching
* Pagination on `/feed` and `/products`
* Rate limiting middleware
* Optimized query indexing (future DB layer)

---

# 7️⃣ Security Expansion

Planned additions:

* JWT Authentication
* OAuth2 flows
* Protected routes
* Role-based permissions
* Request throttling

---

# 8️⃣ API Evolution Strategy

Recommended production structure:

```
/api/v1/social/
/api/v1/commerce/
/api/v1/finance/
```

This ensures:

* Backward compatibility
* Version control
* Safer iterative deployment


