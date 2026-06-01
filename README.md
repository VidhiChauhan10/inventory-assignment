# 📦 InventoryPro — Inventory & Order Management System

A production-ready, full-stack **Inventory & Order Management System** built with **FastAPI**, **React**, **PostgreSQL**, and **Docker**.

---

## 🚀 Features

### Backend
- ✅ Product Management (CRUD + Search + Pagination)
- ✅ Customer Management (CRUD + Search + Pagination)
- ✅ Order Management (Create, View, Cancel)
- ✅ Atomic Stock Validation & Reduction (with DB transactions)
- ✅ Stock Restoration on Order Cancellation
- ✅ Dashboard Analytics API
- ✅ Low Stock Alerts
- ✅ Full Pydantic Validation (email, phone, SKU uniqueness, positive price)
- ✅ Proper HTTP Status Codes (200, 201, 400, 404, 409, 422, 500)
- ✅ Repository Pattern + Service Layer + Clean Architecture
- ✅ Alembic Database Migrations
- ✅ Global Error Handling Middleware
- ✅ Structured Logging

### Frontend
- ✅ Modern Dark UI with Glassmorphism
- ✅ Dashboard with Stats Cards & Low-Stock Alerts
- ✅ Products Page (Create/Edit/Delete/Search/Pagination)
- ✅ Customers Page (Create/Edit/Delete/Search/Pagination)
- ✅ Orders Page (Create/View/Cancel, Live Total Calculation)
- ✅ Status Filter Tabs
- ✅ Toast Notifications
- ✅ Loading Skeletons
- ✅ Fully Responsive (Mobile/Tablet/Desktop)
- ✅ TanStack Query (Caching, Mutations, Refetching)

---

## 🏗️ Architecture

```
inventory-management-system/
├── backend/
│   ├── app/
│   │   ├── api/            # FastAPI route handlers
│   │   ├── models/         # SQLAlchemy ORM models
│   │   ├── schemas/        # Pydantic request/response schemas
│   │   ├── services/       # Business logic layer
│   │   ├── repositories/   # Data access layer
│   │   ├── core/           # Config, logging
│   │   ├── database/       # DB session factory
│   │   └── main.py         # FastAPI app entrypoint
│   ├── alembic/            # Database migrations
│   ├── Dockerfile
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── pages/          # Dashboard, Products, Customers, Orders
│   │   ├── hooks/          # TanStack Query hooks
│   │   ├── services/       # Axios API service layer
│   │   ├── layouts/        # MainLayout with sidebar
│   │   ├── types/          # TypeScript interfaces
│   │   └── lib/            # Utility functions
│   ├── Dockerfile
│   └── package.json
│
├── docker-compose.yml
└── README.md
```

---

## 🐳 Docker Setup (Recommended)

### Prerequisites
- Docker Desktop installed and running

### Run the full stack
```bash
# Clone / navigate to project
cd inventory-management-system

# Copy env files
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# Start all services
docker-compose up --build
```

| Service  | URL                        |
|----------|---------------------------|
| Frontend | http://localhost:3000      |
| Backend  | http://localhost:8000      |
| API Docs | http://localhost:8000/docs |
| Database | localhost:5432             |

---

## 🛠️ Local Development Setup

### Backend

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy and configure environment
cp .env.example .env
# Edit .env with your PostgreSQL credentials

# Run database migrations
alembic upgrade head

# Start the server
uvicorn app.main:app --reload --port 8000
```

### Frontend

```bash
cd frontend

# Install dependencies
npm install

# Copy and configure environment
cp .env.example .env
# Set VITE_API_URL=http://localhost:8000

# Start dev server
npm run dev
```

---

## 📡 API Documentation

Interactive docs available at **http://localhost:8000/docs** (Swagger UI)

### Products
| Method | Endpoint                  | Description           |
|--------|---------------------------|-----------------------|
| POST   | `/api/products`           | Create product        |
| GET    | `/api/products`           | List products         |
| GET    | `/api/products/{id}`      | Get product by ID     |
| PUT    | `/api/products/{id}`      | Update product        |
| DELETE | `/api/products/{id}`      | Delete product        |
| GET    | `/api/products/stats`     | Inventory stats       |

### Customers
| Method | Endpoint                  | Description           |
|--------|---------------------------|-----------------------|
| POST   | `/api/customers`          | Create customer       |
| GET    | `/api/customers`          | List customers        |
| GET    | `/api/customers/{id}`     | Get customer by ID    |
| PUT    | `/api/customers/{id}`     | Update customer       |
| DELETE | `/api/customers/{id}`     | Delete customer       |

### Orders
| Method | Endpoint                      | Description           |
|--------|-------------------------------|-----------------------|
| POST   | `/api/orders`                 | Create order          |
| GET    | `/api/orders`                 | List orders           |
| GET    | `/api/orders/{id}`            | Get order by ID       |
| PATCH  | `/api/orders/{id}/cancel`     | Cancel order          |

### Dashboard
| Method | Endpoint           | Description           |
|--------|--------------------|-----------------------|
| GET    | `/api/dashboard`   | Aggregated stats      |

---

## 🗄️ Database Schema

```sql
products      (id, sku UNIQUE, name, description, price, stock_quantity, created_at, updated_at)
customers     (id, name, email UNIQUE, phone, address, created_at, updated_at)
orders        (id, customer_id FK, total_amount, status ENUM, created_at, updated_at)
order_items   (id, order_id FK, product_id FK, quantity, unit_price, subtotal)
```

### Order Status Flow
```
PLACED → PROCESSING → SHIPPED → DELIVERED
                ↓
           CANCELLED (stock restored)
```

---

## ☁️ Deployment Guide

### Backend → Render
1. Create a new **Web Service** on [Render](https://render.com)
2. Connect your GitHub repository
3. Set **Root Directory**: `backend`
4. Set **Build Command**: `pip install -r requirements.txt`
5. Set **Start Command**: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
6. Add environment variables from `.env.example`

### Frontend → Vercel
1. Import project on [Vercel](https://vercel.com)
2. Set **Root Directory**: `frontend`
3. Set **Build Command**: `npm run build`
4. Set **Output Directory**: `dist`
5. Add `VITE_API_URL=https://your-render-backend.onrender.com`

### Database → Neon PostgreSQL
1. Create a project on [Neon](https://neon.tech)
2. Copy the connection string
3. Set as `DATABASE_URL` in your Render backend environment variables

---

## 🔮 Future Improvements

- [ ] JWT Authentication & Role-based Access Control
- [ ] Order status update workflow (PLACED → PROCESSING → SHIPPED)
- [ ] Export orders to CSV
- [ ] Email notifications for low stock
- [ ] Product categories & tags
- [ ] Supplier management
- [ ] Batch import via CSV upload
- [ ] Advanced analytics & charts

---

## 🧰 Tech Stack

| Layer     | Technology                                    |
|-----------|-----------------------------------------------|
| Backend   | Python, FastAPI, SQLAlchemy, Alembic, Pydantic |
| Frontend  | React, TypeScript, Vite, TanStack Query, Tailwind CSS |
| Database  | PostgreSQL                                    |
| DevOps    | Docker, Docker Compose, Nginx                 |
| Deployment| Render (BE), Vercel (FE), Neon (DB)           |

---

## 📄 License

MIT License — Free for personal and commercial use.
