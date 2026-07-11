# DriveSync

A cloud-based file management application inspired by Google Drive, built using **React** and **Firebase**. The project allows users to securely upload files, store them in the cloud, and access them through a clean, responsive interface.

I built this project to understand how cloud storage services work and to gain hands-on experience with React, Firebase Authentication, Firestore, and Firebase Storage.

---

## Features

- Sign in using Google Authentication
- Upload files directly to Firebase Storage
- Store and retrieve file metadata using Firestore
- View uploaded files in a Drive-style interface
- Responsive layout with reusable React components
- Real-time updates after file uploads

---

## Tech Stack

- React
- JavaScript (ES6)
- Firebase Authentication
- Firebase Firestore
- Firebase Storage
- Material UI
- CSS

---

## Project Structure

```
src/
│── components/
│   ├── Header
│   ├── Sidebar
│   ├── FileView
│   ├── Login
│   └── ...
│
│── firebase.js
│── App.js
│── index.js
│
public/
│── index.html
│
README.md
```

---

## Getting Started

Clone the repository:

```bash
git clone <repository-url>
cd google-drive-clone
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm start
```

The application will be available at:

```
http://localhost:3000
```

---

## How It Works

- Users authenticate using Google Sign-In through Firebase Authentication.
- Uploaded files are stored in Firebase Storage.
- File details such as name, upload time, and download URL are saved in Firestore.
- React components automatically update the interface whenever new files are uploaded.

---

## What I Learned

Working on this project helped me understand:

- React component architecture
- State management with Hooks
- Firebase Authentication
- Firestore database operations
- Cloud file storage using Firebase Storage
- Building reusable UI components
- Integrating frontend applications with cloud services

---

## Future Improvements

- File search functionality
- Folder creation and management
- Rename and delete files
- Drag-and-drop uploads
- File sharing with other users
- Recently viewed and starred files

---

## Preview

The application provides a simple cloud storage experience where users can sign in, upload files, and manage them through an interface inspired by Google Drive.

---

I plan to continue improving this project by adding more file management features and enhancing the overall user experience.