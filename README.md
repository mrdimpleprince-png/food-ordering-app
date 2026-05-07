# Food Ordering Website - Zomato Like App

A modern, full-stack food ordering application similar to Zomato with **location-based restaurant discovery**.

## 🌟 Features

### 📍 Location-Based Discovery
- **Automatic GPS Detection** - Captures user's real-time location
- **Nearby Restaurants** - Shows restaurants within 5km radius
- **Geospatial Search** - MongoDB 2dsphere indexing for fast queries
- **Distance Calculation** - Accurate distance from user to restaurant

### 🏪 Restaurant Management
- Browse restaurants sorted by rating, delivery time, or distance
- View full restaurant details and menus
- Search restaurants by name or cuisine
- Filter by delivery time and ratings

### 🛒 Shopping & Checkout
- Add items to cart with quantity control
- View detailed order summary
- Multiple payment options
- Order confirmation

### 🔔 Real-Time Features
- Live order status tracking with WebSocket
- Order timeline updates
- Delivery notifications

### 💳 Payment Integration
- Stripe payment processing
- Multiple payment methods (Card, UPI, Cash)
- Secure checkout

## 🛠️ Tech Stack

### Frontend
- **React 18** with TypeScript
- **Axios** for API calls
- **Socket.io Client** for real-time updates
- **CSS3** for responsive design

### Backend
- **Node.js + Express** with TypeScript
- **MongoDB** for database
- **Mongoose** for schema validation
- **Socket.io** for real-time communication
- **JWT** for authentication

### DevOps
- **Docker** & **Docker Compose** for containerization
- **MongoDB** in Docker

## 📦 Project Structure

```
food-ordering-app/
├── frontend/                 # React frontend
│   ├── src/
│   │   ├── components/      # React components
│   │   ├── services/        # API services
│   │   ├── pages/          # Page components
│   │   ├── App.tsx         # Main app component
│   │   └── index.tsx       # Entry point
│   └── package.json
│
├── backend/                  # Express backend
│   ├── src/
│   │   ├── routes/         # API routes
│   │   ├── models/         # MongoDB models
│   │   ├── controllers/    # Route controllers
│   │   ├── middleware/     # Express middleware
│   │   └── server.ts       # Server entry point
│   └── package.json
│
├── docker-compose.yml       # Docker services
├── .env.example            # Environment variables
└── README.md
```

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ or Docker
- MongoDB (if not using Docker)

### Option 1: With Docker (Recommended)

```bash
# Clone the repository
git clone https://github.com/mrdimpleprince-png/food-ordering-app.git
cd food-ordering-app

# Start all services
docker-compose up -d

# Access the app
# Frontend: http://localhost:3000
# Backend: http://localhost:5000
# MongoDB: localhost:27017
```

### Option 2: Manual Setup

#### Backend Setup
```bash
cd backend
npm install
cp .env.example .env

# Edit .env with your MongoDB URI
# MONGODB_URI=mongodb://localhost:27017/food-ordering

npm run dev
# Server running on http://localhost:5000
```

#### Frontend Setup (New Terminal)
```bash
cd frontend
npm install
npm start
# App running on http://localhost:3000
```

## 📍 Location-Based Features

### How It Works

1. **Permission Request**: App asks for GPS location access on first load
2. **Get Coordinates**: Captures user's latitude and longitude
3. **Server Query**: Sends coordinates to backend with max distance (default 5km)
4. **Geospatial Index**: MongoDB 2dsphere index finds nearest restaurants
5. **Display Results**: Shows restaurants sorted by distance and rating

### API Endpoint

```
GET /api/restaurants/nearby?latitude=40.7128&longitude=-74.0060&maxDistance=5000
```

Response:
```json
{
  "success": true,
  "count": 15,
  "data": [
    {
      "_id": "id",
      "name": "Restaurant Name",
      "cuisines": ["Italian", "Pizza"],
      "rating": 4.5,
      "deliveryTime": 30,
      "deliveryFee": 40,
      "address": "Full Address",
      "location": {
        "type": "Point",
        "coordinates": [-74.0060, 40.7128]
      }
    }
  ]
}
```

## 🔐 Environment Variables

Create a `.env` file in the `backend` directory:

```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/food-ordering
JWT_SECRET=your-secret-key-here
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
STRIPE_SECRET_KEY=your-stripe-secret-key
GOOGLE_MAPS_API_KEY=your-google-maps-api-key
```

## 📱 Components

### Frontend Components

- **Navbar** - Navigation with cart badge
- **LocationTracker** - GPS location capture with refresh
- **RestaurantList** - Grid view with filtering options
- **RestaurantCard** - Individual restaurant display
- **Cart** - Shopping cart management
- **Checkout** - Order confirmation page
- **OrderTracking** - Real-time order status

### Backend Routes

- `GET /api/restaurants/nearby` - Find nearby restaurants
- `GET /api/restaurants/search` - Search restaurants
- `GET /api/restaurants/:id` - Get restaurant details
- `GET /api/restaurants/:id/menu` - Get menu items
- `POST /api/orders` - Create new order
- `GET /api/orders/:id` - Get order details
- `GET /api/orders/user/:userId` - Get user orders

## 🗺️ Database Models

### Restaurant
```typescript
{
  name: String
  email: String (unique)
  phone: String
  address: String
  city: String
  cuisines: [String]
  rating: Number
  deliveryTime: Number (minutes)
  deliveryFee: Number
  location: {
    type: "Point"
    coordinates: [longitude, latitude] // GeoJSON
  }
  menu: [MenuItem]
}
```

### User
```typescript
{
  name: String
  email: String (unique)
  phone: String
  addresses: [{
    label: String
    address: String
    city: String
    location: GeoJSON Point
    isDefault: Boolean
  }]
  favoriteRestaurants: [RestaurantId]
}
```

### Order
```typescript
{
  orderId: String (unique)
  userId: ObjectId
  restaurantId: ObjectId
  items: [{ menuItemId, name, price, quantity }]
  totalAmount: Number
  deliveryFee: Number
  status: "pending" | "confirmed" | "preparing" | "out_for_delivery" | "delivered"
  paymentMethod: "card" | "upi" | "cash"
  paymentStatus: "pending" | "completed" | "failed"
  estimatedDeliveryTime: Date
}
```

## 🔄 Real-Time Updates

Socket.io events for live order tracking:

```javascript
// Client
socket.emit('track-order', orderId);

// Server
socket.to(`order-${orderId}`).emit('order-status-updated', {
  status: 'preparing',
  message: 'Your order is being prepared'
});
```

## 🧪 Testing Locations

For development, test with these coordinates:

- **New York**: 40.7128, -74.0060
- **San Francisco**: 37.7749, -122.4194
- **London**: 51.5074, -0.1278

## 📊 Sample Data

To add sample restaurants to MongoDB:

```javascript
db.restaurants.insertMany([
  {
    name: "Pizza Palace",
    email: "pizza@example.com",
    phone: "1234567890",
    address: "123 Main St",
    city: "New York",
    cuisines: ["Italian", "Pizza"],
    rating: 4.5,
    deliveryTime: 30,
    deliveryFee: 40,
    minOrder: 200,
    location: {
      type: "Point",
      coordinates: [-74.0060, 40.7128]
    }
  }
])
```

## 🚀 Deployment

### Frontend (Vercel)
```bash
vercel deploy
```

### Backend (Heroku/Railway)
```bash
# Using Heroku
heroku create your-app-name
git push heroku main
```

## 📝 Future Enhancements

- [ ] Advanced search filters (price range, cuisine type)
- [ ] User reviews and ratings
- [ ] Loyalty/rewards program
- [ ] Promo codes and discounts
- [ ] Restaurant admin dashboard
- [ ] Analytics and reporting
- [ ] Mobile app (React Native)
- [ ] Push notifications
- [ ] AI-powered recommendations

## 🐛 Troubleshooting

### MongoDB Connection Error
```
Fix: Ensure MongoDB is running on localhost:27017
For Docker: docker-compose up -d mongodb
```

### CORS Error
```
Fix: Update FRONTEND_URL in .env to match your frontend URL
```

### Location Permission Denied
```
Fix: Check browser privacy settings and reload page
Ensure you're using HTTPS in production
```

### Port Already in Use
```
Fix: Change PORT in .env or kill process using that port
macOS/Linux: lsof -i :5000 | grep LISTEN | awk '{print $2}' | xargs kill -9
Windows: netstat -ano | findstr :5000
```

## 📄 License

MIT

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Support

For issues and questions, please open a GitHub issue.

---

**Made with ❤️ for food lovers!**
