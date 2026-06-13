# ShopAlpha - E-Commerce Store
## CodeAlpha Internship — Task 1: Full Stack Development

### 🛍️ Project Overview
A complete e-commerce web application built with Django (Python) and HTML/CSS/JavaScript.

### ✅ Features Implemented
- **Product Listings** — Browse all products with category filtering & search
- **Product Detail Page** — Full product info with related products
- **Shopping Cart** — Add/remove items, view totals
- **Order Processing** — Checkout with shipping address, order confirmation
- **User Registration & Login** — Full authentication system
- **Admin Panel** — Manage products, categories, orders

### 🛠️ Tech Stack
- **Backend:** Django 4.x (Python)
- **Frontend:** HTML5, CSS3, JavaScript
- **Database:** SQLite (development)
- **Auth:** Django built-in authentication

### 🚀 How to Run

1. **Install dependencies:**
```bash
pip install django pillow
```

2. **Run migrations:**
```bash
python manage.py migrate
```

3. **Create superuser (admin):**
```bash
python manage.py createsuperuser
```

4. **Start the server:**
```bash
python manage.py runserver
```

5. **Open browser:** http://127.0.0.1:8000

### 🔑 Default Admin Credentials
- URL: http://127.0.0.1:8000/admin/
- Username: `admin`
- Password: `admin123`

### 📁 Project Structure
```
ecommerce_store/
├── store/               # Main app
│   ├── models.py        # Database models (Product, Cart, Order)
│   ├── views.py         # Page logic
│   ├── urls.py          # URL routes
│   └── admin.py         # Admin panel config
├── templates/store/     # HTML templates
├── static/css/          # Styling
└── manage.py
```

### 📌 Models
- **Category** — Product categories
- **Product** — Items with price, stock, description
- **Cart / CartItem** — Shopping cart per user
- **Order / OrderItem** — Completed orders

---
*Built for CodeAlpha Internship Program | GitHub: CodeAlpha_EcommerceStore*
