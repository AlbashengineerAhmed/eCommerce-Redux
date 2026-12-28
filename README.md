# E-Commerce Storefront & Admin Dashboard (React + Redux)

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel)](https://e-commerce-redux-chi.vercel.app/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Redux](https://img.shields.io/badge/Redux-State_Management-764ABC?style=for-the-badge&logo=redux&logoColor=white)](https://redux.js.org/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-UI-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)

> Arabic-first responsive e-commerce web application built with **React**, **Redux**, **React Router**, and **Axios** — featuring multi-criteria catalog filtering, cart & coupon synchronization, wishlist management, user profiles, and a role-based Admin CRUD dashboard powered by a live Node.js API.

---

## Live Links & Demo Credentials

| Resource | URL |
| :--- | :--- |
| **Live Web App** | https://e-commerce-redux-chi.vercel.app/ |
| **Backend API** | https://backend-ecommerce-test.vercel.app |

### One-Click Demo Account (Built Into `/login`)

| Role | Email | Password |
| :--- | :--- | :--- |
| **Demo Shopper** | `demo.shopper@ecommerce.com` | `Demo@123456` |

---

## Key Features

- **Product Catalog & Smart Filters:** Browse products by category, brand, price range, and keyword search with Redux state caching.
- **Cart, Coupons & Order Tracking:** Real-time shopping cart quantity updates, coupon discount code application, saved addresses, and checkout tracking.
- **Wishlist & Verified Reviews:** Save favorite products and submit product ratings/comments.
- **Role-Based Admin Dashboard:** Manage products, categories, subcategories, brands, coupons, and customer orders with protected admin routes.
- **User Account Management:** Update personal profile details, shipping addresses, and passwords cleanly.

---

## Project Structure

```text
src/
├── Api/baseURL.js         # Configured Axios instance
├── Components/            # Admin, Auth, Cart, Checkout, Products, User & Utility UI
├── hook/ & hooks/         # Custom business logic hooks (login, cart, filters, orders)
├── Page/                  # Route-level pages (Home, Shop, Cart, Login, User, Admin)
└── redux/                 # Actions, reducers, types & centralized store
```

---

## Getting Started Locally

```bash
# 1. Clone the repository
git clone https://github.com/AlbashengineerAhmed/eCommerce-Redux.git
cd eCommerce-Redux

# 2. Install dependencies
npm install

# 3. Run development server
npm start
```

---

**Author:** [Ahmed Mohamed](https://github.com/AlbashengineerAhmed) · [Portfolio](https://portfolio-v2-mocha-three.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ahmedmohamedabdelhamidali)
