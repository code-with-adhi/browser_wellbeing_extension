# Browser Wellbeing Tracker

![Browser Wellbeing Logo](https://raw.githubusercontent.com/code-with-adhi/browser_wellbeing_extension/main/images/icon128.png)

A full-stack application designed to help you monitor and understand your browsing habits for better digital health. This project features a browser extension for data collection and a dynamic web dashboard for data visualization.

---

## Key Features

- **Automatic Time Tracking:** The browser extension runs silently in the background, automatically tracking the time spent on different websites.
- **Secure User Accounts:** All tracking data is linked to a secure, private user account with encrypted password storage.
- **Interactive Web Dashboard:** A modern, responsive web dashboard to view your browsing statistics.
- **Data Visualization:** Toggle between bar and doughnut charts to visualize your data in a way that makes sense to you.
- **Dynamic Time Ranges:** Easily switch between viewing your activity for "Today" or "This Week".
- **Cloud-Powered:** Built with a scalable architecture, with the backend hosted on Render, the database on Aiven, and the frontend on Vercel.

---

## Live Demo & Installation

- **View the Live Dashboard:** `https://browser-wellbeing-dashboard.vercel.app`

---

## Tech Stack

This project is a full-stack application built with modern web technologies.

- **Frontend (Browser Extension):**
  - HTML, CSS, JavaScript
  - Chrome Extension Manifest V3 APIs

- **Frontend (Web Dashboard):**
  - HTML, CSS, JavaScript
  - [Chart.js](https://www.chartjs.org/) for data visualization
  - Hosted on **Vercel**

- **Backend (API):**
  - [Node.js](https://nodejs.org/)
  - [Express.js](https://expressjs.com/)
  - JWT for authentication
  - Hosted on **Render**

- **Database:**
  - MySQL
  - Hosted on **Aiven**

---

## How It Works

The application uses a secure 3-tier architecture:

1.  **Client (Browser Extension):** The extension tracks browsing activity and sends the data to the backend API.
2.  **Server (Backend API):** The Node.js server receives data, authenticates the user, and communicates with the database.
3.  **Database (MySQL):** The database securely stores all user account and time-tracking information.

The web dashboard acts as a second client, securely fetching data from the same API to display to the user.

---

## How to Install Manually

If you prefer to install the extension manually for development:

1.  Download the project ZIP from this GitHub repository and unzip it.
2.  Open your browser (Chrome, Edge, etc.) and navigate to the extensions page (`chrome://extensions` or `edge://extensions`).
3.  Turn on **"Developer mode"** in the top right corner.
4.  Click the **"Load unpacked"** button.
5.  Select the `extension` folder from the unzipped project files.
6.  The extension is now installed and ready to use!

---

## 👤 Author

- **Your Name**
- **GitHub:** `(Link to your GitHub profile)`
- **Email:** `your.email@example.com`
