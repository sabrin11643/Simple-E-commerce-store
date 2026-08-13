# CodeAlpha Task 1 — Simple E-commerce Store

This project contains CodeAlpha Task 1 Phases 1 through 4: a responsive storefront, MongoDB data models, JWT authentication, product APIs, a browser-based cart, and authenticated checkout/order creation.

## Project structure

```text
simple E-commerce store/
├── frontend/                 # Static HTML, CSS, and JavaScript storefront
│   ├── css/style.css
│   ├── js/app.js
│   └── index.html
├── backend/
│   ├── config/database.js
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── package.json
│   └── server.js
├── .env.example
└── README.md
```

## Setup

1. Install and start MongoDB locally, or create a free MongoDB Atlas cluster.
2. Copy `.env.example` to `.env` in the project root.
3. Set `MONGODB_URI` and replace `JWT_SECRET` with a long random value.
4. In a terminal, go to the backend directory and install packages:

   ```powershell
   cd backend
   npm.cmd install
   ```

5. Start the backend:

   ```powershell
   npm.cmd run dev
   ```

   The API runs at `http://localhost:5000`.

   To add or refresh the starter catalog, run `npm.cmd run seed` from `backend`.

6. Open `http://localhost:5000` in a browser. Express serves the frontend and API together.

## API endpoints

| Method | Endpoint | Access | Purpose |
| --- | --- | --- | --- |
| GET | `/api/health` | Public | Check that the API is running |
| POST | `/api/auth/register` | Public | Register a user |
| POST | `/api/auth/login` | Public | Log in and receive a JWT |
| GET | `/api/products` | Public | List products |
| GET | `/api/products/:id` | Public | Get one product |
| POST | `/api/products` | JWT | Create a product |
| PUT | `/api/products/:id` | JWT | Update a product |
| DELETE | `/api/products/:id` | JWT | Delete a product |
| POST | `/api/orders` | JWT | Create an order from cart items |
| GET | `/api/orders/my-orders` | JWT | View the current user's orders |

Orders retain the purchaser reference, a small purchaser name/email snapshot, delivery details, server-calculated prices, item quantities, payment choice/status, and the order total. Card checkout is a local simulation for this internship project; it records the final four digits only and does not charge a real card.

Send the token returned from login in an `Authorization` header for protected routes:

```text
Authorization: Bearer YOUR_JWT_TOKEN
```

### Example registration body

```json
{ "name": "Jane Doe", "email": "jane@example.com", "password": "password123" }
```

### Example product body

```json
{
  "name": "Morning Mug",
  "description": "A handmade ceramic mug.",
  "price": 18,
  "image": "☕",
  "category": "Home",
  "countInStock": 12
}
```

## Storefront

After the API is running, open `http://localhost:5000`. The frontend is served by Express and includes products, product details, authentication, cart, checkout, and an order-success screen.
