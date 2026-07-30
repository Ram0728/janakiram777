# 🏭 Enterprise Material Requirements Planning (MRP) Engine

> A scalable Spring Boot application that automates multi-level Bill of Materials (BOM) processing, raw material planning, inventory validation, and purchase order generation for manufacturing enterprises.

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-brightgreen)
![Maven](https://img.shields.io/badge/Maven-Build-blue)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Overview

Manufacturing companies rely on **Material Requirements Planning (MRP)** to determine the exact quantity of raw materials needed for production.

This project simulates an enterprise-grade MRP system capable of:

- Managing hierarchical Bill of Materials (BOM)
- Performing recursive BOM Explosion
- Calculating raw material demand
- Checking warehouse inventory
- Computing Net Material Requirements
- Automatically generating Purchase Orders for suppliers

The application is designed using modern Java enterprise technologies and follows layered architecture principles.

---

# 🚀 Key Features

✅ Multi-Level Bill of Materials (BOM)

✅ Recursive BOM Explosion Algorithm

✅ Inventory Availability Check

✅ Raw Material Requirement Calculation

✅ Net Requirement Planning

✅ Automatic Purchase Order Generation

✅ REST APIs

✅ Swagger API Documentation

✅ Layered Architecture

✅ Exception Handling

✅ DTO-Based API Design

---

# 🏗 System Architecture

```
                Client
                  │
             REST API
                  │
          Spring Boot Backend
                  │
 ┌────────────────────────────────┐
 │        Service Layer           │
 │  BOM Explosion Algorithm       │
 │  Requirement Planning          │
 │  Purchase Order Generator      │
 └────────────────────────────────┘
                  │
          Repository Layer
                  │
             MySQL Database
```

---

# ⚙ Tech Stack

| Technology | Purpose |
|------------|----------|
| Java 21 | Programming Language |
| Spring Boot | Backend Framework |
| Spring Data JPA | ORM |
| Hibernate | Persistence |
| MySQL | Database |
| Maven | Dependency Management |
| Swagger/OpenAPI | API Documentation |
| Lombok | Boilerplate Reduction |

---

# 📂 Project Structure

```
mrp-engine
│
├── controller
├── service
├── serviceimpl
├── repository
├── entity
├── dto
├── config
├── exception
├── util
├── resources
│     ├── application.properties
│     └── data.sql
└── pom.xml
```

---

# 👥 User Personas

## Production Planner

**Responsibilities**

- Create production orders
- Estimate material requirements
- Check inventory availability

### Workflow

1. Enter production quantity
2. System explodes BOM
3. Calculates required raw materials
4. Compares against inventory
5. Displays shortages

---

## Procurement Manager

**Responsibilities**

- Review material shortages
- Approve purchase orders

### Workflow

1. View shortage report
2. Review generated purchase orders
3. Approve supplier purchase orders

---

# 📊 Core Business Flow

```
Production Order
        │
        ▼
Retrieve BOM
        │
        ▼
Recursive BOM Explosion
        │
        ▼
Calculate Required Quantity
        │
        ▼
Check Inventory
        │
        ▼
Net Requirement
        │
        ▼
Generate Purchase Order
```

---

# 🧠 BOM Explosion Algorithm

The recursive BOM Explosion algorithm traverses every level of the product hierarchy.

Example:

```
Bicycle

├── Frame ×1
├── Wheel ×2
│     ├── Rim ×1
│     ├── Tire ×1
│     └── Tube ×1
└── Seat ×1
```

If the production order is **100 bicycles**, the algorithm recursively calculates:

- 100 Frames
- 200 Wheels
- 200 Rims
- 200 Tires
- 200 Tubes
- 100 Seats

The inventory is then checked to determine the net purchasing requirement.

---

---

# 🔧 Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/mrp-engine.git
```

---

## Navigate to Project

```bash
cd mrp-engine
```

---

## Configure Database

Update:

```
application.properties
```

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/mrp_db
spring.datasource.username=root
spring.datasource.password=your_password
```

---

## Build Project

```bash
mvn clean install
```

---

## Run Application

```bash
mvn spring-boot:run
```

Application starts at

```
http://localhost:8080
```

---

# 📚 API Documentation

Swagger UI

```
http://localhost:8080/swagger-ui/index.html
```

---

# 🧪 Sample Workflow

### Create Production Order

```
POST /api/production-orders
```

↓

System performs

- BOM Explosion
- Inventory Check
- Requirement Planning

↓

Returns

```json
{
  "requiredMaterials": [
    {
      "material": "Steel Rod",
      "required": 500,
      "available": 200,
      "purchase": 300
    }
  ]
}
```

---

# 👨‍💻 Author

**Janakiram Thota**

B.Tech | Java Full Stack Developer

---
