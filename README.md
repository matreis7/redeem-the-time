# RedeemTheTime

**Make Every Hour Count.**

RedeemTheTime is a personal time-management and productivity analytics web application developed as an individual project for the Web Application Development module at the National College of Ireland.

The application provides a dashboard for organising tasks, recording time spent on activities, setting productivity goals and reviewing time usage through a chart.

## Live Application

**[Open RedeemTheTime](https://redeem-the-time.onrender.com)**

The application is hosted on Render and uses MongoDB Atlas for cloud database storage. The free hosting instance may take a little time to respond after a period of inactivity.

## Features

### Dashboard
- View the total time recorded today.
- Monitor completed tasks.
- View active goals.
- Visualise time recorded against tasks using a productivity chart.

### Task Management
- Create tasks with a title, description and due date.
- View and edit existing tasks.
- Mark tasks as completed or pending.
- Delete tasks.

### Time Tracking
- Record time spent on a selected task.
- Add notes to time entries.
- View, edit and delete recorded time entries.

### Goal Management
- Create productivity goals.
- Set a target duration in minutes.
- Choose a daily, weekly or monthly period.
- Set start and end dates.
- View, edit and delete goals.

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Layout and styling |
| JavaScript | Frontend functionality |
| Node.js | Server-side JavaScript |
| Express.js | Backend and API routes |
| EJS | Dynamic page rendering |
| MongoDB Atlas | Cloud database |
| Mongoose | Database models and validation |
| Fetch API | Frontend-backend communication |
| Chart.js | Data visualisation |
| Render | Application hosting |

## Project Structure

```text
RedeemTheTime/
├── models/
├── routes/
├── public/
│   ├── css/
│   └── js/
├── views/
├── .gitignore
├── app.js
├── package.json
├── package-lock.json
└── README.md
```

## Run Locally

### Requirements
- Node.js
- npm
- MongoDB Community Server or MongoDB Atlas
- Git

### 1. Clone the repository

```bash
git clone https://github.com/matreis7/Redeem-the-time.git
cd Redeem-the-time
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
MONGO_URI=mongodb://127.0.0.1:27017/redeemthetime
PORT=3000
```

For MongoDB Atlas, use your Atlas connection string as the value of `MONGO_URI`.

**Security:** Never commit your `.env` file or publish database credentials.

### 4. Start the application

For development:

```bash
npm run dev
```

Or:

```bash
npm start
```

### 5. Open the application

Visit:

```text
http://localhost:3000
```

## Deployment

The live application is deployed on Render and connects to MongoDB Atlas.

The Render service uses these environment variables:

- `MONGO_URI` — MongoDB Atlas connection string.
- `NODE_ENV` — set to `production`.

The application uses the hosting environment's assigned port, with a local fallback for development.

## Database and Data Operations

MongoDB stores the application's tasks, time entries, goals and categories. Mongoose models describe the data fields and validation rules. Express routes handle create, read, update and delete (CRUD) requests.

The frontend uses asynchronous Fetch API requests to communicate with the backend and refresh dashboard information.

## Academic Context

This application was developed as an individual project for the Web Application Development module at the National College of Ireland.

**GitHub repository:** https://github.com/matreis7/Redeem-the-time

**Live application:** https://redeem-the-time.onrender.com
