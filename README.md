## 🍰 Crumb & Canvas - Where Every Creation Becomes a Sweet Masterpiece

<p align="center"> 
  <img src="./screenshot/homepage.jpg" alt="Crumb & Canvas Homepage" width="100%">
</p>

<p align="center">
  <strong>Beautiful Cakes. Memorable Moments.</strong>
  <br>
  A delightful digital experience for discovering handcrafted cakes, placing orders, and creating custom designs.
</p>

---

## 📌 About the Project

**Crumb & Canvas** is a modern, responsive cake-ordering and management website developed for a Sri Lankan custom cake business. It is designed to provide customers with a seamless and enjoyable experience when exploring cake collections, selecting products, placing orders, and requesting personalized cake designs.

The website offers a variety of customer-focused features, including cake browsing, detailed product information, shopping cart management, order placement, and custom cake enquiries. It also includes dedicated customer and administrator dashboards for managing user accounts, orders, products, and other essential operations.

Built using **React.js and Firebase**, Crumb & Canvas combines an elegant and interactive user interface with reliable authentication and cloud-based data management.

---

## ✨ Features

- 🏠 **Cake Browsing & Product Details** – Explore cake collections, product information, sizes, pricing, and customer reviews.
- 🎂 **Custom Cake Enquiries** – Request personalized cake designs, upload reference images, and submit special requirements.
- 🛒 **Cart, Checkout & Payments** – Manage cart items, select delivery or pickup, and choose available payment methods.
- 🔐 **Authentication & Customer Dashboard** – Register, log in, manage profiles, and access order history and custom enquiries.
- 📦 **Order & Delivery Management** – Manage order details, order statuses, delivery arrangements, and payment records.
- 📊 **Admin Dashboard & Management** – Manage cakes, customers, orders, messages, enquiries, notifications, and website settings.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| **Frontend** | React.js |
| **Backend Services** | Firebase |
| **Authentication** | Firebase Authentication |
| **Database** | Cloud Firestore |
| **Routing** | React Router |
| **Development Tools** | Git, GitHub |

---

## 🏗️ Application Architecture

The application follows a component-based architecture. React manages the user interface, pages, shared components, and application state, while Firebase provides authentication and cloud database services.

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
              FIREBASE       CLOUD
             AUTHENTICATION  FIRESTORE
                  |             |
                  +------+------+
                         |
                         v
                  APPLICATION DATA
```

---

## 📂 Project Structure

```text
crumb-canvas/
│
├── public/                  # Static assets and icons
├── screenshot/              # Application screenshots
│
├── src/
│   ├── admin/               # Admin dashboard and management
│   ├── customer/            # Customer dashboard
│   ├── components/          # Reusable UI components
│   ├── context/             # Authentication and cart state
│   ├── data/                # Data utilities
│   ├── firebase/            # Firebase configuration
│   ├── hooks/               # Custom React hooks
│   ├── pages/               # Application pages
│   └── styles/              # CSS stylesheets
│
├── firestore.rules          # Firestore security rules
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── .gitignore
└── README.md
```

---

## 🔥 Firebase & Data Management

Crumb & Canvas uses Firebase to support authentication and cloud-based application data management.

The application works with the following Firestore collections:

| Collection | Purpose |
|---|---|
| `products` | Cake and product information |
| `customers` | Customer account information |
| `orders` | Customer order records |
| `cakeEnquiries` | Custom cake enquiries |
| `messages` | Customer messages |
| `adminSettings` | Administrative settings |

**Firebase Authentication** handles customer account registration and login, while **Cloud Firestore** stores application data.

---

## 🎯 Project Objectives

- Develop a modern, responsive cake-ordering website.
- Enhance the cake browsing and ordering experience.
- Support personalized cake designs and custom enquiries.
- Provide secure customer authentication and account management.
- Streamline product, customer, and order management.
- Centralize administrative operations through an admin dashboard.

---

## 👩‍💻 Author

**Kavithma Herath**

### Where Every Creation Becomes a Sweet Masterpiece.

---

<p align="center">
  <strong>🍰 Crumb & Canvas</strong>
  <br>
  <em>A World of Flavour, Creativity, and Beautifully Crafted Moments.</em>
  <br><br>
</p>
