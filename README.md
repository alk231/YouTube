# 🎥 YouTube Clone - Full Stack Application

A feature-rich YouTube clone built with modern web technologies. This full-stack application replicates core YouTube functionalities including video uploads, user authentication, playlists, subscriptions, comments, and more.

## ✨ Features

### User Management
- 🔐 Secure user authentication with JWT (access & refresh tokens)
- 👤 User profile management with avatar and cover image
- 🔑 Password reset via email
- 📧 Email verification system

### Video Features
- 📹 Video upload with Cloudinary integration
- 🎬 Video playback with thumbnail generation
- 👍 Like/Dislike functionality
- 💬 Comment system on videos
- 📊 Video views tracking
- 🔍 Video search and filtering

### Social Features
- 📝 Tweet/Post creation (community posts)
- ✅ Subscribe to channels
- 📑 Create and manage playlists
- 🔔 Subscription-based content feed

## 🛠️ Tech Stack

### Backend
- **Runtime:** Node.js with Express.js
- **Database:** MongoDB with Mongoose ODM
- **Authentication:** JWT (JSON Web Tokens) + bcrypt
- **File Upload:** Multer + Cloudinary
- **Email Service:** Nodemailer
- **API Features:** Pagination, aggregation pipelines

### Frontend
- **Framework:** React 19 with Vite
- **UI Library:** Material-UI (MUI) + Tailwind CSS
- **Routing:** React Router DOM v7
- **HTTP Client:** Axios
- **Notifications:** React Toastify
- **Styling:** Tailwind CSS with custom scrollbar

## 📁 Project Structure

```
YouTube/
├── Backend/
│   ├── src/
│   │   ├── controllers/    # Request handlers
│   │   ├── models/         # MongoDB schemas
│   │   ├── routes/         # API routes
│   │   ├── middlewares/    # Auth & file upload middleware
│   │   ├── utils/          # Helper functions
│   │   ├── db/             # Database connection
│   │   ├── app.js          # Express app configuration
│   │   └── index.js        # Server entry point
│   ├── public/             # Static files & uploads
│   └── .env                # Environment variables
│
└── Youtube/               # Frontend application
    ├── src/
    │   ├── components/    # React components
    │   ├── pages/         # Page components
    │   └── App.jsx        # Main app component
    ├── public/            # Static assets
    └── vite.config.js     # Vite configuration
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or Atlas)
- Cloudinary account (for media storage)
- Gmail account (for email service)

### Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/alk231/YouTube.git
cd YouTube
```

#### 2. Backend Setup

Navigate to backend directory:
```bash
cd Backend
```

Install dependencies:
```bash
npm install
```

Create `.env` file in the Backend directory:
```env
# Server Configuration
PORT=8000
CORS_ORIGIN=http://localhost:5173

# Database
MONGODB_URI=your_mongodb_connection_string

# JWT Secrets
ACCESS_TOKEN_SECRET=your_access_token_secret
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=your_refresh_token_secret
REFRESH_TOKEN_EXPIRY=10d

# Cloudinary Configuration
CLOUDINARY_CLOUD_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_key
CLOUDINARY_API_SECRET=your_cloudinary_secret

# Email Configuration
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_specific_password
FORGOT_PASSWORD_SECRET=your_forgot_password_secret
```

Start the backend server:
```bash
npm run dev    # Development mode with nodemon
# or
npm start      # Production mode
```

Backend will run on `http://localhost:8000`

#### 3. Frontend Setup

Navigate to frontend directory:
```bash
cd ../Youtube
```

Install dependencies:
```bash
npm install
```

Create `.env` file in the Youtube directory:
```env
VITE_API_URL=http://localhost:8000
```

Start the frontend:
```bash
npm run dev
```

Frontend will run on `http://localhost:5173`

## 📋 API Endpoints

### Authentication
- `POST /api/users/register` - Register new user
- `POST /api/users/login` - User login
- `POST /api/users/logout` - User logout
- `POST /api/users/refresh-token` - Refresh access token
- `POST /api/users/forgot-password` - Request password reset

### Videos
- `GET /api/videos` - Get all videos
- `POST /api/videos` - Upload new video
- `GET /api/videos/:id` - Get video by ID
- `PATCH /api/videos/:id` - Update video details
- `DELETE /api/videos/:id` - Delete video

### User Profile
- `GET /api/users/profile` - Get user profile
- `PATCH /api/users/avatar` - Update avatar
- `PATCH /api/users/cover-image` - Update cover image

### Playlists
- `POST /api/playlists` - Create playlist
- `GET /api/playlists/:id` - Get playlist
- `PATCH /api/playlists/:id` - Update playlist
- `DELETE /api/playlists/:id` - Delete playlist

### Comments & Likes
- `POST /api/comments` - Add comment
- `POST /api/likes/toggle` - Toggle like/dislike

### Subscriptions
- `POST /api/subscriptions/:channelId` - Subscribe to channel
- `GET /api/subscriptions` - Get user subscriptions

## 🔒 Security Features

- Password hashing with bcrypt
- JWT-based authentication with refresh tokens
- HTTP-only cookies for token storage
- CORS configuration
- Input validation and sanitization
- Secure file upload handling

## 🎨 Frontend Features

- Responsive design with Tailwind CSS
- Material-UI components for modern UI
- Client-side routing with React Router
- State management with React hooks
- Toast notifications for user feedback
- Custom scrollbar styling

## 📦 Database Models

- **User**: User accounts with authentication
- **Video**: Video metadata and references
- **Comment**: Video comments with nesting support
- **Like**: Like/dislike tracking
- **Playlist**: User playlists
- **Subscription**: Channel subscriptions
- **Tweet**: Community posts

## 🧪 Development

### Backend Scripts
```bash
npm run dev     # Start with nodemon (auto-reload)
npm start       # Start in production mode
```

### Frontend Scripts
```bash
npm run dev     # Start development server
npm run build   # Build for production
npm run preview # Preview production build
npm run lint    # Run ESLint
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License.

## 👨‍💻 Author

**Alok**

## 🙏 Acknowledgments

- Inspired by YouTube's functionality
- Built with modern web development best practices
- Uses industry-standard libraries and frameworks

## 📞 Support

For issues or questions, please create an issue in the GitHub repository.

---

⭐ Star this repository if you find it helpful!
