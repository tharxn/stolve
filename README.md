# 🚀 Stolve

### 🔗 Project Links

- 🌐 **Live Website:** https://stolve.vercel.app/landing
- 💻 **Frontend Repository:** https://github.com/tharxn/Stolve-frontend
- ⚙️ **Backend Repository:** https://github.com/tharxn/Stolve-backend

---

# 📖 About Stolve

**Stolve** is a full-stack photo management web application that enables users to securely organize, manage, and store their photos in personalized albums.

Built with a modern React frontend and Spring Boot backend, Stolve offers secure authentication using Firebase JWT, cloud-based image storage with Cloudinary, and a scalable PostgreSQL database for managing users, albums, and photos.

The application focuses on providing a clean, responsive, and secure experience while demonstrating modern full-stack development practices including REST APIs, authentication, cloud storage integration, relational database design, and deployment.

---

# ✨ Features

## 🔐 Secure Authentication

- Firebase Authentication
- JWT-based authorization
- Protected API endpoints
- Secure user sessions
- Route protection

---

## 👤 User Management

- User registration & login
- Personalized dashboard
- User-specific data isolation
- Secure account management

---

## 📁 Album Management

Create and organize unlimited photo albums.

Users can:

- Create albums
- Rename albums
- Delete albums
- View album contents
- Organize photos efficiently

---

## 🖼️ Photo Management

Upload and manage photos securely.

Features include:

- Image upload
- Cloud image storage
- Delete photos
- View photos
- Album-wise organization

Every uploaded image belongs only to its respective owner.

---

## ☁️ Cloudinary Integration

Images are stored securely on Cloudinary instead of the local server.

Benefits include:

- Fast image delivery
- Scalable storage
- Secure uploads
- Optimized media handling

---

## 🔒 Authorization

Every resource is protected.

Users can only:

- Access their own albums
- View their own photos
- Delete only their uploaded images
- Manage only their own content

Ownership-based authorization is enforced throughout the backend.

---

## 🗄️ Relational Database Design

The application uses PostgreSQL with JPA/Hibernate relationships.

Entity relationships:

```
User
 │
 ├── Album
 │      │
 │      ├── Photo
 │      ├── Photo
 │      └── Photo
```

Features include:

- One-to-Many relationships
- Cascading operations
- Foreign key constraints
- Efficient querying

---

## 📱 Responsive UI

- Fully responsive
- Mobile friendly
- Modern interface
- Fast navigation
- Clean user experience

---

# 🏗️ System Architecture

```
                React + Vite
                     │
                     │ REST APIs
                     ▼
              Spring Boot Backend
                     │
      ┌──────────────┴──────────────┐
      │                             │
 PostgreSQL                   Cloudinary
(User/Album/Photo)          Image Storage
                     │
                     ▼
           Firebase Authentication
```

---

# 🛠️ Tech Stack

## Frontend

- React.js
- Vite
- JavaScript
- React Router
- Axios
- CSS

---

## Backend

- Spring Boot
- Spring Security
- Spring Data JPA
- Hibernate
- Maven

---

## Authentication

- Firebase Authentication
- JWT

---

## Database

- PostgreSQL

---

## Cloud Storage

- Cloudinary

---

## Deployment

### Frontend

- Vercel

### Backend

- Render

### Database

- PostgreSQL

---

# 📂 Project Structure

```
Stolve
│
├── frontend
│   ├── public
│   ├── src
│   │
│   ├── assets
│   ├── components
│   ├── pages
│   ├── services
│   ├── hooks
│   ├── utils
│   └── App.jsx
│
├── backend
│   ├── controller
│   ├── service
│   ├── repository
│   ├── entity
│   ├── dto
│   ├── config
│   ├── security
│   ├── exception
│   └── resources
│
└── README.md
```

---

# 🔄 Application Workflow

```
User Login
      │
      ▼
Firebase Authentication
      │
      ▼
JWT Token
      │
      ▼
React Frontend
      │
      ▼
Spring Boot REST APIs
      │
      ▼
Authentication Filter
      │
      ▼
Database & Cloudinary
      │
      ▼
Albums and Photos
```

---

# 🚀 Getting Started


## Frontend

```bash
cd frontend

npm install

npm run dev
```

Runs on

```
http://localhost:5173
```

---

## Backend

```bash
cd backend

./mvnw spring-boot:run
```

or

```bash
mvn spring-boot:run
```

Runs on

```
http://localhost:8080
```

---

# ⚙️ Environment Variables

## Backend

Configure the following variables:

```properties
DATABASE_URL=

DB_USERNAME=

DB_PASSWORD=

JWT_SECRET=

CLOUDINARY_CLOUD_NAME=

CLOUDINARY_API_KEY=

CLOUDINARY_API_SECRET=

FIREBASE_SERVICE_ACCOUNT=
```

---

## Frontend

```env
VITE_API_BASE_URL=
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

---

# 🌍 Deployment

| Service | Platform |
|----------|----------|
| Frontend | Vercel |
| Backend | Render |
| Database | PostgreSQL |
| Authentication | Firebase |
| Image Storage | Cloudinary |

---

# 🔒 Security Features

- JWT Authentication
- Firebase Identity Verification
- Protected REST APIs
- Ownership-based Authorization
- Secure Cloud Storage
- User Data Isolation

---

# 👨‍💻 Author

## Tharun Kumar S

- GitHub: https://github.com/tharxn
- LinkedIn: https://linkedin.com/in/tharun17

---
