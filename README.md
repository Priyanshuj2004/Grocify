# Green Cart - Online Grocery Shopping Platform

A full-stack MERN (MongoDB, Express.js, React.js, Node.js) application that provides a seamless online grocery shopping experience.

## Features

- **Product Catalog**: Browse through a wide range of grocery items including fruits, vegetables, dairy products, and packaged goods
- **Shopping Cart**: Add/remove items, update quantities, and manage your shopping cart
- **Order Management**: Place orders and track order status
- **Address Management**: Save and manage multiple delivery addresses
- **Seller Dashboard**: Dedicated interface for sellers to manage their products
- **Responsive Design**: Mobile-friendly interface for shopping on any device

## Tech Stack

### Frontend

- React.js
- Context API for state management
- CSS for styling
- Vite as build tool

### Backend

- Node.js
- Express.js
- MongoDB for database
- Cloudinary for image storage
- Multer for file handling

## Project Structure

```
├── backend/
│   ├── configs/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   └── App.jsx
│   └── index.html
```

## Getting Started

1. Clone the repository

```bash
git clone <repository-url>
cd Green-Cart-Grocery-App
```

2. Install dependencies for backend

```bash
cd backend
npm install
```

3. Install dependencies for frontend

```bash
cd frontend
npm install
```

4. Set up environment variables

   - Create `.env` file in backend directory
   - Add necessary environment variables:
     - `MONGODB_URI`
     - `PORT`
     - `CLOUDINARY_CLOUD_NAME`
     - `CLOUDINARY_API_KEY`
     - `CLOUDINARY_API_SECRET`

5. Start the backend server

```bash
cd backend
npm start
```

6. Start the frontend development server

```bash
cd frontend
npm run dev
```

## Key Features Implementation

### Product Management

- Product listing with pagination
- Product search and filtering
- Product categories
- Image upload using Cloudinary

### Shopping Cart

- Real-time cart updates
- Quantity management
- Price calculations

### Order Processing

- Order creation and management
- Order history
- Order status tracking

### Seller Features

- Product addition and management
- Order management
- Basic analytics

## Deployment

The application is deployed using Vercel:

- Frontend: Static site hosting
- Backend: Serverless functions

## Future Enhancements

- [ ] Implement wishlist functionality
- [ ] Add product reviews and ratings
- [ ] Integrate real-time order tracking
- [ ] Add multiple payment options
- [ ] Implement advanced search filters

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request
