# 🍽️ VUT Eats – Campus Food Ordering System

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" />
</p>

---

## 📖 Overview

**VUT Eats** is a web-based **Campus Food Ordering System** developed for the **Vaal University of Technology (VUT)**.
The platform enables **students and staff** to:

* Browse menus
* Place online food orders
* Collect meals at multiple campus pickup points

Designed with a focus on **usability**, **security**, and **mobile responsiveness**, the system is powered by **PHP**, **MySQL**, and **Bootstrap**.

---

## ✨ Key Features

### 🛍️ Core Functionality

* **User Registration & Login** — secure authentication
* **Menu Browsing** — Breakfast, Lunch, Snacks, Drinks, Healthy Options
* **Shopping Cart** — add/remove items, update quantity, real‑time price calculation
* **Order Management** — checkout, confirmation, order history
* **Fully Responsive UI** — optimized for desktop and mobile

### 🎯 User Experience

* Click‑and‑Collect ordering
* Real‑Time Order Status (Pending → In Progress → Ready)
* Student Number Verification
* Payment Methods: **Cash, Card, Student Credit**

### 🏫 Campus Integration

Collection Points:

* Main Cafeteria
* Engineering Café
* Library Kiosk

Additional:

* Operating hours aligned to academic calendar
* Student verification

---

## 🗂️ Project Structure

```
vut-eats/
├── HTML Pages
│   ├── index.html
│   ├── shop.html
│   ├── breakfast.html
│   ├── lunch.html
│   ├── snacks.html
│   ├── drinks.html
│   ├── healthy-options.html
│   ├── details.html
│   ├── cart.html
│   ├── checkout.html
│   ├── registration.html
│   ├── order-history.html
│   ├── contact.html
│   └── faq.html
├── Backend PHP
│   ├── config.php
│   ├── login.php
│   ├── logout.php
│   └── contact.php
├── Assets
│   ├── css/style.css
│   ├── js/main.js
│   └── img/
└── README.md
```

---

## 💻 Technology Stack

### **Frontend**

* HTML5
* CSS3 + Bootstrap 5
* JavaScript
* Boxicons

### **Backend**

* PHP
* MySQL (PDO)
* LocalStorage (client-side persistence)

---

## 🧠 Core Implementations

### 🔐 User Authentication (LocalStorage)

```
localStorage.setItem('vut_user', JSON.stringify(userData));
localStorage.getItem('vut_user');
localStorage.removeItem('vut_user');
```

### 🛒 Shopping Cart Logic

```
let cart = JSON.parse(localStorage.getItem('vut_cart') || '[]');
cart.push({ id, name, price, image, quantity });
localStorage.setItem('vut_cart', JSON.stringify(cart));
```

### 📦 Order Processing

```
const newOrder = {
  orderId: Date.now(),
  userEmail: user.email,
  items: cart,
  total,
  date: new Date().toISOString(),
  status: "Pending",
  collectionPoint,
  studentNumber,
  paymentMethod
};
```

---

## ⚙️ Installation & Setup

### **Requirements**

* PHP Server (XAMPP / WAMP / Apache)
* MySQL Database
* Modern Browser

### **Setup Steps**

1. Clone the project:

```
git clone https://github.com/yourusername/vut-eats.git
```

2. Create a MySQL database (recommended: `sampledb`).
3. Update **config.php**:

```
$host = 'localhost';
$dbname = 'sampledb';
$username = 'root';
$password = '';
```

4. Ensure PHP file permissions are correct.
5. Run the project in your browser.

---

## 🧩 Database Schema Example

### **Users Table**

```
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) NOT NULL UNIQUE,
  email VARCHAR(100) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🧭 Usage Flow

### For Students & Staff

1. Register an account
2. Browse menu
3. Add items to cart
4. Checkout & choose collection point
5. Track order status
6. Collect meal

**Order Flow:** Browse → Cart → Login/Register → Checkout → Confirmation → Collection

---

## 🔒 Security Features

* Password hashing (`password_hash`)
* PDO prepared statements
* Client‑side validation
* Secure session handling

---

## 🌍 Browser Compatibility

* Chrome
* Firefox
* Safari
* Edge
* Android/iOS Browsers

---

## 🎨 Customization

### **Branding:**

* Edit colors in *style.css*
* Add logo, institution info

### **Menu Management:**

* Update food items, images, and prices in category pages

---

⭐ *Feel free to fork, clone, or contribute!*
