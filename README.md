# Prescrypto – Doctor Appointment Booking System

A doctor appointment booking app built with the MERN stack. It has a patient website, an admin panel and an Express API.

> **Learning project:** built while following an online tutorial.

## Features

**Patients**
- Register and log in
- Browse doctors and filter by speciality
- View doctor details, related doctors and available time slots
- Book, view and cancel appointments
- Edit profile details and photo
- Pay online with Razorpay

**Admin**
- Log in
- Add doctors with a photo
- View doctors and change their availability
- View and cancel appointments

## Tech stack

| Part | Technologies |
|---|---|
| Frontend and admin | React 19, Vite 7, React Router 7, Axios, Tailwind CSS 3, React Toastify |
| Backend | Node.js, Express 5, MongoDB, Mongoose 8 |
| Authentication | JSON Web Token, bcrypt |
| Services | Cloudinary (images), Razorpay (payments) |
| Uploads and validation | Multer, validator |

## Project structure

```text
prescrypto/
├── frontend/          # Patient website
│   └── src/           # components, pages, context, assets
├── admin/             # Admin panel
│   └── src/           # components, pages, context, assets
└── backend/
    ├── config/        # MongoDB and Cloudinary setup
    ├── controllers/   # Request logic
    ├── middleware/    # Authentication and uploads
    ├── models/        # User, doctor and appointment schemas
    ├── routes/        # API routes
    └── server.js
```

## Getting started

### Prerequisites
- Node.js 20.19+ or 22.12+
- MongoDB (local or Atlas)
- Cloudinary account
- Razorpay test keys

### 1. Install dependencies

From the project folder:

```bash
cd backend && npm install
cd ../frontend && npm install
cd ../admin && npm install
```

### 2. Add environment variables

**`backend/.env`**

```env
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster-host>
CLOUDINARY_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_SECRET_KEY=
ADMIN_EMAIL=
ADMIN_PASSWORD=
JWT_SECRET=
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
CURRENCY=INR
PORT=4000
```

The app adds `/prescrypto` to `MONGODB_URI`, so leave out the trailing slash, database name and query string.

**`frontend/.env`**

```env
VITE_BACKENED_URL=http://localhost:4000
VITE_RAZORPAY_KEY_ID=
```

**`admin/.env`**

```env
VITE_BACKENED_URL=http://localhost:4000
```

`BACKENED` is spelled this way in the code, so keep it as shown.

The root `.gitignore` keeps `.env` files out of Git. Never commit real credentials.

### 3. Run

Use a separate terminal for each:

| App | Commands | URL |
|---|---|---|
| Backend | `cd backend && npm run server` | http://localhost:4000 |
| Patient website | `cd frontend && npm run dev` | http://localhost:5173 |
| Admin panel | `cd admin && npm run dev` | http://localhost:5174 |

Opening the backend URL should show `API WORKING`. Log in to the admin panel with `ADMIN_EMAIL` and `ADMIN_PASSWORD`, then add doctors so they appear on the patient website.

## API endpoints

User routes marked 🔒 need a `token` header. Admin routes marked 🔒 need an `atoken` header.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/doctor/list` | List doctors |
| POST | `/api/user/register` | Register |
| POST | `/api/user/login` | User login |
| GET | `/api/user/get-profile` 🔒 | Get profile |
| POST | `/api/user/update-profile` 🔒 | Update profile |
| POST | `/api/user/book-appointment` 🔒 | Book appointment |
| GET | `/api/user/appointments` 🔒 | List own appointments |
| POST | `/api/user/cancel-appointment` 🔒 | Cancel own appointment |
| POST | `/api/user/payment-razorpay` 🔒 | Create payment order |
| POST | `/api/user/verify-razorpay` 🔒 | Check payment status |
| POST | `/api/admin/login` | Admin login |
| POST | `/api/admin/add-doctor` 🔒 | Add doctor |
| POST | `/api/admin/all-doctors` 🔒 | List doctors |
| POST | `/api/admin/change-availability` 🔒 | Change availability |
| GET | `/api/admin/appointments` 🔒 | List all appointments |
| POST | `/api/admin/cancel-appointment` 🔒 | Cancel any appointment |

## Known issues

- The admin dashboard page is empty, and doctor login is not implemented.
- The public doctor list returns doctors' emails and password hashes.
- The Razorpay amount is calculated as `fees * 10`; it should be `fees * 100` (paise).
- The backend reads `process.env.Currency`, but the variable is `CURRENCY`. This fails on Linux and macOS.
- There are no automated tests.

## Future improvements

- Fix the known issues above
- Build the dashboard and a doctor panel
- Add stronger request validation and error handling
- Add screenshots and a live demo

## Acknowledgement

Built as a learning exercise with guidance from a tutorial by **GreatStack**.
