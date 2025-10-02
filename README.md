# Book Review Application

A full-stack application for managing and reviewing books.

## Project Structure

- `backend/` - Node.js/Express API server
- `frontend/` - React/Vite frontend application

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- MongoDB
- npm or yarn

### Environment Variables

Backend:
```env
MONGO_URI=<your mongodb atlas uri>
JWT_SECRET=<random secret>
JWT_EXPIRES_IN=7d
BCRYPT_SALT_ROUNDS=10
PORT=5000
```

### Installation & Setup

#### Backend
```bash
cd backend
npm install
npm run dev
```

#### Frontend
```bash
cd frontend
npm install
npm run dev
```

## Features Checklist

### Backend
- [ ] Authentication (Register/Login)
- [ ] Book CRUD operations
- [ ] Review system
- [ ] Pagination
- [ ] Input validation
- [ ] Error handling

### Frontend
- [ ] Authentication flow
- [ ] Book listing with pagination
- [ ] Book details with reviews
- [ ] Add/Edit books
- [ ] User profile

### Bonus Features
- [ ] Search/Filter/Sort
- [ ] Rating charts
- [ ] Dark mode
- [ ] Deployment

## API Endpoints

### Auth
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Books
- `GET /api/books` - List books (with pagination)
- `POST /api/books` - Create book (protected)
- `GET /api/books/:id` - Get book details
- `PUT /api/books/:id` - Update book (protected)
- `DELETE /api/books/:id` - Delete book (protected)

### Reviews
- `POST /api/books/:bookId/reviews` - Add review
- `GET /api/books/:bookId/reviews` - List reviews
- `PUT /api/reviews/:id` - Edit review
- `DELETE /api/reviews/:id` - Delete review

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License.