# 🔐 LoginRegister System

<div align="center">

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

**A modern, secure, and beautiful authentication system built with React, Node.js, MySQL, and Tailwind CSS**

[![GitHub stars](https://img.shields.io/github/stars/abhi4stack/LoginRegister-System?style=social)](https://github.com/abhi4stack/LoginRegister-System)
[![GitHub forks](https://img.shields.io/github/forks/abhi4stack/LoginRegister-System?style=social)](https://github.com/abhi4stack/LoginRegister-System)
[![GitHub issues](https://img.shields.io/github/issues/abhi4stack/LoginRegister-System)](https://github.com/abhi4stack/LoginRegister-System/issues)
[![GitHub license](https://img.shields.io/github/license/abhi4stack/LoginRegister-System)](https://github.com/abhi4stack/LoginRegister-System/blob/main/LICENSE)

</div>

---

## ✨ Features

### 🔐 **Authentication & Security**
- **JWT Token Authentication** - Secure token-based authentication
- **Password Hashing** - bcrypt with salt rounds for maximum security
- **Input Validation** - Client-side and server-side validation
- **Protected Routes** - Secure access to authenticated pages
- **Session Management** - Automatic token refresh and logout

### 🎨 **User Interface**
- **Modern Design** - Beautiful glass morphism effects
- **Responsive Layout** - Works perfectly on all devices
- **Smooth Animations** - Engaging user experience
- **Real-time Feedback** - Password strength indicators
- **Eye Icons** - Show/hide password functionality

### 📱 **User Experience**
- **Auto Scroll to Top** - Better navigation experience
- **Loading States** - Visual feedback during operations
- **Error Handling** - User-friendly error messages
- **Form Validation** - Real-time validation feedback
- **Smooth Transitions** - Professional feel

### 🛡️ **Security Features**
- **Password Requirements** - 8-15 characters with complexity rules
- **Email Validation** - Proper email format verification
- **Username Validation** - Alphanumeric with underscores only
- **CORS Protection** - Cross-origin request handling
- **SQL Injection Prevention** - Parameterized queries

---

## 🛠️ Tech Stack

### **Frontend**
- **React 19** - Modern UI framework
- **Tailwind CSS** - Utility-first CSS framework
- **React Router** - Client-side routing
- **Axios** - HTTP client for API calls
- **React Hook Form** - Form state management

### **Backend**
- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **MySQL** - Relational database
- **JWT** - JSON Web Tokens
- **bcryptjs** - Password hashing
- **express-validator** - Input validation

### **Database**
- **MySQL** - Primary database
- **User Management** - Complete user profiles
- **Session Storage** - JWT token management

---

## 📁 Project Structure

```
LoginRegister-System/
├── 📁 backend/                 # Node.js server
│   ├── 📄 server.js           # Main server file
│   ├── 📄 package.json        # Backend dependencies
│   └── 📄 config.env          # Environment variables
├── 📁 frontend/               # React application
│   ├── 📁 src/
│   │   ├── 📁 components/     # React components
│   │   │   ├── 📄 Login.js    # Login component
│   │   │   ├── 📄 Register.js # Registration component
│   │   │   ├── 📄 Dashboard.js # User dashboard
│   │   │   ├── 📄 Profile.js  # Profile management
│   │   │   └── 📄 Navbar.js   # Navigation bar
│   │   ├── 📁 context/        # React context
│   │   │   └── 📄 AuthContext.js # Authentication context
│   │   └── 📄 App.js          # Main app component
│   └── 📄 package.json        # Frontend dependencies
├── 📁 database/               # Database files
│   └── 📄 schema.sql          # MySQL schema
└── 📄 README.md              # This file
```

---

## 🚀 Quick Start

### **Prerequisites**
- Node.js (v16 or higher)
- MySQL (XAMPP/WAMP/MAMP)
- Git

### **1. Clone the Repository**
```bash
git clone https://github.com/abhi4stack/LoginRegister-System.git
cd LoginRegister-System
```

### **2. Database Setup**
1. **Start MySQL Server**
   - Open XAMPP/WAMP/MAMP
   - Start Apache and MySQL services

2. **Create Database**
   - Open PHPMyAdmin (http://localhost/phpmyadmin)
   - Create new database: `login_register_system`
   - Import `database/schema.sql` file

### **3. Backend Setup**
```bash
cd backend
npm install
```

**Configure Environment Variables**
Create `.env` file in backend folder:
```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=login_register_system
JWT_SECRET=your-super-secret-jwt-key-change-this
```

**Start Backend Server**
```bash
npm start
```

### **4. Frontend Setup**
```bash
cd frontend
npm install
npm start
```

### **5. Access Application**
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000
- **Database**: MySQL via PHPMyAdmin

---

## 📋 API Endpoints

### **Authentication**
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/register` | User registration |
| `POST` | `/api/login` | User login |
| `GET` | `/api/profile` | Get user profile |
| `PUT` | `/api/profile` | Update user profile |

### **Request Examples**

#### **Register User**
```json
POST /api/register
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePass123!",
  "full_name": "John Doe",
  "phone": "1234567890"
}
```

#### **Login User**
```json
POST /api/login
{
  "email": "john@example.com",
  "password": "SecurePass123!"
}
```

---

## 🎨 UI Components

### **Login Page**
- Beautiful gradient background
- Animated floating elements
- Glass morphism card design
- Password visibility toggle
- Real-time validation

### **Register Page**
- Multi-step form layout
- Password strength indicator
- Real-time validation feedback
- Responsive grid design
- Eye-catching animations

### **Dashboard**
- User information display
- Account status indicators
- Quick action buttons
- Professional layout
- Secure content area

### **Profile Page**
- Profile management
- Information editing
- Security settings
- Update functionality
- User-friendly interface

---

## 🔒 Security Features

### **Password Requirements**
- **Length**: 8-15 characters
- **Uppercase**: At least one (A-Z)
- **Lowercase**: At least one (a-z)
- **Numbers**: At least one (0-9)
- **Special Characters**: At least one (@$!%*?&)

### **Validation Rules**
- **Username**: 3-20 characters, alphanumeric + underscore
- **Email**: Valid email format with domain verification
- **Full Name**: 2-50 characters, letters and spaces only
- **Phone**: Optional, international format support

### **Security Measures**
- **JWT Tokens**: 24-hour expiration
- **Password Hashing**: bcrypt with salt rounds
- **Input Sanitization**: XSS protection
- **SQL Injection Prevention**: Parameterized queries
- **CORS Protection**: Cross-origin security

---

## 🎯 Features in Detail

### **Real-time Password Strength**
- **6-level strength indicator**
- **Color-coded feedback** (Red → Yellow → Green)
- **Live validation** as user types
- **Specific requirement hints**

### **Eye Icons for Passwords**
- **Toggle password visibility**
- **Independent controls** for each field
- **Hover effects** and animations
- **Accessible button design**

### **Auto Scroll to Top**
- **Route change detection**
- **Smooth scrolling animation**
- **Component mount triggers**
- **Better navigation experience**

### **Responsive Design**
- **Mobile-first approach**
- **Tablet optimization**
- **Desktop enhancement**
- **Cross-browser compatibility**

---

## 🚀 Deployment

### **Backend Deployment**
1. **Environment Setup**
   ```bash
   # Set production environment variables
   NODE_ENV=production
   PORT=5000
   DB_HOST=your-database-host
   DB_USER=your-database-user
   DB_PASSWORD=your-database-password
   DB_NAME=login_register_system
   JWT_SECRET=your-production-secret-key
   ```

2. **Deploy to Platform**
   - **Heroku**: `git push heroku main`
   - **Railway**: Connect GitHub repository
   - **DigitalOcean**: Use App Platform
   - **Vercel**: Deploy Node.js app

### **Frontend Deployment**
1. **Build Application**
   ```bash
   cd frontend
   npm run build
   ```

2. **Deploy to Platform**
   - **Vercel**: `vercel --prod`
   - **Netlify**: Drag and drop build folder
   - **GitHub Pages**: Use GitHub Actions
   - **Firebase**: `firebase deploy`

### **Database Deployment**
- **MySQL Hosting**: AWS RDS, DigitalOcean, PlanetScale
- **Connection String**: Update backend configuration
- **SSL Certificate**: Enable for production

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Commit your changes**
   ```bash
   git commit -m 'Add amazing feature'
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/amazing-feature
   ```
5. **Open a Pull Request**

### **Development Guidelines**
- Follow existing code style
- Add comments for complex logic
- Test your changes thoroughly
- Update documentation if needed

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Abhi4Stack**
- 🌐 **GitHub**: [@abhi4stack](https://github.com/abhi4stack)
- 📧 **Email**: sitesmith2@gmail.com
- 🔗 **LinkedIn**: [Connect with me](https://linkedin.com/in/abhi4stack)

---

## 🙏 Acknowledgments

- **React Team** - Amazing UI framework
- **Tailwind CSS** - Beautiful utility-first CSS
- **Express.js Team** - Robust web framework
- **MySQL Community** - Reliable database
- **All Contributors** - Your support means everything

---

## 📊 Project Stats

![GitHub stars](https://img.shields.io/github/stars/abhi4stack/LoginRegister-System?style=social)
![GitHub forks](https://img.shields.io/github/forks/abhi4stack/LoginRegister-System?style=social)
![GitHub issues](https://img.shields.io/github/issues/abhi4stack/LoginRegister-System)
![GitHub pull requests](https://img.shields.io/github/issues-pr/abhi4stack/LoginRegister-System)
![GitHub license](https://img.shields.io/github/license/abhi4stack/LoginRegister-System)

---

<div align="center">

**⭐ Star this repository if you found it helpful!**

**🔗 Share with your friends and colleagues!**

**🚀 Happy Coding!**

</div>
