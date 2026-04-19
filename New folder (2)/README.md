# PathFinder - Your Career Guidance App

PathFinder is a MERN stack web application designed to help students discover and plan their ideal career paths through personalized assessments, detailed career roadmaps, and AI-powered guidance.

## Features

- 🎓 **Multi-Step Signup** with Academic Standard and Interest Selection
- 🔍 **Career Discovery** - Searchable database of 10+ diverse careers
- 🗺️ **Detailed Roadmaps** - Timeline-based learning paths from school to professional stage
- 🧠 **Personalized Quiz** - AI-matched career recommendations based on interests
- 🤖 **PathBot AI Counselor** - Floating chatbot with contextual career advice
- 👤 **Student Profile** - Track progress, edit interests, and view quiz history
- 📊 **Progress Tracking** - Monitor skills mastery and current roadmap status

## Tech Stack

- **Frontend**: React, Tailwind CSS, Axios
- **Backend**: Node.js, Express.js, JWT Authentication
- **Database**: MongoDB
- **AI Integration**: OpenAI API
- **Styling**: Glassmorphism & Deep Space Theme (#0F172A + #10B981)

## Project Structure

```
pathfinder-app/
├── client/                    # React Frontend
│   ├── src/
│   │   ├── components/        # Reusable components
│   │   ├── pages/             # Page components
│   │   ├── data/              # Mock data
│   │   └── App.jsx
│   ├── .env
│   ├── vite.config.js
│   └── package.json
├── server/                    # Node.js Backend
│   ├── models/                # MongoDB schemas
│   ├── controllers/           # Route handlers
│   ├── routes/                # API routes
│   ├── middleware/            # Auth middleware
│   ├── .env
│   ├── server.js
│   └── package.json
└── README.md
```

## Installation & Setup

### Prerequisites
- Node.js (v16+)
- MongoDB Atlas account
- OpenAI API key

### Local Development

#### 1. Clone the Repository
```bash
git clone https://github.com/swara777/pathfinder-app.git
cd pathfinder-app
```

#### 2. Backend Setup
```bash
cd server

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Add your environment variables
# - MONGODB_URI
# - JWT_SECRET
# - OPENAI_API_KEY

# Run server
npm run dev
```

#### 3. Frontend Setup
```bash
cd ../client

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Add API URL
# VITE_API_URL=http://localhost:5000

# Run development server
npm run dev
```

Visit `http://localhost:5173` in your browser.

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/profile` - Get user profile (Private)
- `PUT /api/auth/profile` - Update profile (Private)

### Quiz
- `POST /api/quiz/submit` - Submit quiz results (Private)

### PathBot
- `POST /api/pathbot/chat` - Chat with AI counselor (Private)

## Deployment

### Frontend (Vercel)

1. Connect GitHub repository to Vercel
2. Set environment variables:
   - `VITE_API_URL` = Your backend URL
3. Deploy automatically on push

### Backend (Railway or Render)

#### Railway
1. Connect GitHub repository
2. Select Node.js
3. Add environment variables
4. Deploy

#### Render
1. Create new Web Service
2. Connect GitHub
3. Set build command: `npm install`
4. Set start command: `npm start`
5. Add environment variables
6. Deploy

## Environment Variables

### Backend (.env)
```env
PORT=5000
MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/pathfinder
JWT_SECRET=your_secret_key
OPENAI_API_KEY=your_openai_key
NODE_ENV=production
CORS_ORIGIN=https://your-frontend-url.vercel.app
```

### Frontend (.env)
```env
VITE_API_URL=https://your-backend-url.railway.app
```

## Usage

1. **Sign Up** - Create account with email, password, academic standard, and interests
2. **Explore Careers** - Browse the career library and search for specific paths
3. **View Roadmaps** - Click a career to see the detailed learning timeline
4. **Take Quiz** - Answer personalized questions to get career recommendations
5. **Chat with PathBot** - Get real-time guidance from the AI counselor
6. **Track Progress** - Monitor your journey in your student profile

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support, email support@pathfinder.app or open an issue on GitHub.

## Roadmap

- [ ] Mobile app (React Native)
- [ ] Mentor connection feature
- [ ] Video course integration
- [ ] Internship opportunities board
- [ ] Advanced analytics dashboard
- [ ] Multi-language support

## Acknowledgments

- Deep Space theme inspiration
- OpenAI for AI integration
- MongoDB for database
- Tailwind CSS for styling

---

Built with ❤️ by the PathFinder Team