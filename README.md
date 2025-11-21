# Smarshtech Billing System

A comprehensive, professional hotspot billing system similar to Centipid, built with modern web technologies.

## 🚀 Features

### Customer Portal
- **Dashboard**: Real-time overview of subscriptions, usage, and billing
- **Plans**: Browse and subscribe to hotspot plans
- **Subscriptions**: Manage active subscriptions and usage
- **Invoices**: View and download invoices
- **Payments**: Payment history and methods
- **Profile**: Manage account settings

### Admin Panel
- **Admin Dashboard**: System-wide statistics and metrics
- **User Management**: View, edit, and manage users
- **Plan Management**: Create and manage billing plans
- **Subscription Management**: Monitor all subscriptions
- **Invoice Management**: Generate and manage invoices
- **Payment Management**: Process and track payments
- **Reports**: Revenue and usage analytics

## 🛠️ Technology Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: SQLite (easily switchable to PostgreSQL)
- **ORM**: Sequelize
- **Authentication**: JWT (JSON Web Tokens)
- **Security**: Helmet, bcrypt, rate limiting
- **Logging**: Winston

### Frontend
- **Framework**: React 18 with TypeScript
- **UI Library**: Material-UI v5
- **State Management**: React Query (TanStack Query)
- **Routing**: React Router v6
- **HTTP Client**: Axios
- **Build Tool**: Webpack (via Create React App)

## 📦 Installation

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Quick Start

1. **Clone or download the project**
   ```bash
   cd "C:\Users\PC\Desktop\billing system"
   ```

2. **Install dependencies**
   ```bash
   # Install backend dependencies
   npm install

   # Install frontend dependencies
   cd client
   npm install
   cd ..
   ```

3. **Initialize database**
   ```bash
   npm run init-db
   ```

4. **Start the application**
   ```bash
   npm run start-all
   ```

   This single command starts both:
   - **Backend API** on http://localhost:8000
   - **User Portal** on http://localhost:8001

## 🔑 Default Login Credentials

**Admin Account:**
- Email: `admin@hotspotbilling.com`
- Password: `admin123`

## 📂 Project Structure

```
billing system/
├── client/                 # React frontend
│   ├── public/            # Static files
│   └── src/
│       ├── components/    # Reusable components
│       ├── contexts/      # React contexts (Auth, etc.)
│       ├── pages/         # Page components
│       ├── services/      # API services
│       └── types/         # TypeScript types
├── config/                # Configuration files
├── middleware/            # Express middleware
├── models/                # Database models
├── routes/                # API routes
├── scripts/               # Utility scripts
├── utils/                 # Helper utilities
├── server.js             # Main server file
└── start-servers.js      # Unified startup script
```

## 🎨 Design System

### Color Palette
- **Primary**: #667eea (Purple-blue)
- **Secondary**: #764ba2 (Deep purple)
- **Success**: #10b981 (Green)
- **Warning**: #f59e0b (Orange)
- **Error**: #ef4444 (Red)
- **Info**: #3b82f6 (Blue)

### Typography
- **Font Family**: Inter, Roboto, Helvetica, Arial
- **Headings**: Bold (600-700 weight)
- **Body**: Regular (400-500 weight)

### Components
- Border-based cards (minimal shadows)
- Rounded corners (8-12px)
- Consistent spacing
- Hover effects on interactive elements

## 🔧 Available Scripts

### Development
- `npm run start-all` - Start both backend and frontend
- `npm run dev` - Start backend with nodemon
- `npm run client` - Start frontend only
- `npm run server` - Start backend only

### Database
- `npm run init-db` - Initialize database and create tables
- `node scripts/reset-admin-password.js` - Reset admin password
- `node scripts/activate-admin.js` - Activate admin accounts

### Production
- `npm run build` - Build frontend for production
- `npm start` - Start backend in production mode

### Docker
- `npm run docker:build` - Build Docker image
- `npm run docker:run` - Run with Docker Compose
- `npm run docker:stop` - Stop Docker containers
- `npm run docker:logs` - View Docker logs

## 🌐 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/me` - Get current user
- `POST /api/auth/verify-email` - Verify email
- `POST /api/auth/forgot-password` - Request password reset
- `POST /api/auth/reset-password` - Reset password

### Plans
- `GET /api/plans` - Get all plans
- `GET /api/plans/:id` - Get plan by ID
- `POST /api/plans` - Create plan (admin)
- `PUT /api/plans/:id` - Update plan (admin)
- `DELETE /api/plans/:id` - Delete plan (admin)

### Billing
- `POST /api/billing/subscribe` - Subscribe to a plan
- `GET /api/billing/subscriptions` - Get user subscriptions
- `GET /api/billing/invoices` - Get user invoices
- `GET /api/billing/payments` - Get user payments

### Dashboard
- `GET /api/dashboard/stats` - Get dashboard statistics
- `GET /api/dashboard/notifications` - Get notifications

### Admin
- `GET /api/admin/dashboard` - Admin dashboard stats
- `GET /api/admin/users` - Get all users
- `GET /api/admin/subscriptions` - Get all subscriptions
- `GET /api/admin/reports/revenue` - Revenue reports

## 🔐 Security Features

- **Password Hashing**: bcrypt with salt rounds
- **JWT Authentication**: Secure token-based auth
- **Rate Limiting**: Prevent brute force attacks
- **Input Validation**: Server-side validation with express-validator
- **CORS**: Configured for frontend origins
- **Helmet**: Security headers
- **Account Locking**: After failed login attempts

## 🗄️ Database Models

### User
- Authentication and profile information
- Role-based access control (customer, admin)
- Email verification
- Password reset functionality

### Plan
- Plan types (time, data, unlimited)
- Pricing and limits
- Features and restrictions
- Categories and tags

### Subscription
- User-plan relationships
- Usage tracking (data and time)
- Auto-renewal settings
- Status management

### Invoice
- Billing records
- Line items
- Payment tracking
- Due dates and reminders

### Payment
- Payment processing
- Gateway integration (Stripe ready)
- Refund handling
- Transaction history

## 🎯 Key Features

### Usage Tracking
- Real-time data usage monitoring
- Time-based usage tracking
- Session counting
- Limit enforcement

### Billing
- Automated invoice generation
- Recurring billing support
- Multiple payment methods
- Grace period handling

### Notifications
- Email notifications
- System alerts
- Billing reminders
- Usage warnings

### Reporting
- Revenue analytics
- User statistics
- Subscription metrics
- Payment tracking

## 🔄 Development Workflow

1. **Start Development Servers**
   ```bash
   npm run start-all
   ```

2. **Make Changes**
   - Backend changes trigger automatic restart (nodemon)
   - Frontend changes trigger hot reload

3. **Access Application**
   - Frontend: http://localhost:8001
   - Backend API: http://localhost:8000/api

4. **Database Changes**
   ```bash
   # Reinitialize database if needed
   npm run init-db
   ```

## 🚢 Deployment

### Environment Variables

Create a `.env` file for production:

```env
NODE_ENV=production
PORT=8000

# Database
DB_DIALECT=postgres
DB_HOST=your-db-host
DB_PORT=5432
DB_NAME=hotspot_billing
DB_USER=your-db-user
DB_PASSWORD=your-db-password

# JWT
JWT_SECRET=your-secret-key-here
JWT_EXPIRES_IN=7d

# Email (for notifications)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-email-password

# Stripe (for payments)
STRIPE_SECRET_KEY=your-stripe-secret-key
STRIPE_PUBLISHABLE_KEY=your-stripe-publishable-key

# Admin
ADMIN_EMAIL=admin@yourdomain.com
ADMIN_PASSWORD=your-secure-password
```

### Production Build

```bash
# Build frontend
cd client
npm run build
cd ..

# Start production server
NODE_ENV=production npm start
```

## 📝 License

MIT License

## 👥 Author

**Smarshtech**
- Professional Hotspot Billing Solutions

## 🆘 Troubleshooting

### Port Already in Use

If you get "EADDRINUSE" error:

```bash
# Windows
netstat -ano | findstr :8000
taskkill /PID <PID> /F

# Then restart
npm run start-all
```

### Database Issues

If you encounter database errors:

```bash
# Delete and reinitialize database
Remove-Item database.sqlite
npm run init-db
```

### Login Issues

If you can't log in:

```bash
# Reset admin password
node scripts/reset-admin-password.js
```

### Frontend Not Loading

1. Clear browser cache
2. Check if backend is running on port 8000
3. Check if frontend is running on port 8001
4. Verify `client/src/services/api.ts` has correct `baseURL`

## 🔗 Important Links

- **User Portal**: http://localhost:8001
- **API Documentation**: http://localhost:8000/api
- **Admin Panel**: http://localhost:8001/app/admin (after login as admin)

## 📱 Features Roadmap

- [ ] SMS notifications
- [ ] Multiple payment gateways
- [ ] Reseller management
- [ ] Voucher generation
- [ ] Advanced analytics
- [ ] Mobile app
- [ ] API for third-party integration
- [ ] Multi-language support
- [ ] Dark mode

## 🤝 Support

For support, email admin@smarshtech.com or create an issue in the repository.

---

**Built with ❤️ by Smarshtech**
#   b i l l i n g - s y s t e m  
 