# MilkWay Hub API Documentation

## Base URL
- Development: `http://localhost:5000/api`
- Production: `https://api.milkwayhub.com/api`

## Authentication

All authenticated endpoints require a Bearer token in the Authorization header:
```
Authorization: Bearer <your_jwt_token>
```

## Error Responses

All errors follow this format:
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable error message",
    "details": "Additional error details (optional)"
  }
}
```

## Success Responses

All successful responses follow this format:
```json
{
  "success": true,
  "data": {
    // Response data
  },
  "message": "Optional success message"
}
```

## Authentication Endpoints

### POST /auth/login
Login with email and password.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": 1,
      "email": "user@example.com",
      "role": "customer",
      "name": "John Doe"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

### POST /auth/register
Register a new user.

**Request:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "phone": "+1234567890",
  "address": {
    "street": "123 Main St",
    "city": "Anytown",
    "state": "State",
    "zipCode": "12345",
    "country": "Country"
  }
}
```

## User Management Endpoints

### GET /users
Get all users (Admin only).

**Query Parameters:**
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 10)
- `role`: Filter by role (admin, customer, agent)
- `search`: Search by name or email

**Response:**
```json
{
  "success": true,
  "data": {
    "users": [...],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 50,
      "totalPages": 5
    }
  }
}
```

### GET /users/:id
Get user by ID.

### POST /users
Create new user (Admin only).

### PUT /users/:id
Update user information.

### DELETE /users/:id
Delete user (Admin only).

## Product Management Endpoints

### GET /products
Get all products with pagination.

**Query Parameters:**
- `page`: Page number
- `limit`: Items per page
- `category`: Filter by category
- `search`: Search products
- `sortBy`: Sort field (name, price, created_at)
- `sortOrder`: Sort order (asc, desc)
- `minPrice`: Minimum price filter
- `maxPrice`: Maximum price filter

**Response:**
```json
{
  "success": true,
  "data": {
    "products": [
      {
        "id": 1,
        "name": "Fresh Whole Milk",
        "description": "Farm fresh whole milk",
        "price": 60,
        "category": "milk",
        "unit": "liter",
        "stock": 100,
        "imageUrl": "https://example.com/image.jpg",
        "isActive": true,
        "createdAt": "2024-01-01T00:00:00Z"
      }
    ],
    "pagination": {...}
  }
}
```

### GET /products/:id
Get product by ID with detailed information.

### POST /products
Create new product (Admin only).

**Request:**
```json
{
  "name": "Fresh Whole Milk",
  "description": "Farm fresh whole milk from local farms",
  "price": 60,
  "category": "milk",
  "unit": "liter",
  "stock": 100,
  "minOrderQuantity": 1,
  "maxOrderQuantity": 10,
  "isActive": true,
  "tags": ["organic", "fresh", "daily"],
  "nutritionInfo": {
    "calories": 150,
    "fat": 8,
    "protein": 8,
    "calcium": "30% DV"
  }
}
```

### PUT /products/:id
Update product (Admin only).

### DELETE /products/:id
Delete product (Admin only).

### POST /products/:id/upload
Upload product image (Admin only).

**Form Data:**
- `image`: Image file (jpg, jpeg, png, gif)

## Order Management Endpoints

### GET /orders
Get orders based on user role.

**Query Parameters:**
- `status`: Filter by status
- `page`, `limit`: Pagination
- `startDate`, `endDate`: Date range
- `customerId`: Filter by customer (Admin/Agent only)

**Response:**
```json
{
  "success": true,
  "data": {
    "orders": [
      {
        "id": 1,
        "orderNumber": "MW001",
        "customerId": 1,
        "customerName": "John Doe",
        "status": "confirmed",
        "totalAmount": 180,
        "itemCount": 3,
        "deliveryDate": "2024-01-02",
        "deliveryAddress": {...},
        "items": [
          {
            "productId": 1,
            "productName": "Fresh Whole Milk",
            "quantity": 2,
            "price": 60,
            "total": 120
          }
        ],
        "createdAt": "2024-01-01T10:00:00Z"
      }
    ],
    "pagination": {...}
  }
}
```

### GET /orders/:id
Get order details.

### POST /orders
Create new order.

**Request:**
```json
{
  "items": [
    {
      "productId": 1,
      "quantity": 2
    },
    {
      "productId": 2,
      "quantity": 1
    }
  ],
  "deliveryAddress": {
    "street": "123 Main St",
    "city": "Anytown",
    "state": "State",
    "zipCode": "12345",
    "country": "Country"
  },
  "deliveryDate": "2024-01-02",
  "paymentMethod": "razorpay",
  "specialInstructions": "Leave at door"
}
```

### PUT /orders/:id/status
Update order status (Admin/Agent only).

**Request:**
```json
{
  "status": "out_for_delivery",
  "notes": "Order dispatched for delivery"
}
```

### DELETE /orders/:id
Cancel order.

## Delivery Management Endpoints

### GET /deliveries
Get deliveries for agent.

### GET /deliveries/:id
Get delivery details.

### PUT /deliveries/:id/status
Update delivery status.

**Request:**
```json
{
  "status": "delivered",
  "deliveredAt": "2024-01-02T14:30:00Z",
  "notes": "Delivered successfully",
  "customerSignature": "base64_signature",
  "location": {
    "latitude": 40.7128,
    "longitude": -74.0060
  }
}
```

### POST /deliveries/:id/location
Update delivery location (real-time tracking).

## Analytics Endpoints (Admin Only)

### GET /analytics/dashboard
Get dashboard metrics.

**Response:**
```json
{
  "success": true,
  "data": {
    "overview": {
      "totalOrders": 1250,
      "totalRevenue": 75000,
      "totalCustomers": 340,
      "avgOrderValue": 60
    },
    "todayStats": {
      "orders": 45,
      "revenue": 2700,
      "newCustomers": 8
    },
    "chartData": {
      "dailySales": [...],
      "monthlyRevenue": [...],
      "productSales": [...]
    }
  }
}
```

### GET /analytics/sales
Get sales analytics with date range.

### GET /analytics/products
Get product performance analytics.

## Status Codes

- `200` - OK
- `201` - Created
- `400` - Bad Request
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `409` - Conflict
- `422` - Unprocessable Entity
- `500` - Internal Server Error

## Rate Limiting

API requests are rate limited:
- 100 requests per 15 minutes per IP
- Authenticated users: 1000 requests per 15 minutes
- File uploads: 10 requests per minute

## WebSocket Events

Real-time updates via Socket.io:

### Client Events
- `join_room`: Join order tracking room
- `leave_room`: Leave tracking room

### Server Events
- `order_status_updated`: Order status changed
- `delivery_location_updated`: Delivery agent location
- `new_order`: New order notification (agents)

## Error Codes

| Code | Description |
|------|-------------|
| `INVALID_CREDENTIALS` | Invalid email or password |
| `USER_NOT_FOUND` | User does not exist |
| `UNAUTHORIZED` | No valid token provided |
| `FORBIDDEN` | Insufficient permissions |
| `VALIDATION_ERROR` | Request validation failed |
| `PRODUCT_OUT_OF_STOCK` | Product not available |
| `ORDER_NOT_FOUND` | Order does not exist |
| `PAYMENT_FAILED` | Payment processing failed |