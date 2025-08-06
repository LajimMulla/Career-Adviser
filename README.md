# AI-Powered Career Advisor Platform

A secure, role-based career guidance platform built with Next.js, Node.js, and SQLite. Features AI-powered recommendations, secure authentication, and comprehensive admin controls.

## 🚀 Features

### User Authentication & Security
- **Secure signup/login** with email and password
- **Password requirements**: 8+ characters, uppercase, lowercase, number, and special character
- **Password hashing** using bcrypt (12 rounds)
- **JWT authentication** with 7-day token expiration
- **Rate limiting** on login attempts (100 requests per 15 minutes)
- **Account lockout** after 5 failed login attempts (15-minute lock)
- **Session management** with token revocation

### Role-Based Access Control
- **Student Role**: 
  - Access career recommendations
  - View personalized dashboard
  - Take assessments
  - Browse career paths
  
- **Admin Role**:
  - Manage users
  - Edit platform content
  - View analytics
  - Promote users to admin (super-admin only)

### Frontend Features
- **Mobile-responsive** design with Chakra UI
- **Protected routes** with automatic redirection
- **Real-time form validation**
- **Error handling** with user-friendly messages
- **Loading states** and smooth transitions

### Backend Security
- **SQL injection prevention** with parameterized queries
- **CORS configuration** for secure cross-origin requests
- **Helmet.js** for security headers
- **Environment variable** configuration
- **Database connection pooling** (not required for SQLite)

## 📁 Project Structure

```
career-advisor-platform/
├── backend/
│   ├── src/
│   │   ├── controllers/     # Request handlers
│   │   ├── db/              # Database config & migrations
│   │   ├── middleware/      # Auth & security middleware
│   │   ├── models/          # Data models
│   │   ├── routes/          # API routes
│   │   ├── utils/           # Helper functions
│   │   ├── validators/      # Input validation
│   │   └── server.js        # Express server
│   ├── package.json
│
└── frontend/
    ├── app/                 # Next.js app directory
    │   ├── admin/           # Admin pages
    │   ├── dashboard/       # User dashboard
    │   ├── login/           # Login page
    │   ├── signup/          # Signup page
    │   └── layout.tsx       # Root layout
    ├── components/
    │   ├── auth/            # Authentication components
    │   ├── layout/          # Layout components
    │   └── protected/       # Route protection
    ├── contexts/            # React contexts
    ├── lib/                 # API client
    ├── types/               # TypeScript types
    └── package.json
```

## 🛠️ Tech Stack

### Frontend
- **Next.js 14** (App Router)
- **React 18**
- **TypeScript**
- **Chakra UI** (Component library)
- **React Hook Form** (Form handling)
- **Yup** (Schema validation)
- **Axios** (HTTP client)

### Backend
- **Node.js** with Express
- **SQLite** (Database)
- **JWT** (Authentication)
- **Bcrypt** (Password hashing)
- **Express Rate Limit** (Rate limiting)
- **Express Validator** (Input validation)
- **Helmet** (Security headers)

## 📋 Prerequisites

- Node.js 18+ 
- npm or yarn

## 🔧 Installation

### 1. Clone the repository
```bash
git clone <repository-url>
cd career-advisor-platform
```

### 2. Backend Setup

```bash
# Navigate to backend
cd backend

# Install dependencies
npm install

# (Optional) Set environment variables in a .env file if needed
```

#### Run migrations
```bash
npm run migrate
```

This will:
- Create users, admin_assignments, and sessions tables in a local SQLite database file (`career_advisor.db`)
- Set up indexes for performance
- Create a super admin account (admin@careerplatform.com / Admin@123456)

#### Start the backend server
```bash
# Development mode
npm run dev

# Production mode
npm start
```

The backend will run on `http://localhost:5000`

### 3. Frontend Setup

```bash
# Navigate to frontend
cd ../frontend

# Install dependencies
npm install

# Create .env.local file

echo "NEXT_PUBLIC_API_URL=http://localhost:5000/api" > .env.local

# Start development server
npm run dev
```

The frontend will run on `http://localhost:3000`

## 🚀 Usage

### Default Super Admin
- **Email**: admin@careerplatform.com
- **Password**: Admin@123456
- **Important**: Change this password immediately after first login

### Student Registration
1. Navigate to `/signup`
2. Enter email and password
3. Users are assigned 'student' role by default
4. Access career recommendations at `/dashboard`

### Admin Functions
1. Login with admin credentials
2. Access admin panel at `/admin/dashboard`
3. Manage users, promote to admin, edit content
4. Only super-admins can promote other users to admin

## 🔐 API Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/profile` - Get user profile

### Admin (Protected)
- `POST /api/auth/admin/promote` - Promote user to admin (super-admin only)

## 🔒 Security Features

1. **Password Security**
   - Bcrypt hashing with 12 salt rounds
   - Strong password requirements enforced
   - Password confirmation on signup

2. **Session Management**
   - JWT tokens stored in httpOnly cookies
   - Token expiration and refresh
   - Session revocation on logout

3. **Rate Limiting**
   - Login attempts limited to prevent brute force
   - Account lockout after failed attempts
   - Configurable rate limits

4. **Input Validation**
   - Email format validation
   - SQL injection prevention
   - XSS protection

5. **Protected Routes**
   - Authentication required for dashboard
   - Role-based access for admin panel
   - Automatic redirection for unauthorized access

## 📝 Environment Variables

### Backend (.env)
```env
# (Optional) Path to SQLite database file
SQLITE_DB_PATH=career_advisor.db

# Server
PORT=5000
NODE_ENV=development

# JWT
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRES_IN=7d

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100

# Admin
SUPER_ADMIN_EMAIL=admin@careerplatform.com
```

### Frontend (.env.local)
```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

## 🧪 Testing

### Test Credentials
- **Student**: Create account via signup
- **Admin**: admin@careerplatform.com / Admin@123456

### Test Scenarios
1. **Signup Flow**: Register → Auto-login → Dashboard
2. **Login Flow**: Login → Role-based redirect
3. **Failed Login**: 5 attempts → 15-minute lockout
4. **Admin Promotion**: Super-admin → Promote user
5. **Protected Routes**: Unauthorized → Login redirect

## 🚢 Production Deployment

### Backend
1. Set `NODE_ENV=production`
2. Use strong JWT_SECRET
3. Configure production server
4. Enable HTTPS
5. Set up reverse proxy (nginx)

### Frontend
1. Build for production: `npm run build`
2. Configure production API URL
3. Enable SSR/SSG as needed
4. Deploy to Vercel/Netlify/AWS

## 📚 Future Enhancements

- [ ] OAuth integration (Google, GitHub)
- [ ] Two-factor authentication
- [ ] Email verification
- [ ] Password reset functionality
- [ ] AI integration for recommendations
- [ ] Real-time notifications
- [ ] Advanced analytics dashboard
- [ ] API rate limiting per user
- [ ] Audit logging
- [ ] Data export functionality

## 🤝 Contributing

1. Fork the repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Open pull request

## 📄 License

MIT License - see LICENSE file for details

## 💬 Support

For issues or questions, please open a GitHub issue or contact support@careerplatform.com
