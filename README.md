# MilkWay Hub Backend API

A comprehensive Node.js backend API built with Express.js and TypeScript for the MilkWay Hub milk delivery application.

## Overview

This backend API serves three main portals:
- **Admin Portal**: User management, product management, order tracking, analytics
- **Customer Portal**: Product browsing, order placement, order tracking
- **Agent Portal**: Delivery management, route optimization, performance tracking

## Tech Stack

- **Framework**: Express.js 4.19.2
- **Language**: TypeScript
- **Database**: PostgreSQL with connection pooling
- **Authentication**: JWT tokens with role-based access control
- **File Upload**: Multer for product images
- **Email**: Nodemailer for notifications
- **Real-time**: Socket.io for live updates
- **Payment**: Razorpay integration
- **Caching**: Redis for session management
- **API Documentation**: Auto-generated with Swagger

## Architecture

### Directory Structure
```
src/
├── controllers/          # Request handlers
│   ├── auth.controller.ts
│   ├── user.controller.ts
│   ├── product.controller.ts
│   ├── order.controller.ts
│   └── delivery.controller.ts
├── middleware/           # Custom middleware
│   ├── auth.middleware.ts
│   ├── validation.middleware.ts
│   └── upload.middleware.ts
├── models/              # Data models and database interactions
│   ├── base.model.ts
│   ├── user.model.ts
│   ├── product.model.ts
│   └── order.model.ts
├── routes/              # API route definitions
│   ├── auth.routes.ts
│   ├── user.routes.ts
│   ├── product.routes.ts
│   └── order.routes.ts
├── services/            # Business logic
│   ├── auth.service.ts
│   ├── email.service.ts
│   ├── payment.service.ts
│   └── notification.service.ts
├── utils/               # Helper functions
│   ├── database.ts
│   ├── validators.ts
│   └── constants.ts
├── types/               # TypeScript type definitions
│   └── index.ts
└── app.ts              # Application entry point
```

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration
- `POST /api/auth/logout` - User logout
- `POST /api/auth/refresh` - Refresh JWT token
- `POST /api/auth/forgot-password` - Password reset request
- `POST /api/auth/reset-password` - Reset password

### Users Management
- `GET /api/users` - Get all users (admin only)
- `GET /api/users/:id` - Get user by ID
- `POST /api/users` - Create new user (admin only)
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user (admin only)
- `GET /api/users/profile` - Get current user profile

### Products Management
- `GET /api/products` - Get all products (with pagination)
- `GET /api/products/:id` - Get product by ID
- `POST /api/products` - Create product (admin only)
- `PUT /api/products/:id` - Update product (admin only)
- `DELETE /api/products/:id` - Delete product (admin only)
- `POST /api/products/:id/upload` - Upload product image

### Orders Management
- `GET /api/orders` - Get orders (filtered by user role)
- `GET /api/orders/:id` - Get order details
- `POST /api/orders` - Create new order
- `PUT /api/orders/:id/status` - Update order status
- `DELETE /api/orders/:id` - Cancel order
- `GET /api/orders/:id/tracking` - Get order tracking info

### Delivery Management
- `GET /api/deliveries` - Get deliveries for agent
- `GET /api/deliveries/:id` - Get delivery details
- `PUT /api/deliveries/:id/status` - Update delivery status
- `POST /api/deliveries/:id/location` - Update delivery location
- `GET /api/deliveries/routes` - Get optimized routes

### Analytics (Admin Only)
- `GET /api/analytics/dashboard` - Dashboard metrics
- `GET /api/analytics/sales` - Sales analytics
- `GET /api/analytics/users` - User analytics
- `GET /api/analytics/products` - Product performance

## Features

### Authentication & Authorization
- JWT-based authentication
- Role-based access control (admin, customer, agent)
- Secure password hashing with bcrypt
- Refresh token mechanism
- Session management with Redis

### Database Integration
- PostgreSQL with connection pooling
- Structured query builder
- Database migrations and seeding
- Transaction support for complex operations

### File Management
- Image upload for products
- File type validation
- Image optimization and resizing
- Cloud storage integration ready

### Real-time Features
- Socket.io for live order updates
- Real-time delivery tracking
- Push notifications for status changes
- Live chat support system

### Payment Processing
- Razorpay payment gateway integration
- Secure payment processing
- Subscription management
- Refund handling

### Email Notifications
- Welcome emails for new users
- Order confirmation emails
- Delivery notifications
- Password reset emails

## Environment Variables

Create a `.env` file with the following variables:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=milkway_hub
DATABASE_USER=your_db_user
DATABASE_PASSWORD=your_db_password

# JWT
JWT_SECRET=your_jwt_secret_key
JWT_REFRESH_SECRET=your_refresh_secret_key
JWT_EXPIRES_IN=24h
JWT_REFRESH_EXPIRES_IN=7d

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your_redis_password

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password

# Payment Gateway
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret

# File Upload
UPLOAD_PATH=./uploads
MAX_FILE_SIZE=5000000

# External APIs
GOOGLE_MAPS_API_KEY=your_google_maps_key
```

## Installation & Setup

1. **Clone the repository**
```bash
git clone <repository-url>
cd milkway-hub-backend
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. **Set up the database**
```bash
# Run database migrations
npm run db:migrate

# Seed the database with sample data
npm run db:seed
```

5. **Start the development server**
```bash
npm run dev
```

## Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build the application for production
- `npm start` - Start production server
- `npm run test` - Run test suite
- `npm run lint` - Run ESLint
- `npm run db:migrate` - Run database migrations
- `npm run db:seed` - Seed database with sample data

## API Documentation

Once the server is running, visit:
- Development: `http://localhost:5000/api-docs`
- Production: `https://your-domain.com/api-docs`

## Security Features

- CORS configuration for cross-origin requests
- Helmet.js for security headers
- Rate limiting to prevent abuse
- Input validation and sanitization
- SQL injection prevention
- XSS protection
- CSRF protection

## Error Handling

The API implements comprehensive error handling with:
- Structured error responses
- HTTP status codes
- Error logging
- Validation error messages
- Custom error classes

## Testing

The application includes:
- Unit tests for all models and services
- Integration tests for API endpoints
- Mock data for testing
- Test database setup

Run tests with:
```bash
npm test
```

## Deployment

### Production Setup
1. Set `NODE_ENV=production`
2. Configure production database
3. Set up Redis instance
4. Configure SMTP for emails
5. Set up SSL certificates
6. Use PM2 for process management

### Docker Support
```bash
# Build Docker image
docker build -t milkway-backend .

# Run with Docker Compose
docker-compose up
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support, email support@milkwayhub.com or join our Slack channel.