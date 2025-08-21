# Job Portal Platform

## 🌟 Overview

A modern job portal that connects job seekers with employers. Built with cutting-edge technologies, this platform offers a seamless job search experience with real-time updates, advanced filtering, and a clean user interface. Job seekers can easily browse opportunities, while employers can post listings and manage applications—all in one place.

## ✨ Features

- 🔍 Advanced job search with filters (location, salary, job type)
- 📱 Fully responsive design for all devices
- 🔒 Secure user authentication with Firebase
- ⚡ Blazing fast performance with Vite
- 🌐 Real-time job listing updates
- 📱 Mobile-first, responsive UI
- 📊 Easy job application management
- 🔔 Email notifications for job matches

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or later)
- npm or yarn
- Firebase account (for authentication and database)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/iging/job-portal.git
   cd job-portal
   ```

2. **Install dependencies**

   ```bash
   # Install frontend dependencies
   cd frontend
   npm install

   # Install backend dependencies
   cd ../backend
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the frontend directory with your Firebase configuration:

   ```env
   VITE_FIREBASE_API_KEY=your_api_key
   VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
   VITE_FIREBASE_PROJECT_ID=your_project_id
   VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
   VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
   VITE_FIREBASE_APP_ID=your_app_id
   ```

4. **Start the development server**

   ```bash
   # From the frontend directory
   npm run dev

   # In a new terminal, from the backend directory
   npm start
   ```

5. **Open your browser**
   Visit `http://localhost:3000` to see the application in action.

## 🛠 Tech Stack

- **Frontend**: React 18, Vite, React Router 7
- **Styling**: CSS Modules, Tailwind CSS
- **Backend**: Node.js, Express
- **Database**: Firebase Firestore
- **Authentication**: Firebase Authentication
- **Deployment**: Vercel/Netlify (Frontend), Heroku (Backend)

## 📂 Project Structure

```
job-portal/
├── frontend/               # Frontend React application
│   ├── public/            # Static files
│   ├── src/               # Source code
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Page components
│   │   ├── router/        # Application routes
│   │   └── firebase/      # Firebase configuration
│   └── ...
└── backend/               # Backend server
    ├── index.js          # Server entry point
    └── ...
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [React](https://reactjs.org/)
- [Firebase](https://firebase.google.com/)
- [Vite](https://vitejs.dev/)
- [React Icons](https://react-icons.github.io/react-icons/)
