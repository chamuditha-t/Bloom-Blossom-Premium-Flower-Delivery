# Bloom & Blossom – Premium Flower Delivery 🌸

A comprehensive e-commerce web application for premium flower delivery services, built with **Java Servlets**, **Hibernate**, and **MySQL**.

---

## 🌸 Project Overview

Bloom & Blossom is a full-featured online flower shop that provides customers with a seamless shopping experience for premium flower arrangements. The platform includes both customer-facing features and administrative tools for managing the business.

---

## ✨ Features

### Customer Features
- Browse flower arrangements and bouquets
- User authentication: Sign up, sign in, and account verification
- Shopping cart: Add/remove items, update quantities
- Wishlist: Save favorite products for later
- Checkout process with payment integration
- Order tracking: View order history and status
- Product search
- User account management

### Admin Features
- Admin dashboard
- Product and inventory management
- Order processing and tracking
- Analytics and reporting
- User management

---

## 🏗️ Technology Stack

- **Backend:** Java Servlets  
- **ORM:** Hibernate  
- **Database:** MySQL  
- **Frontend:** HTML5, CSS3, JavaScript  
- **Build Tool:** Apache Ant  
- **Server:** GlassFish  
- **Architecture:** MVC Pattern  

---

## 📁 Project Structure
Flowers/
├── build.xml # Ant build configuration
├── src/
│ ├── java/
│ │ ├── controller/ # Servlet controllers
│ │ ├── hibernate/ # Entity classes
│ │ ├── model/ # Business logic models
│ │ └── hibernate.cfg.xml # Hibernate configuration
│ └── conf/
│ └── MANIFEST.MF
├── web/ # Web resources
│ ├── *.html # HTML pages
│ ├── assets/
│ │ ├── css/
│ │ ├── js/
│ │ └── images/
│ ├── product-images/
│ └── WEB-INF/
│ ├── glassfish-web.xml
│ ├── classes/
│ └── lib/
├── lib/ # External libraries
└── nbproject/ # NetBeans project files

---

## 🔧 Setup Instructions

### Prerequisites
- Java Development Kit (JDK) 8 or higher
- MySQL Server
- GlassFish Server
- Apache Ant
- NetBeans IDE (recommended)

### Database Setup
1. Create a MySQL database named `flowers`.
2. Update database connection in `src/java/hibernate.cfg.xml`:
```xml
<property name="hibernate.connection.url">jdbc:mysql://localhost:3306/flowers?useSSL=false</property>
<property name="hibernate.connection.username">your_username</property>
<property name="hibernate.connection.password">your_password</property>
