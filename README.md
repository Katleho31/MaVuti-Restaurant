🍽️ VUT Eats – Campus Food Ordering System
HTML5 CSS3 JavaScript PHP MySQL Bootstrap

📖 Overview
VUT Eats is a web-based Campus Food Ordering System developed for the Vaal University of Technology (VUT) community.
The platform allows students and staff to browse menus, place online orders, and collect their meals conveniently from various campus locations.

This system was designed with usability, security, and mobile responsiveness in mind, using a full-stack approach powered by PHP, MySQL, and Bootstrap.

✨ Key Features
🛍️ Core Functionality
User Registration & Login – Secure authentication system
Menu Browsing – Categorized food items (Breakfast, Lunch, Snacks, Drinks, Healthy Options)
Shopping Cart – Add, remove, and manage item quantities with live price updates
Order Management – Checkout process with order history tracking
Responsive Design – Optimized for both desktop and mobile devices
🎯 User Experience
Click & Collect – Order online and pick up at your preferred campus location
Real-Time Order Status – Pending → In Progress → Ready for Collection
Student Features – Student number integration and verification
Multiple Payment Options – Cash, Card, or Student Credit
🏫 Campus Integration
Collection Points:

🏠 Main Cafeteria
⚙️ Engineering Café
📚 Library Kiosk
Additional Features:

Student verification through student number
Campus operating hours aligned with the academic calendar
🗂️ Project Structure
vut-eats/
├── HTML Pages/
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
│
├── Backend PHP/
│   ├── config.php
│   ├── login.php
│   ├── logout.php
│   └── contact.php
│
├── Assets/
│   ├── css/style.css
│   ├── js/main.js
│   └── img/
│
└── README.md
💻 Technology Stack
Frontend
🧩 HTML5
🎨 CSS3 & Bootstrap 5.3.3
⚙️ Vanilla JavaScript
🧰 Boxicons (icon library)
Backend
🐘 PHP (server-side logic)
🗄️ MySQL with PDO (database management)
💾 Local Storage (client-side persistence)
🧠 Core Implementations
🔐 User Authentication
// Session management with localStorage
localStorage.setItem('vut_user', JSON.stringify(userData));
localStorage.getItem('vut_user');
localStorage.removeItem('vut_user');
🛒 Shopping Cart
// Cart management
let cart = JSON.parse(localStorage.getItem('vut_cart') || '[]');
cart.push({ id, name, price, image, quantity });
localStorage.setItem('vut_cart', JSON.stringify(cart));
📦 Order Processing
// Order creation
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
Requirements
PHP-supported web server (e.g., Apache, XAMPP, WAMP)
MySQL database
Modern browser (Chrome, Firefox, Edge, Safari)
Setup Steps
Clone or download this repository:
git clone https://github.com/yourusername/vut-eats.git
Create a MySQL database (e.g., sampledb)
Update your database credentials in config.php:
$host = 'localhost';
$dbname = 'sampledb';
$username = 'root';
$password = '';
Ensure proper file permissions for PHP files
Launch your browser and navigate to the project folder
🧩 Database Schema
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) NOT NULL UNIQUE,
  email VARCHAR(100) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
🧭 Usage Flow
👩‍🎓 For Students & Staff
Register an account
Browse menu categories
Add items to your cart
Proceed to checkout and select collection point
Track your order status
Order Flow:
Browse Menu → Add to Cart → Login/Register → Checkout → Confirmation → Collection

🔒 Security Features
Encrypted passwords using password_hash()
SQL Injection prevention with PDO prepared statements
Client-side validation
Secure session management
🌍 Browser Compatibility
✅ Google Chrome
✅ Mozilla Firefox
✅ Safari
✅ Microsoft Edge
✅ Android & iOS browsers

🎨 Customization
Branding
Update brand colors in style.css
Add institution logo or contact details
Menu Management
Modify category pages to update food items, pricing, and images
