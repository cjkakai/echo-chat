# Fullstack Chat App

A real-time chat application built with the MERN stack and Socket.IO.

## Features

- **Real-time messaging** with Socket.IO
- **User authentication** (signup/login/logout)
- **Online status** tracking
- **Image sharing** via Cloudinary
- **Profile management** with custom avatars
- **Responsive design** with Tailwind CSS
- **Multiple themes** support

## Tech Stack

### Backend
- Node.js & Express
- MongoDB with Mongoose
- Socket.IO for real-time communication
- JWT for authentication
- Cloudinary for image uploads
- bcryptjs for password hashing

### Frontend
- React with Vite
- Zustand for state management
- Socket.IO client
- Axios for API calls
- Tailwind CSS with DaisyUI
- React Router for navigation

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MongoDB database
- Cloudinary account (for image uploads)

### Installation

1. Clone the repository
```bash
git clone <your-repo-url>
cd fullstack-Chat-App
```

2. Install dependencies
```bash
npm run build
```

3. Set up environment variables

**Backend** - Create `backend/.env`:
```env
NODE_ENV=development
PORT=5001
JWT_SECRET=your_jwt_secret_here
MONGODB_URI=your_mongodb_connection_string_here
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

**Frontend** - Create `frontend/.env`:
```env
VITE_API_URL=http://localhost:5001
```

4. Start the development servers

**Backend:**
```bash
cd backend
npm run dev
```

**Frontend:**
```bash
cd frontend
npm run dev
```

5. Open your browser and navigate to `http://localhost:5173`

## Project Structure

```
fullstack-Chat-App/
├── backend/
│   ├── src/
│   │   ├── controllers/     # Route controllers
│   │   ├── lib/            # Database, socket, utilities
│   │   ├── middleware/     # Authentication middleware
│   │   ├── models/         # MongoDB models
│   │   ├── routes/         # API routes
│   │   └── index.js        # Server entry point
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── pages/          # Page components
│   │   ├── store/          # Zustand stores
│   │   ├── lib/            # Utilities and configs
│   │   └── App.jsx         # Main app component
│   └── package.json
└── package.json            # Root package.json
```

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/check` - Check authentication status
- `PUT /api/auth/profile` - Update user profile

### Messages
- `GET /api/messages/users` - Get all users for sidebar
- `GET /api/messages/:id` - Get messages with specific user
- `POST /api/messages/send/:id` - Send message to user

## Deployment

The app is configured for deployment on:
- **Backend**: Render (see `backend/render.yaml`)
- **Frontend**: Vercel or similar static hosting

Update the environment variables in your deployment platform with your production values.

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License.
