# Social Media Application

A full-stack social media app built with the MERN stack.  
Users can sign up, create posts, like/dislike, chat in real time, and get notifications — similar to Instagram/Twitter.

---

## Features

- User authentication (JWT)
- Profile pages with bio and posts
- Create, like, and comment on posts
- Real-time likes and notifications (Socket.IO)
- One-to-one messaging with live chat
- Responsive design (mobile-first)

---

## Tech Stack

- **Frontend:** React (Vite), Redux Toolkit, Tailwind CSS
- **Backend:** Node.js, Express.js, MongoDB, Mongoose
- **Realtime:** Socket.IO
- **Deployment:** Render (server), Vercel/Netlify (client)

---

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Rahul77977/Social-Media-Application.git
   cd Social-Media-Application
    Install server dependencies:

cd server
npm install
npm run dev


Install client dependencies:

cd client
npm install
npm run dev

Environment Variables

In the server folder, create a .env file:

MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=7777

Project Structure
client/   -> frontend
server/   -> backend
