LMS MERN Project
A full-featured Learning Management System (LMS) built with the MERN stack (MongoDB, Express, React, Node.js), including authentication, course and lecture management, subscriptions, dashboards, and more. Built with modern tools like Redux, Tailwind CSS, DaisyUI, and integrates with Cloudinary, Razorpay, and SMTP email sending.

📁 Project Structure
text
LMS-Project/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── uploads/
│   ├── utils/
│   ├── server.js
│   ├── app.js
│   ├── .env
│   └── package.json
├── client/
│   ├── src/
│   ├── .env
│   ├── package.json
│   └── index.html
└── README.md
💡 Features
Authentication: Register, login, reset/change password via email

User Profiles: Edit/view profile, user dashboard

Course Management: Admin can create, edit, delete courses

Lecture Management: Manage lectures & videos inside courses

Subscription: Users can enroll in courses via Razorpay payments

Lecture Dashboard: Play video lectures, view descriptions

Admin Dashboard: User/course stats, charts

File Uploads: Cloudinary image/video uploads

Contact Form: Protected endpoint for site users

Responsive UI: Built with Tailwind CSS/DaisyUI

📝 Tech Stack
Frontend: React, Redux Toolkit, Tailwind CSS, DaisyUI, React-Router, Chart.js, React-hot-toast, etc.

Backend: Node.js, Express, MongoDB, JWT, Bcrypt, Cloudinary, Multer, Nodemailer, Razorpay, etc.

🔧 Setup & Installation
1. Clone the Repository
bash
git clone https://github.com/gulshan07dev/lms-mern-project.git
cd lms-mern-project
2. Backend Setup
bash
cd backend
npm install
# Create .env file using .env.example as a reference
cp .env.example .env
# Edit .env to provide your secrets and credentials
npm start
3. Frontend Setup
bash
cd ../client
npm install
cp .env.example .env
# Edit .env and set your API base URL, e.g. VITE_REACT_APP_API_URL=http://localhost:5000
npm run dev
4. View the App
Open your browser and navigate to http://localhost:5173

⚙️ Environment Variables
You must fill the .env files for both backend and frontend.

Example Backend .env:

text
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/lms
JWT_SECRET=yourjwtsecret
JWT_EXPIRY=7d

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

SMTP_HOST=smtp.mailtrap.io
SMTP_PORT=2525
SMTP_USERNAME=your_mailtrap_username
SMTP_PASSWORD=your_mailtrap_password
SMTP_FROM_EMAIL=admin@yourdomain.com

RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_SECRET=your_razorpay_secret
RAZORPAY_PLAN_ID=your_razorpay_plan_id

FRONTEND_URL=http://localhost:5173
CONTACT_US_EMAIL=your@email.com
Example Frontend .env:

text
VITE_REACT_APP_API_URL=http://localhost:5000

🛠️ Development Tips
All dependencies are listed in backend/client package.json files.

Use Mailtrap for email dev; use Razorpay/Stripe test keys for payment dev.

Use Cloudinary test credentials for uploads.

For local MongoDB: install and run MongoDB, or use MongoDB Atlas (cloud).

👤 Author
Made by Sandeep Patra