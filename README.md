# 🍽 Food Management System  
### (Spring Core + JPA + Hibernate + Oracle | XML Configuration | Console Application)

---

## 📌 Project Overview

The **Food Management System** is a console-based enterprise application built using **Pure Spring (XML configuration)** and **JPA (Hibernate)** with **Oracle Database**.

The system manages food categories, food items, and customer orders using a proper **layered architecture** (Entity → DAO → Service → Presentation).

This project demonstrates real-world backend architecture and database interaction in a structured and scalable manner.

---

## 🏗 Architecture

The application follows a strict **Layered Architecture**:

```
Presentation Layer (Console - Main Class)
        ↓
Service Layer (Business Logic + Transactions)
        ↓
DAO Layer (Data Access via EntityManager)
        ↓
Entity Layer (JPA Mapped Classes)
        ↓
Oracle Database
```

---

## 🛠 Tech Stack

- Java  
- Spring Core (XML Based Configuration)  
- Spring ORM  
- JPA (Hibernate 5)  
- Oracle Database  
- Maven  
- Git & GitHub  

---

## 🔥 Key Features

### 📂 Category Management
- Add Category  
- View Categories  
- Delete Category  

### 🍔 Food Item Management
- Add Food Item  
- View Items by Category  
- Delete Food Item  

### 🧾 Order Management
- Place Order  
- Calculate Total Bill  

---

## 🧠 Concepts Implemented

- One-to-Many Mapping (Category → FoodItem)  
- Many-to-Many Mapping (Order ↔ FoodItem)  
- Sequence-Based ID Generation (Oracle)  
- Transaction Management (@Transactional)  
- JPQL Queries  
- Dependency Injection  
- XML-Based Spring Configuration  
- Foreign Key Relationships  
- Layered Enterprise Architecture  

---

## 🗄 Database Schema

Tables created automatically using Hibernate:

- CATEGORY  
- FOOD_ITEM  
- FOOD_ORDER  
- ORDER_FOOD (Join Table)  

Sequences:
- CATEGORY_SEQ  
- FOOD_SEQ  
- ORDER_SEQ  

---

## 🚀 How To Run

1. Clone the repository:

```
git clone https://github.com/Deepak-Kr19/Food-Management-System-Spring-JPA.git
```

2. Configure Oracle credentials inside `Spring.xml`:

```xml
<property name="username" value="your_username"/>
<property name="password" value="your_password"/>
```

3. Run:

```
FoodManagementApplication.java
```

4. Use the console menu to test functionalities.

---

## 📷 Sample Console Flow

```
===== FOOD MANAGEMENT SYSTEM =====
1. Add Category
2. View Categories
3. Add Food Item
4. View Items By Category
5. Place Order
6. Calculate Order Total
7. Delete Food Item
8. Exit
```

---

## 💡 Why This Project Is Important

This project demonstrates:

- Real enterprise backend design  
- ORM mapping with Hibernate  
- Database-driven application logic  
- Clean separation of concerns  
- Proper transaction handling  
- Production-style project structure  

---

## 👨‍💻 Author

Deepak Kumar  
BTech CSE | Java Backend Developer  
GitHub: https://github.com/Deepak-Kr19  

---

## ⭐ Future Enhancements

- REST API version using Spring Boot  
- Exception Handling with Custom Exceptions  
- DTO Layer implementation  
- Logging Framework Integration  
- Input Validation  
- UI Integration  

---

> This project is built for learning enterprise Spring development and backend architecture concepts.
