# 📚 Books World – MERN Online Bookstore

### Discover Books. Explore Stories. Shop Smarter.

A feature-rich full-stack online bookstore built using the MERN stack. Explore an interactive book catalogue, manage personalized wishlists, discover discounts, receive book recommendations, and enjoy a seamless shopping experience.

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Vite-Build_Tool-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express.js-API-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js">
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/JWT-Authentication-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT">
  <img src="https://img.shields.io/badge/Git-Version_Control-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
</p>

<p align="center">
  **📖 60+ Books &nbsp; • &nbsp; 💰 Dynamic Discounts &nbsp; • &nbsp; ❤️ Persistent Wishlist**
  <br>
  **🔎 Instant Search &nbsp; • &nbsp; 🎯 Book Recommendations &nbsp; • &nbsp; ⚙️ Admin Dashboard**
</p>

---

## 📑 Table of Contents

- [About the Project](#-about-the-project)
- [Project Highlights](#-project-highlights)
- [Features](#-features)
- [Customer Experience](#-customer-experience)
- [Admin Dashboard](#️-admin-dashboard)
- [Technology Stack](#️-technology-stack)
- [Technical Skills Demonstrated](#-technical-skills-demonstrated)
- [Project Architecture](#️-project-architecture)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Demo Accounts](#-demo-accounts)
- [API Overview](#-api-overview)
- [Discount System](#-discount-system)
- [Andhra Pradesh Delivery](#-andhra-pradesh-delivery)
- [Validation and Security](#-validation-and-security)
- [Testing](#-testing)
- [Future Enhancements](#-future-enhancements)
- [Developer](#-developer)

---

## 📚 About the Project

**Books World** is a full-stack online bookstore developed using the **MERN stack (MongoDB, Express.js, React.js, and Node.js).**

The application provides an online book-shopping experience, allowing customers to discover books, compare prices, manage wishlists, add products to their shopping carts, place orders, and view order information.

The platform combines a React-based frontend with a Node.js and Express backend, using MongoDB to store application data such as user accounts, book information, wishlists, and orders.

It also includes an administrator dashboard for managing the book catalogue, configuring discounts, managing users, and handling orders.

### 🎯 Project Objectives

- Develop a complete full-stack online bookstore.
- Create an organized and searchable book catalogue.
- Implement user authentication and role-based access.
- Synchronize wishlist information with the backend.
- Implement consistent discount and pricing calculations.
- Recommend related books based on categories and authors.
- Support delivery-location selection for Andhra Pradesh.
- Provide administrative tools for bookstore management.

---

## 🎯 Project Highlights

| Feature | Description |
|---|---|
| 📚 Book Catalogue | Browse a collection of 60+ seeded books |
| 🖼️ Book Covers | Display book-cover images |
| 🔎 Global Search | Search books by title or author |
| 💰 Discount System | Display original prices, discounts, and final prices |
| ❤️ Persistent Wishlist | Save books with backend synchronization |
| 🛒 Shopping Cart | Manage cart items and quantities |
| 🎞️ Banner Slider | Display promotions and new arrivals |
| 🎯 Recommendations | Discover related books by category and author |
| 🔐 Authentication | Registration, login, and protected routes |
| 📍 AP Delivery | Select supported Andhra Pradesh locations |
| ⚙️ Admin Dashboard | Manage books, users, discounts, and orders |
| 📦 Order Management | View orders and delivery-status information |

---

## ✨ Features

### 📖 1. Book Catalogue

The catalogue helps customers discover and explore books.

- 60+ seeded books.
- Categorized book listings.
- Book-cover images.
- Individual book details.
- Search by title or author.
- Related book recommendations.
- Consistent price and discount presentation.

### 🔎 2. Global Header Search

The search functionality is integrated into the navigation header.

- Accessible across pages.
- Search by book title or author.
- Helps users find books quickly.
- Connects book discovery with the catalogue.

### 💰 3. Transparent Discount System

Books World displays pricing information to help customers understand their savings.

- Original book price.
- Discount percentage.
- Calculated final price.
- Amount saved.
- Category-wide promotional discounts managed by administrators.

A shared price utility helps maintain consistent currency formatting and discount calculations.

### ❤️ 4. Persistent Wishlist

The wishlist allows customers to save books for future purchases.

- Interactive heart icons on book cards.
- Wishlist controls on book detail pages.
- Dedicated wishlist page.
- Backend synchronization for logged-in users.
- Move individual books to the cart.
- Add available wishlist books to the cart.

### 🎞️ 5. Homepage Banner Slider

The homepage includes an interactive promotional banner slider.

- Automatic slide transitions every five seconds.
- Previous and next navigation controls.
- Clickable pagination indicators.
- Pause-on-hover behavior.
- Promotional banners for discounts and new arrivals.
- Andhra Pradesh delivery highlights.

### 🎯 6. Recommended Books

The book details page displays related titles.

Recommendations are based on shared categories or authors, helping customers discover additional books.

Each recommendation can display:

- Book cover.
- Title and author.
- Price and discount information.
- Navigation to book details.
- Add-to-cart functionality.

### 🛒 7. Shopping Cart and Checkout

The shopping workflow includes:

- Cart item management.
- Quantity adjustments.
- Discount and savings calculations.
- Checkout with delivery-location selection.
- Order placement.
- Order history and order details.

Payment behavior depends on the implemented checkout workflow.

### 👤 8. User Profile and Navigation

The navigation header includes a profile menu with account-related links.

Depending on the user's role, the menu provides access to:

- Profile.
- Orders.
- Wishlist.
- Admin Dashboard.
- Logout.

The profile button displays the user's initials as an avatar.

### 📦 9. Order Tracking

Customers can view their previous orders and inspect individual order details.

Administrators can update order statuses through the admin interface.

---

## 🛍️ Customer Experience

The customer application is organized into dedicated pages.

| Page | Route | Description |
|---|---|---|
| Home | `/` | Banner slider, catalogue, search, and book grid |
| Book Details | `/books/:id` | Book information and recommendations |
| Wishlist | `/wishlist` | Saved books and cart actions |
| Cart | `/cart` | Items, quantities, and savings |
| Checkout | `/checkout` | Delivery location and order placement |
| Login | `/login` | User authentication |
| Register | `/register` | Account creation |
| Profile | `/profile` | Profile and password management |
| My Orders | `/orders` | Customer order history |
| Order Details | `/orders/:id` | Order information and status |

*Verify the route names against `frontend/src/App.jsx` before publishing if they differ from the routes listed above.*

---

## ⚙️ Admin Dashboard

The admin dashboard provides management tools for bookstore operations.

| Module | Purpose |
|---|---|
| Dashboard | Store analytics and statistics |
| Book Management | Add, edit, and delete books |
| Pricing Controls | Manage prices and discount percentages |
| Category Discounts | Configure category-wide promotions |
| Order Management | View orders and update delivery status |
| User Management | View and manage user accounts |

The administrator interface centralizes book catalogue management, promotional pricing, customer administration, and order processing.

Administrative operations should be protected by backend authorization.

---

## 🛠️ Technology Stack

### 🎨 Frontend

<p align="left">
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
</p>

| Technology | Purpose |
|---|---|
| React.js | Component-based user interface |
| Vite | Development server and build tooling |
| JavaScript | Frontend interactions and application logic |
| CSS3 | Responsive styling and visual design |
| Axios | HTTP requests to the backend |
| React Context API | Shared application state |

### ⚙️ Backend

<p align="left">
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT">
</p>

| Technology | Purpose |
|---|---|
| Node.js | Server-side JavaScript runtime |
| Express.js | Backend API framework |
| MongoDB | Persistent application database |
| Mongoose | Database models and data access |
| JWT | Authentication tokens |
| bcryptjs | Password hashing |
| express-validator | Request validation |
| Axios | Frontend API communication |

*Confirm the dependencies against your actual package.json files before treating this list as exhaustive.*

---

## 🧠 Technical Skills Demonstrated

### 1. Full-Stack Web Development

- Building a React frontend.
- Developing a Node.js and Express backend.
- Connecting frontend components to REST APIs.
- Organizing a full-stack application into modules.

### 2. Database Management

- Designing Mongoose models.
- Storing users, books, and orders.
- Persisting wishlist data.
- Managing data through backend controllers.

### 3. Authentication and Authorization

- User registration and login.
- JWT generation and verification.
- Password hashing.
- Protected frontend routes.
- Administrator-specific access controls.

### 4. State Management

- Shared authentication state.
- Persistent wishlist synchronization.
- Cart state and calculations.
- Reusable React context providers.

### 5. Business Logic

- Discount percentage calculations.
- Final price and savings calculations.
- Category-wide discount promotions.
- Cart and order workflows.
- Delivery-location selection.

### 6. User Experience

- Global search.
- Interactive wishlist buttons.
- Banner slider controls.
- Recommended book sections.
- Form validation and error feedback.
- Reusable loading and message components.

### 7. Development and Testing

- Backend integration testing.
- Database seeding.
- Error-handling middleware.
- Environment configuration.
- Git and GitHub version control.

---

## 🏗️ Project Architecture

Books World follows a client-server architecture. The frontend communicates with the backend through HTTP requests, while the backend processes requests and interacts with MongoDB.

```text
                 CUSTOMER / ADMIN
                        |
                        v
              +----------------------+
              |    React Frontend    |
              |----------------------|
              | Home & Book Catalogue|
              | Search & Filters     |
              | Wishlist & Cart      |
              | Checkout & Orders    |
              | Admin Dashboard      |
              +----------+-----------+
                         |
                         | Axios / HTTP
                         |
                         v
              +----------------------+
              |    Express Server    |
              |----------------------|
              | Authentication       |
              | Book Management      |
              | User Management      |
              | Wishlist Operations  |
              | Order Processing     |
              | Validation & Errors  |
              +----------+-----------+
                         |
                         | Mongoose
                         |
                         v
              +----------------------+
              |       MongoDB        |
              |----------------------|
              | Users                |
              | Books                |
              | Wishlists            |
              | Orders               |
              +----------------------+
```

### Architecture Components

| Component | Responsibility |
|---|---|
| React Frontend | Pages, navigation, interactions, and UI state |
| Axios Client | HTTP communication with the backend |
| Express Routes | Map API requests to backend operations |
| Controllers | Process requests and business logic |
| Middleware | Authentication, authorization, and validation |
| Mongoose Models | Define and access application data |
| MongoDB | Store application information |

---

## 📂 Project Structure

```text
books-world-mern/
│
├── backend/
│   ├── config/
│   │   └── db.js
│   │
│   ├── models/
│   │   ├── User.js
│   │   ├── Book.js
│   │   └── Order.js
│   │
│   ├── middleware/
│   │   ├── authMiddleware.js
│   │   ├── errorMiddleware.js
│   │   └── validate.js
│   │
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── bookController.js
│   │   ├── orderController.js
│   │   └── userController.js
│   │
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── bookRoutes.js
│   │   ├── orderRoutes.js
│   │   └── userRoutes.js
│   │
│   ├── utils/
│   │   └── generateToken.js
│   │
│   ├── seeder.js
│   ├── fetchCovers.js
│   ├── testIntegration.js
│   ├── server.js
│   └── .env.example
│
├── frontend/
│   ├── public/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── api/
│       │   └── axios.js
│       │
│       ├── utils/
│       │   ├── price.js
│       │   └── cover.js
│       │
│       ├── context/
│       │   ├── AuthContext.jsx
│       │   ├── WishlistContext.jsx
│       │   └── CartContext.jsx
│       │
│       ├── components/
│       │   ├── Navbar.jsx
│       │   ├── BannerSlider.jsx
│       │   ├── BookCard.jsx
│       │   ├── Price.jsx
│       │   ├── Loader.jsx
│       │   ├── Message.jsx
│       │   ├── ProtectedRoute.jsx
│       │   ├── AdminRoute.jsx
│       │   └── AdminTabs.jsx
│       │
│       └── pages/
│           ├── Home.jsx
│           ├── BookDetails.jsx
│           ├── Wishlist.jsx
│           ├── Cart.jsx
│           ├── Checkout.jsx
│           ├── Login.jsx
│           ├── Register.jsx
│           ├── Profile.jsx
│           ├── MyOrders.jsx
│           ├── OrderDetails.jsx
│           ├── NotFound.jsx
│           │
│           └── admin/
│               ├── Dashboard.jsx
│               ├── AdminBooks.jsx
│               ├── AdminBookForm.jsx
│               ├── AdminOrders.jsx
│               └── AdminUsers.jsx
│
├── .gitignore
└── README.md
```

*This is a documentation representation of the supplied project structure. Keep only files and folders that actually exist in your repository.*

---

## 🚀 Installation and Setup

Follow these steps to run Books World locally.

### 1. Prerequisites

Install the following:

- [Node.js](https://nodejs.org/) (version 18 or newer)
- npm
- [MongoDB Community Server](https://www.mongodb.com/try/download/community) or MongoDB Atlas
- [Git](https://git-scm.com/)

Verify your installation:

```bash
node -v
npm -v
git --version
```

### 2. Clone the Repository

```bash
git clone https://github.com/bhanusri-manukonda/books-world-mern.git

cd books-world-mern
```

### 3. Install Backend Dependencies

```bash
cd backend

npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/booksworld
JWT_SECRET=your_long_random_secret
JWT_EXPIRES_IN=30d
CLIENT_URL=http://localhost:5173
```

**Important:**

- Generate your own secure JWT secret.
- Never commit `.env` files to GitHub.
- Ensure MongoDB is running.
- Use the correct MongoDB URI for your environment.
- Add the required environment variables to your deployment platform.

### 5. Seed the Database

If your backend package.json defines the `seed` script, run:

```bash
npm run seed
```

The supplied project documentation describes a seeder intended to create:

- 60 books.
- Book-cover image references.
- An administrator account.
- A customer account.

Check the seeder before running it against a database containing data you need to preserve.

### 6. Start the Backend Server

From the backend directory:

```bash
npm run dev
```

Expected backend address:

```text
http://localhost:5000
```

### 7. Install Frontend Dependencies

Open another terminal:

```bash
cd frontend

npm install
```

### 8. Start the Frontend

```bash
npm run dev
```

Expected frontend address:

```text
http://localhost:5173
```

### 9. Open the Application

Visit:

**http://localhost:5173**

Keep both development servers running while using the application.

*The commands above assume your package.json files define the specified scripts. Check them if a command is unavailable.*

---

## 🔑 Demo Accounts

The project documentation describes seeded administrator and customer accounts.

For security, use the credentials configured in your local seeder rather than publishing development passwords in this public README.

| Account | Purpose |
|---|---|
| Administrator | Access the admin dashboard |
| Customer | Explore the customer shopping experience |

**Security reminder:** Never use development demo passwords in production.

---

## 🔌 API Overview

The backend is organized into authentication, book, order, and user route modules.

| API Module | Responsibility |
|---|---|
| Authentication | Registration, login, and token operations |
| Books | Book catalogue and book management |
| Users | User information, wishlist, and profile operations |
| Orders | Order creation, history, and status management |

### API Configuration

The frontend uses a shared Axios instance:

```text
frontend/src/api/axios.js
```

The supplied project documentation describes the Vite configuration as proxying `/api` requests to the backend on port `5000`.

### Example Request Flow

```text
React Page
    |
    v
Axios Client
    |
    v
Express Route
    |
    v
Middleware / Controller
    |
    v
Mongoose Model
    |
    v
MongoDB
```

The shared Axios client is described as attaching the JWT header when applicable.

*For exact API endpoint URLs, HTTP methods, and request parameters, refer to the actual backend route files.*

---

## 💰 Discount System

Books World uses a shared price utility to keep pricing calculations consistent.

### Pricing Information

| Field | Description |
|---|---|
| Original Price | Price before discount |
| Discount Percentage | Discount applied to the original price |
| Final Price | Price after discount |
| You Save | Difference between original and final prices |

### Discount Formula

For original price `p` and discount percentage `d`:

```text
Discount Amount = p × d / 100

Final Price = p - Discount Amount

You Save = p - Final Price
```

### Example

If a book costs ₹500 and has a 20% discount:

| Calculation | Amount |
|---|---:|
| Original Price | ₹500 |
| Discount | 20% |
| Discount Amount | ₹100 |
| Final Price | ₹400 |
| Customer Savings | ₹100 |

This is an illustrative example. Actual results depend on the application's pricing and rounding rules.

---

## 📍 Andhra Pradesh Delivery

Books World provides a delivery-location dropdown for supported Andhra Pradesh locations.

Examples include:

- Kakinada
- Rajahmundry
- Visakhapatnam
- Vijayawada
- Guntur
- Tirupati
- Nellore
- Kurnool
- Kadapa
- Anantapur

The checkout workflow uses the selected delivery location when collecting order information.

---

## 🔒 Validation and Security

Books World includes registration validation, authentication middleware, and administrator route protection.

### Registration Rules

| Field | Validation Requirement |
|---|---|
| Name | Begins with a letter and contains permitted characters |
| Email | Gmail address |
| Password | At least 8 characters, including uppercase, lowercase, number, and special character |

### Security Features

- JWT-based authentication.
- Password hashing with bcryptjs.
- Authentication middleware.
- Administrator authorization middleware.
- Request validation using express-validator.
- Centralized error-handling middleware.
- Protected frontend routes.
- Administrator-specific frontend routes.

### Production Security Checklist

- [ ] Replace the development JWT secret.
- [ ] Keep credentials out of source control.
- [ ] Verify backend authorization for protected operations.
- [ ] Validate and sanitize user input.
- [ ] Configure production CORS settings.
- [ ] Use HTTPS.
- [ ] Review token expiration and storage.
- [ ] Test password update and account-management behavior.
- [ ] Test invalid and unauthorized requests.

Verify these controls against the actual implementation before describing them as production-ready.

---

## 🧪 Testing and Validation

The project includes a backend integration-test file:

```text
backend/testIntegration.js
```

If your backend package.json defines a test script, run:

```bash
npm test
```

Run this command from the backend directory.

### Recommended Test Areas

| Area | What to Verify |
|---|---|
| Registration | Valid and invalid user details |
| Authentication | Successful login and rejected credentials |
| Authorization | Protected routes and administrator-only operations |
| Book Catalogue | Book retrieval and search |
| Pricing | Discount percentages and final prices |
| Wishlist | Add, remove, and synchronization |
| Cart | Item movement and quantity updates |
| Checkout | Delivery location and order creation |
| Order Management | Order history and status changes |
| Admin Dashboard | Book, user, and order management |

Only mark tests as successful after executing them.

---

## 🚧 Future Enhancements

Potential improvements for future versions:

- [ ] Add automated frontend component tests.
- [ ] Expand backend integration-test coverage.
- [ ] Add API documentation using OpenAPI.
- [ ] Introduce advanced book filters and sorting.
- [ ] Improve accessibility and keyboard navigation.
- [ ] Add mobile-specific UI refinements.
- [ ] Add email notifications for order updates.
- [ ] Integrate a payment gateway if required.
- [ ] Add deployment instructions and a live demo.
- [ ] Add application screenshots and a shopping walkthrough.
- [ ] Document database models and API responses.

---

## 👩‍💻 Developer

<p align="center">
  <img src="https://img.shields.io/badge/Developed%20By-Bhanusri%20Manukonda-0A66C2?style=for-the-badge" alt="Developer">
</p>

### Bhanusri Manukonda

Computer Science and Engineering Student  
Aspiring Software Developer | Full-Stack Developer

<p align="center">
  <a href="https://github.com/bhanusri-manukonda">
    <img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github" alt="GitHub">
  </a>
  <a href="https://www.linkedin.com/in/bhanusri-manukonda-2a30233b3/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn">
  </a>
  <a href="https://dulcet-semolina-aac8d1.netlify.app/">
    <img src="https://img.shields.io/badge/Portfolio-Visit-0A66C2?style=for-the-badge" alt="Portfolio">
  </a>
</p>

---

## 📌 Project Purpose

Books World demonstrates full-stack web development through an online bookstore application.

The project combines:

- React-based user interfaces.
- Node.js and Express API development.
- MongoDB data persistence.
- Authentication and authorization.
- Wishlist and cart state management.
- Discount and pricing calculations.
- Order workflows.
- Administrative operations.

It provides a practical portfolio example of building and integrating frontend and backend components into a complete web application.

---

<p align="center">
  <b>⭐ If you like Books World, consider starring this repository!</b>
  <br><br>
  <b>📚 Books World – Discover Your Next Favorite Book.</b>
  <br>
  Made with ❤️ by Bhanusri Manukonda
</p>
