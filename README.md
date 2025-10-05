# Restaurant Web Application - MERN Stack

A full-stack restaurant web application built with the MERN (MongoDB, Express, React, Node.js) stack. This production-ready application allows users to browse menus, place orders, make payments, and includes an admin dashboard for managing the restaurant operations.

## 🚀 Features

### User Features
- ✅ User registration and authentication with JWT
- ✅ Browse menu items with filters (category, dietary preferences)
- ✅ Add items to cart
- ✅ Place orders
- ✅ Secure payment processing with Stripe
- ✅ Order history and tracking
- ✅ User profile management

### Admin Features
- ✅ Admin dashboard with statistics
- ✅ Manage menu items (Create, Read, Update, Delete)
- ✅ Manage orders and update order status
- ✅ View all users
- ✅ Revenue tracking

### Security Features
- ✅ JWT-based authentication
- ✅ Password hashing with bcrypt
- ✅ Input validation
- ✅ Rate limiting
- ✅ Helmet for security headers
- ✅ CORS configuration

## 📋 Prerequisites

Before running this application, make sure you have the following installed:

- Node.js (v14 or higher)
- MongoDB (local or MongoDB Atlas account)
- npm or yarn
- Stripe account (for payment processing)

## 🛠️ Installation

### 1. Clone the repository or navigate to the project directory

```bash
cd "a:\codes\restaurant web"
```

### 2. Install backend dependencies

```bash
npm install
```

### 3. Install frontend dependencies

```bash
cd client
npm install
cd ..
```

### 4. Environment Setup

Create a `.env` file in the root directory:

```bash
cp .env.example .env
```

Edit the `.env` file with your configuration:

```env
PORT=5000
NODE_ENV=development

# Database - Use local MongoDB or MongoDB Atlas
MONGODB_URI=mongodb://localhost:27017/restaurant-db
# For MongoDB Atlas:
# MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/restaurant-db

# JWT Configuration
JWT_SECRET=your_super_secret_jwt_key_here
JWT_EXPIRE=7d

# Stripe Payment
STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key
STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key

# Client URL
CLIENT_URL=http://localhost:3000
```

### 5. MongoDB Setup

**Option A: Local MongoDB**
- Install MongoDB locally
- Start MongoDB service
- The app will connect to `mongodb://localhost:27017/restaurant-db`

**Option B: MongoDB Atlas (Recommended for production)**
1. Create a free account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Get your connection string
4. Update `MONGODB_URI` in `.env` file

### 6. Stripe Setup

1. Create a free account at [Stripe](https://stripe.com)
2. Get your test API keys from the Stripe Dashboard
3. Update `STRIPE_SECRET_KEY` and `STRIPE_PUBLISHABLE_KEY` in `.env`

## 🚀 Running the Application

### Development Mode

**Run backend and frontend concurrently:**
```bash
npm run dev
```

**Or run them separately:**

Backend (from root directory):
```bash
npm run server
```

Frontend (from client directory):
```bash
cd client
npm start
```

The application will be available at:
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

## 📦 Production Deployment

### Build the frontend

```bash
cd client
npm run build
cd ..
```

### Set environment to production

Update `.env`:
```env
NODE_ENV=production
```

### Start the production server

```bash
npm start
```

Or use PM2 for process management:

```bash
npm install -g pm2
pm2 start server.js --name restaurant-app
pm2 save
pm2 startup
```

## 📁 Project Structure

```
restaurant-web/
├── client/                 # React frontend
│   ├── public/
│   └── src/
│       ├── components/     # Reusable components
│       ├── context/        # React Context (Auth, Cart)
│       ├── pages/          # Page components
│       └── App.js
├── models/                 # Mongoose models
│   ├── User.js
│   ├── MenuItem.js
│   └── Order.js
├── routes/                 # Express routes
│   ├── auth.js
│   ├── menu.js
│   ├── order.js
│   ├── payment.js
│   └── admin.js
├── middleware/             # Custom middleware
│   ├── auth.js
│   └── validation.js
├── server.js               # Express server
├── package.json
└── .env
```

## 🔑 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/updateprofile` - Update user profile

### Menu
- `GET /api/menu` - Get all menu items
- `GET /api/menu/:id` - Get single menu item
- `GET /api/menu/category/:category` - Get items by category

### Orders
- `POST /api/order` - Create new order (Private)
- `GET /api/order/history` - Get user order history (Private)
- `GET /api/order/:id` - Get order by ID (Private)
- `PUT /api/order/:id/cancel` - Cancel order (Private)

### Payment
- `POST /api/payment/create-payment-intent` - Create Stripe payment intent (Private)
- `POST /api/payment/confirm` - Confirm payment (Private)
- `GET /api/payment/config` - Get Stripe publishable key

### Admin
- `POST /api/admin/menu` - Create menu item (Admin)
- `PUT /api/admin/menu/:id` - Update menu item (Admin)
- `DELETE /api/admin/menu/:id` - Delete menu item (Admin)
- `GET /api/admin/orders` - Get all orders (Admin)
- `PUT /api/admin/orders/:id/status` - Update order status (Admin)
- `GET /api/admin/users` - Get all users (Admin)
- `GET /api/admin/stats` - Get dashboard statistics (Admin)

## 👤 Default Admin Account

To create an admin account, first register a normal user, then update the user's role in MongoDB:

```javascript
// In MongoDB shell or Compass
db.users.updateOne(
  { email: "admin@example.com" },
  { $set: { role: "admin" } }
)
```

## 🧪 Testing Payment

Use Stripe test cards:
- Card Number: `4242 4242 4242 4242`
- Expiry: Any future date
- CVC: Any 3 digits
- ZIP: Any 5 digits

## 🌐 Deployment Options

### Heroku
```bash
heroku create your-app-name
heroku config:set NODE_ENV=production
heroku config:set MONGODB_URI=your_mongodb_uri
# Set other environment variables
git push heroku main
```

### Vercel/Netlify (Frontend) + Heroku/Railway (Backend)
1. Deploy backend to Heroku/Railway
2. Deploy frontend to Vercel/Netlify
3. Update API base URL in frontend

### AWS/DigitalOcean
1. Set up EC2 instance or Droplet
2. Install Node.js and MongoDB
3. Clone repository
4. Set up PM2 for process management
5. Configure Nginx as reverse proxy

## 📝 Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `PORT` | Server port | No (default: 5000) |
| `NODE_ENV` | Environment (development/production) | No |
| `MONGODB_URI` | MongoDB connection string | Yes |
| `JWT_SECRET` | Secret key for JWT | Yes |
| `JWT_EXPIRE` | JWT expiration time | No (default: 7d) |
| `STRIPE_SECRET_KEY` | Stripe secret key | Yes |
| `STRIPE_PUBLISHABLE_KEY` | Stripe publishable key | Yes |
| `CLIENT_URL` | Frontend URL for CORS | No |

## 🐛 Troubleshooting

**MongoDB Connection Error:**
- Ensure MongoDB is running
- Check connection string in `.env`
- For Atlas, whitelist your IP address

**Stripe Payment Not Working:**
- Verify Stripe keys are correct
- Use test cards in development
- Check Stripe webhook configuration for production

**Port Already in Use:**
```bash
# Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# Linux/Mac
lsof -ti:5000 | xargs kill -9
```

## 📄 License

This project is licensed under the ISC License.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Support

For support, email support@restaurant.com or create an issue in the repository.

## 🎯 Future Enhancements

- [ ] Real-time order tracking with Socket.io
- [ ] Email notifications
- [ ] SMS notifications
- [ ] Reviews and ratings
- [ ] Loyalty program
- [ ] Multiple restaurant locations
- [ ] Advanced search and filters
- [ ] Scheduled orders
- [ ] Dark mode

---

Built with ❤️ using MERN Stack
