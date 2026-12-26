# E-Commerce Backend API (Layered Express Architecture)

A modular **Node.js + Express 5** backend API demonstrating clean **layered architecture** (`routes → controllers → services`) and centralized error handling using a custom `AppError` class and Express error middleware.

---

## Tech Stack
- **Runtime & Framework:** Node.js, Express 5
- **Architecture:** Routes → Controllers → Services → Centralized Error Middleware (`AppError`)

---

## Project Structure

```text
├── server.js                     # Express bootstrap, route mounting & error middleware
├── routes/
│   ├── userRoutes.js             # /users endpoints
│   ├── productRoutes.js          # /products endpoints
│   └── cartRoutes.js             # /cart endpoints
├── controllers/                  # Request/response handling
├── services/                     # Business logic layer
├── middlewares/errorHandler.js   # Global Express error handler
├── utils/AppError.js             # Custom operational error class
└── VIEW/products.html            # Static HTML view served at /api/products
```

---

## Available API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/users` | Fetch all users |
| `POST` | `/users` | Create a new user |
| `GET` | `/users/:id` | Fetch user by ID |
| `GET` | `/products` | Fetch all products |
| `POST` | `/products` | Add a new product |
| `GET` | `/products/:id` | Fetch product by ID |
| `GET` | `/api/products` | Render HTML product view |
| `GET` | `/cart/:userId` | Fetch cart items for a user |
| `POST` | `/cart/:userId` | Add product to a user's cart |

---

## Running Locally

```bash
git clone git@github.com:Santosh0sky/ecommbackend.git
cd ecommbackend
npm install
npm start
```

Server starts on `http://localhost:3000`.
