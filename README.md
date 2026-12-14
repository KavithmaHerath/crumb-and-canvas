# 🍰 Crumb & Canvas - Where Every Creation Becomes a Sweet Masterpiece

\<p align="center">   \<img src="./screenshot/home.jpg" alt="Crumb & Canvas - Homepage" width="100%"> \</p>

\<p align="center">   \<strong>Beautiful Cakes. Memorable Moments.\</strong>   \<br/>   An online platform for cake shopping, custom cake orders and bakery management. \</p>

---

## 📌 About the Project

**Crumb & Canvas** is a web-based online cake ordering and bakery management system developed to bring the cake shopping experience online.

The platform allows customers to explore cake collections, view product details, manage shopping carts, place orders and submit custom cake enquiries. It also provides dedicated dashboards for customers and administrators to manage accounts and bakery operations.

Built using **React.js and Firebase**, the system combines an interactive shopping experience with cloud-based authentication and data management.

## ✨ Features

- 🏠 **Interactive Homepage** – Explore featured cakes and bakery collections.
- 🛍️ **Cake Shopping** – Browse products and view detailed product information.
- 🎂 **Custom Cake Orders** – Submit enquiries for personalized cake designs.
- 🛒 **Shopping Cart** – Add products, manage quantities and review selections.
- 📦 **Order Checkout** – Submit orders with delivery or pickup details.
- 🔐 **User Authentication** – Customer registration, login and password recovery.
- 👤 **Customer Dashboard** – Access account and order-related information.
- ⭐ **Product Reviews** – View and submit customer reviews.
- 📊 **Admin Dashboard** – Manage bakery activities from a centralized interface.
- 🍰 **Cake Management** – Create, update and manage cake products.
- 👥 **Customer Management** – Access and manage customer records.
- 📋 **Order Management** – View and update customer orders.
- 📩 **Enquiry Management** – Manage custom cake enquiries and customer messages.

## 🛠️ Technology Stack

| Category              | Technologies                      |
| :-------------------- | :-------------------------------- |
| **Frontend**          | React.js, JavaScript, HTML5, CSS3 |
| **Backend Services**  | Firebase                          |
| **Authentication**    | Firebase Authentication           |
| **Database**          | Cloud Firestore                   |
| **Routing**           | React Router                      |
| **Development Tools** | Git, GitHub                       |

## 🏗️ Application Architecture

The application follows a component-based architecture. React manages the user interface, pages, shared components and application state, while Firebase provides authentication and cloud database services.

```text
              CUSTOMER / ADMIN
                     |
                     v
              REACT APPLICATION
                     |
          +----------+----------+
          |          |          |
          v          v          v
        PAGES    COMPONENTS   CONTEXT
          |          |          |
          +----------+----------+
                     |
                     v
                FIREBASE SDK
                     |
              +------+------+
              |             |
              v             v
          FIREBASE      CLOUD
         AUTHENTICATION FIRESTORE
              |             |
              +------+------+
                     |
                     v
              APPLICATION DATA
```

## 📂 Project Structure

```text
crumb-canvas/
│
├── public/          # Static assets and icons
├── screenshot/      # Application screenshots
│
├── src/
│   ├── admin/       # Admin dashboard and management
│   ├── customer/    # Customer dashboard
│   ├── components/  # Reusable UI components
│   ├── context/     # Authentication and cart state
│   ├── data/        # Data utilities
│   ├── firebase/    # Firebase configuration
│   ├── hooks/       # Custom React hooks
│   ├── pages/       # Application pages
│   └── styles/      # CSS stylesheets
│
├── firestore.rules  # Firestore security rules
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── .gitignore
└── README.md
```

## 🔥 Firebase & Data Management

Crumb & Canvas uses Firebase to support authentication and cloud-based application data management.

The application works with the following Firestore collections:

| Collection      | Purpose                      |
| :-------------- | :--------------------------- |
| `products`      | Cake and product information |
| `customers`     | Customer account information |
| `orders`        | Customer order records       |
| `cakeEnquiries` | Custom cake enquiries        |
| `messages`      | Customer messages            |
| `adminSettings` | Administrative settings      |

Firebase Authentication handles customer account registration and login, while Cloud Firestore stores application data.

## 🔄 How It Works

1. **Browse Cakes** – Explore the available cake collections.
2. **Choose Products** – View cake details and select desired products.
3. **Add to Cart** – Manage selected products and quantities.
4. **Checkout** – Enter the necessary order and delivery information.
5. **Place an Order** – Submit the order through the checkout process.
6. **Track Order Information** – Access order-related information through the customer account.
7. **Manage Operations** – Administrators manage products, customers, orders and enquiries through the admin dashboard.
---

## 🎯 Project Objectives

- Develop a user-friendly online cake ordering platform.
- Make cake browsing and purchasing more convenient.
- Provide a dedicated facility for custom cake enquiries.
- Implement customer authentication and account management.
- Simplify bakery product and order administration.
- Provide centralized management functionality for administrators.

## 👩‍💻 Author

Kavithma Herath

Where Every Creation Becomes a Sweet Masterpiece
---

\<p align="center">
&#x20; \<strong>🍰 Crumb & Canvas\</strong>
&#x20; \<br/>
&#x20; \<em>A World of Flavour, Creativity, and Beautifully Crafted Moments.\</em>
\</p>
