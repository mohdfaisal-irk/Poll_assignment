# Real-Time Poll Rooms

A full-stack web application for creating polls, sharing them with others, and watching results update in real-time. Built with React, Node.js, Express, MongoDB, and Socket.IO.

![Poll Rooms Demo](https://via.placeholder.com/800x400?text=Poll+Rooms+Demo)

## Features

- **Poll Creation**: Create polls with a question and multiple options
- **Shareable Links**: Each poll gets a unique link for easy sharing
- **Real-Time Results**: Watch votes come in live with Socket.IO
- **Anti-Abuse Protection**: Dual-layer voting restrictions (IP-based + browser-based voter ID)
- **Mobile Responsive**: Clean, modern UI that works on all devices
- **Vote Visualization**: Animated progress bars showing vote percentages

## Tech Stack

### Frontend
- React 18+ with TypeScript
- Vite for fast development and building
- Tailwind CSS for styling
- shadcn/ui components
- Socket.IO Client for real-time updates

### Backend
- Node.js with Express
- MongoDB with Mongoose ODM
- Socket.IO for WebSocket connections
- CORS configured for cross-origin requests

## Project Structure

```
poll-rooms/
├── backend/                  # Node.js/Express backend
│   ├── src/
│   │   ├── controllers/      # Route controllers
│   │   ├── middleware/       # Express middleware
│   │   ├── models/           # Mongoose schemas
│   │   ├── routes/           # API routes
│   │   └── utils/            # Utility functions
│   ├── config/               # Configuration files
│   ├── server.js             # Main server entry
│   ├── package.json
│   └── .env.example          # Environment variables template
├── src/                      # React frontend
│   ├── components/
│   │   ├── ui/               # shadcn/ui components
│   │   └── poll/             # Poll-specific components
│   ├── hooks/                # Custom React hooks
│   ├── services/             # API services
│   ├── config.ts             # App configuration
│   ├── App.tsx               # Main app component
│   └── main.tsx              # Entry point
├── public/                   # Static assets
├── package.json
├── vite.config.ts
└── README.md
```

## Quick Start

### Prerequisites
- Node.js 18+ installed
- MongoDB Atlas account (or local MongoDB)

### 1. Clone and Install

```bash
# Clone the repository
git clone <repository-url>
cd poll-rooms

# Install frontend dependencies
npm install

# Install backend dependencies
cd backend
npm install
cd ..
```

### 2. Environment Setup

Create `.env` files for both frontend and backend:

**Backend (`backend/.env`):**
```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/poll-rooms?retryWrites=true&w=majority
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
```

**Frontend (`.env`):**
```env
VITE_API_URL=http://localhost:5000
```

### 3. Run Development Servers

```bash
# Terminal 1: Start backend
cd backend
npm run dev

# Terminal 2: Start frontend (from root)
npm run dev
```

The app will be available at `http://localhost:5173`

## API Documentation

### Endpoints

#### Create Poll
```http
POST /api/polls
Content-Type: application/json

{
  "question": "What's your favorite color?",
  "options": ["Red", "Blue", "Green"]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "65a1b2c3d4e5f6g7h8i9j0k1",
    "shareableLink": "http://localhost:5173/poll/65a1b2c3d4e5f6g7h8i9j0k1"
  }
}
```

#### Get Poll
```http
GET /api/polls/:id
X-Voter-Id: <optional-voter-id>
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "65a1b2c3d4e5f6g7h8i9j0k1",
    "question": "What's your favorite color?",
    "options": ["Red", "Blue", "Green"],
    "totalVotes": 42,
    "results": [
      { "optionIndex": 0, "option": "Red", "votes": 15, "percentage": 36 },
      { "optionIndex": 1, "option": "Blue", "votes": 20, "percentage": 48 },
      { "optionIndex": 2, "option": "Green", "votes": 7, "percentage": 16 }
    ],
    "hasVoted": false
  }
}
```

#### Vote on Poll
```http
POST /api/polls/:id/vote
Content-Type: application/json

{
  "optionIndex": 1,
  "voterId": "optional-existing-voter-id"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "totalVotes": 43,
    "results": [...],
    "voterId": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

## Anti-Abuse Mechanisms

The application implements **two layers of protection** to ensure fair voting:

### 1. IP-Based Vote Restriction

**What it prevents:** Multiple votes from the same network/IP address

**How it works:**
- Server records the IP address of each voter
- If the same IP tries to vote again, the request is rejected
- Works behind proxies by checking `X-Forwarded-For` header

**Limitations:**
- Multiple people on the same WiFi network share an IP
- VPN users may be blocked if the VPN IP already voted
- Dynamic IPs can allow re-voting after IP changes

### 2. Browser-Based Voter ID

**What it prevents:** Multiple votes from the same browser/device

**How it works:**
- Server generates a UUID for first-time voters
- ID is stored in browser's localStorage
- Subsequent votes include this ID for verification

**Limitations:**
- Clearing localStorage allows re-voting
- Different browsers/devices = different IDs
- Incognito mode creates new IDs

### Combined Protection

Using both mechanisms together provides reasonable protection against casual abuse while acknowledging that **no client-side mechanism is foolproof**. For high-stakes polls, consider adding:
- Email verification
- CAPTCHA
- User authentication

## Deployment

### Deploy to Render (Backend + Frontend)

#### 1. MongoDB Atlas Setup

1. Create a free account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Add your IP to the whitelist
4. Create a database user
5. Get your connection string

#### 2. Backend Deployment on Render

1. Push your code to GitHub
2. Go to [Render](https://render.com) and create a new Web Service
3. Connect your GitHub repository
4. Configure:
   - **Build Command:** `cd backend && npm install`
   - **Start Command:** `cd backend && npm start`
   - **Environment Variables:**
     ```
     MONGODB_URI=<your-mongodb-uri>
     NODE_ENV=production
     FRONTEND_URL=<your-frontend-url>
     ```

#### 3. Frontend Deployment on Render

1. Create a new Static Site on Render
2. Connect the same repository
3. Configure:
   - **Build Command:** `npm install && npm run build`
   - **Publish Directory:** `dist`
   - **Environment Variables:**
     ```
     VITE_API_URL=<your-backend-url>
     ```

### Alternative: Deploy Frontend to Vercel/Netlify

```bash
# Build the frontend
npm run build

# Deploy dist/ folder to Vercel/Netlify
```

## Environment Variables Reference

### Backend
| Variable | Description | Required |
|----------|-------------|----------|
| `MONGODB_URI` | MongoDB connection string | Yes |
| `PORT` | Server port (default: 5000) | No |
| `NODE_ENV` | Environment (development/production) | No |
| `FRONTEND_URL` | Allowed CORS origin | Yes |
| `RATE_LIMIT_WINDOW_MS` | Rate limit window in ms | No |
| `RATE_LIMIT_MAX_REQUESTS` | Max requests per window | No |

### Frontend
| Variable | Description | Required |
|----------|-------------|----------|
| `VITE_API_URL` | Backend API URL | Yes |

## Edge Cases Handled

- ✅ **Duplicate Voting**: Blocked by IP and voter ID checks
- ✅ **Invalid Poll ID**: Returns 404 with clear error message
- ✅ **Empty Poll**: Validation requires question + 2+ options
- ✅ **Less than 2 Options**: Validation enforces minimum
- ✅ **Simultaneous Votes**: MongoDB atomic operations prevent race conditions
- ✅ **Poll Not Found**: Proper 404 handling with user-friendly UI
- ✅ **Network Errors**: Retry functionality and error states
- ✅ **Server Downtime**: Graceful degradation with error messages

## Scripts

```bash
# Development
npm run dev          # Start frontend dev server
cd backend && npm run dev    # Start backend with nodemon

# Production
npm run build        # Build frontend for production
cd backend && npm start      # Start production server

# Testing
curl http://localhost:5000/api/health    # Health check
```

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## License

MIT License - feel free to use this project for personal or commercial purposes.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

Built with ❤️ using React, Node.js, MongoDB, and Socket.IO