# Shophub Backend – Project Structure (Microservices)

This document describes the **backend folder structure** for Shophub, an e-commerce application built using **Django + Django REST Framework**.

---

## Git Root
```
shophub-backend/
├── services/              # Independent backend services
├── common/                # Shared utilities and helpers
├── docker/                # Docker configs for containerization
├── README.md              # Project overview
├── .gitignore             # Ignore env, pyc, DB files
└── requirements.txt       # Python dependencies
```

---

## Services

### 1. Auth Service – User authentication & management
```
auth_service/
├── shophub_auth/          # Django project for auth service
│   ├── shophub_auth/      # Configs: settings.py, urls.py, wsgi.py, asgi.py
│   ├── manage.py
│
└── accounts/              # Django app for authentication
    ├── migrations/
    ├── serializers.py
    ├── views.py
    ├── urls.py
    └── models.py
```
**Responsibilities:**  
- User signup/login (JWT)  
- Token management  
- Password reset

---

### 2. Product Service – Product catalog
```
product_service/
├── shophub_product/
└── catalog/               # App for product management
```
**Responsibilities:**  
- Product CRUD  
- Categories & Inventory  
- Search & filters

---

### 3. Cart Service – Shopping cart
```
cart_service/
├── shophub_cart/
└── cart/                  # App for cart management
```
**Responsibilities:**  
- Add/Remove/View cart items  
- Calculate cart totals

---

### 4. Order Service – Orders microservice
```
order_service/
├── shophub_order/
└── orders/                # App for orders
```
**Responsibilities:**  
- Place orders  
- Track order status  
- Maintain order history

---

### 5. Payment Service – Payment processing
```
payment_service/
├── shophub_payment/
└── payments/
```
**Responsibilities:**  
- Payment API integration (Stripe, Razorpay)  
- Payment confirmation  
- Transaction logging

---

### 6. Notification Service – Email / SMS / Push
```
notification_service/
├── shophub_notify/
└── notifications/
```
**Responsibilities:**  
- Send email notifications  
- Send SMS alerts  
- Push notifications (future)

---

## Common Folder – Shared code across services
```
common/
├── utils/                 # Helper functions, validators
├── permissions/           # Custom DRF permissions
└── mixins/                # Reusable view/mixin classes
```

---

## Docker Folder – Containerization
```
docker/
```
- Dockerfiles & docker-compose configs for independent services

---

## Summary

This **modular structure** ensures:

- **Scalability** – Each service can scale independently  
- **Maintainability** – Easy to add new features/services  
- **Isolation** – Separate databases and APIs per service  
- **Industry standard** – Similar structure used by companies like Amazon, Flipkart, and Shopify

---

> **Note:** Each service will have its **own PostgreSQL database**. Services communicate via **REST APIs** or **Message Queues** for async tasks.