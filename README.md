# QB KART Backend API

Backend API for QB KART IT Solutions website built with Node.js, Express, and MongoDB.

## Features

- ✅ Contact form handling with email notifications
- ✅ User authentication (register/login) with JWT
- ✅ Services API endpoint
- ✅ Rate limiting and security middleware
- ✅ Input validation
- ✅ CORS configuration
- ✅ Error handling

## Quick Start

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Gmail account (for email sending)

### Installation

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Set up environment variables:**
   ```bash
   cp .env.example .env
   ```

   Edit `.env` with your actual values:
   ```env
   EMAIL_USER=your-email@gmail.com
   EMAIL_PASS=your-gmail-app-password
   CONTACT_EMAIL=hello@qbkart.com
   JWT_SECRET=your-super-secret-jwt-key
   ```

4. **Start the server:**
   ```bash
   # Development mode (with auto-restart)
   npm run dev

   # Production mode
   npm start
   ```

The API will be available at `http://localhost:5000`

## API Endpoints

### Health Check
- **GET** `/api/health` - Check if API is running

### Contact Form
- **POST** `/api/contact` - Submit contact form

### Authentication
- **POST** `/api/auth/register` - Register new user
- **POST** `/api/auth/login` - User login
- **GET** `/api/auth/profile` - Get user profile (requires auth)
- **POST** `/api/auth/logout` - Logout user

### Services
- **GET** `/api/services` - Get all available services

## Email Setup

To enable email sending for contact forms:

1. Enable 2-factor authentication on your Gmail account
2. Generate an App Password: https://support.google.com/accounts/answer/185833
3. Use the App Password in the `EMAIL_PASS` environment variable

## Frontend Integration

Update your frontend JavaScript to use the API endpoints instead of localStorage for authentication and contact forms.

Example contact form submission:
```javascript
const response = await fetch('http://localhost:5000/api/contact', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify(formData)
});
```

## Security Notes

- Change the default JWT secret in production
- Use HTTPS in production
- Consider using a database instead of in-memory storage
- Implement proper password policies
- Add more comprehensive input validation

## Development

- Uses `nodemon` for development with auto-restart
- Includes CORS configuration for frontend integration
- Rate limiting to prevent abuse
- Helmet.js for security headers

## Production Deployment

Consider using services like:
- Heroku, Vercel, or Railway for hosting
- MongoDB Atlas for database
- SendGrid or Mailgun for email sending
- Redis for session storage

## License

ISC