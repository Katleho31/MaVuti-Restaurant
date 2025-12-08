🍽️ VUT Eats – Campus Food Ordering System
Technologies: HTML5, CSS3, JavaScript, PHP, MySQL, Bootstrap

📖 Overview
VUT Eats is a web-based Campus Food Ordering System designed for the Vaal University of Technology (VUT).
It enables students and staff to browse menus, place online food orders, and collect meals from various campus points.
The system is built for usability, security, and mobile responsiveness using a full-stack PHP and MySQL architecture.

✨ Key Features

🛍️ Core Functionality

User Registration & Login (secure authentication)

Menu Browsing (Breakfast, Lunch, Snacks, Drinks, Healthy Options)

Shopping Cart (add/remove items, quantity updates, auto price calculation)

Order Management (checkout, confirmation, order history)

Fully Responsive Interface (desktop & mobile)

🎯 User Experience

Click & Collect ordering

Real-Time Order Status (Pending → In Progress → Ready)

Student Number Verification

Payment Options: Cash, Card, Student Credit

🏫 Campus Integration
Collection Points:

Main Cafeteria

Engineering Café

Library Kiosk

Additional Features:

Student verification

Operating hours aligned with academic calendar

🗂️ Project Structure
vut-eats/
├── HTML Pages
│ ├── index.html
│ ├── shop.html
│ ├── breakfast.html
│ ├── lunch.html
│ ├── snacks.html
│ ├── drinks.html
│ ├── healthy-options.html
│ ├── details.html
│ ├── cart.html
│ ├── checkout.html
│ ├── registration.html
│ ├── order-history.html
│ ├── contact.html
│ └── faq.html
├── Backend PHP
│ ├── config.php
│ ├── login.php
│ ├── logout.php
│ └── contact.php
├── Assets
│ ├── css/style.css
│ ├── js/main.js
│ └── img/
└── README.md

💻 Technology Stack

Frontend:

HTML5

CSS3 & Bootstrap 5.3.3

JavaScript

Boxicons

Backend:

PHP

MySQL with PDO

LocalStorage (client-side persistence)

🧠 Core Implementations

🔐 User Authentication (LocalStorage)
localStorage.setItem('vut_user', JSON.stringify(userData));
localStorage.getItem('vut_user');
localStorage.removeItem('vut_user');

🛒 Shopping Cart Logic
let cart = JSON.parse(localStorage.getItem('vut_cart') || '[]');
cart.push({ id, name, price, image, quantity });
localStorage.setItem('vut_cart', JSON.stringify(cart));

📦 Order Processing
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

⚙️ Installation & Setup

Requirements:

PHP server (XAMPP, WAMP, Apache)

MySQL database

Modern browser

Setup Steps:

Clone the project:
git clone https://github.com/yourusername/vut-eats.git

Create a MySQL database (recommended name: sampledb).

Update config.php with your database details:
$host = 'localhost';
$dbname = 'sampledb';
$username = 'root';
$password = '';

Ensure PHP file permissions are correct.

Open the project in your browser.

🧩 Database Schema (Example: Users Table)
CREATE TABLE users (
id INT AUTO_INCREMENT PRIMARY KEY,
username VARCHAR(50) NOT NULL UNIQUE,
email VARCHAR(100) NOT NULL UNIQUE,
password VARCHAR(255) NOT NULL,
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

🧭 Usage Flow

For Students & Staff:

Register an account

Browse menu categories

Add items to cart

Checkout & choose collection point

Track order status

Collect meal

Order Flow:
Browse → Add to Cart → Login/Register → Checkout → Confirmation → Collection

🔒 Security Features

Password hashing (password_hash)

PDO prepared statements (SQL injection protection)

Client-side form validation

Secure session handling

🌍 Browser Compatibility

Google Chrome

Mozilla Firefox

Safari

Microsoft Edge

Android & iOS browsers

🎨 Customization Options

Branding:

Update colors in style.css

Add logo & institution details

Menu Management:

Modify category pages to update food items, prices, and images
