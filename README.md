Property Listings App
Full-stack React + Node.js + MongoDB project for property listing, searching, filtering, and adding new properties. Built as part of a React Developer Skill Assessment.

Features
    Display property listings in a card layout.
    Search by name or location.
    Filter by property type: Apartment, House, Villa.
    Add new property via a form (POST API).
    View property details in a modal with image.
    Real-time updates after adding a property.
    Designed with a royal-themed CSS for elegance.

Screenshots:
    1. Property Listing Page
        <img width="1920" height="1080" alt="Screenshot (99)" src="https://github.com/user-attachments/assets/bd40918f-f36f-42c9-be50-a606d81f0632" />
    2. Add Property Form
        <img width="1920" height="1080" alt="Screenshot (98)" src="https://github.com/user-attachments/assets/ab27c9ed-f1fa-4e06-ac60-71894609f064" />
    3. Property Modal
        <img width="1920" height="1080" alt="Screenshot (100)" src="https://github.com/user-attachments/assets/e3a8a03b-3b87-4d31-90a3-12ec9db97411" />


property-listings-app/
├── frontend/        # React frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── PropertyCard.jsx
│   │   │   ├── PropertyForm.jsx
│   │   │   └── PropertyModal.jsx
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── index.js
│   ├── package.json
│   └── public/index.html
├── backend/         # Node.js + Express backend
│   ├── models/Property.js
│   ├── routes/propertyRoutes.js
│   ├── server.js
│   └── package.json
└── screenshots/     # Screenshots for submission

Tech Stack
  Frontend: React, JSX, Tailwind CSS
  Backend: Node.js, Express.js
  Database: MongoDB (Mongoose)
  API Requests: Axios
  Version Control: Git, GitHub


Installation & Setup
Backend

1. Navigate to backend folder:
    cd backend
2. Install dependencies:
  npm install
3. Start server:
  node server.js
4. API runs at: http://localhost:5000/api/properties

Frontend
1. Navigate to frontend folder:
  cd frontend
2. Install dependencies:
  npm install
3. Start React app:
  npm start
4. App runs at: http://localhost:3000

Ensure backend is running before using the frontend.
Usage
Open the app in the browser.
Search and filter properties.
Click View to see property details in a modal.
Add new properties using the form — the list updates automatically.























GitHub Repository
License

This project is for educational purposes.
