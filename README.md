# 📱 QrCode Book Physical — Mobile App (Reader Digital Library)

A React Native (Expo) mobile application and Express + MongoDB backend that lets physical book readers verify their account via Email OTP, scan QR codes (or enter book codes) from physical books to unlock digital editions, and read them in-app.

> **Built as part of 01418371 – Project Management and Digital Startup** *(forked from [thailand04171-maker/BookApp](https://github.com/thailand04171-maker/BookApp))*.
>
> ### 🔗 One System, Two Platforms
> This project is part of a **Physical-to-Digital Book Ecosystem** sharing the same **MongoDB** database and **Cloudinary** storage:
>
> | Repository | Platform | What It Is About |
> | :--- | :--- | :--- |
> | [**QrCode-Book-Physical-MobileApp**](https://github.com/Apiwat-Spice/QrCode-Book-Physical-MobileApp) *(this repo)* | Mobile App (React Native / Expo + Express API) | **For Readers**: Register with Email OTP, scan the QR code (or enter the code) from a physical book to unlock its digital copy, search their personal library, and read books in-app. |
> | [**QrCode-Book-Physical-Website**](https://github.com/Apiwat-Spice/QrCode-Book-Physical-Website) | Web Portal (Express + HTML/CSS/JS) | **For Admins & Librarians**: Upload books (cover + PDF), generate redeemable **Book Codes**, render printable **QR codes & barcodes**, view redemption analytics, manage app users/librarians, and revoke codes. |

---

## ✨ Features / Why Use It

Buyers of physical books often want a portable digital copy without purchasing the book twice. This mobile app bridges physical and digital reading by pairing one-time QR codes from the web portal with a personal mobile library.

- **Email + 6-Digit OTP Authentication**: Readers register with email and password, verify ownership via an OTP sent over Gmail (`nodemailer`), and stay signed in via MongoDB-backed sessions (`express-session` + `connect-mongo`).
- **QR Code Scanner & Manual Code Entry**: Claim digital editions by scanning the QR code printed inside a physical book (`expo-camera` in `ScanQR`) or entering the book code manually (`AddbyCode`).
- **Personal Digital Library**: Lists every book linked to the logged-in reader through `BookCodes`, complete with cover art and book descriptions (`Main_menu`, `Book_Decs`).
- **Library Search & In-App Reader**: Quickly search owned titles (`Search` -> `/api/books/search/:query`) and read unlocked books directly inside the app (`Reader`).
- **Profile & Session Control**: Inspect account details and securely destroy the server-side session on logout (`Profile`).
- **Cloud Asset Delivery**: Serves book covers and PDF files stored on **Cloudinary** and uploaded via the companion web portal or API (`multer`).

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** v18+ and **npm**
- **Expo Go** on Android/iOS (or an Android Emulator / iOS Simulator)
- A **MongoDB** connection string — use the same `MONGO_URI` as [QrCode-Book-Physical-Website](https://github.com/Apiwat-Spice/QrCode-Book-Physical-Website) so codes generated on the website unlock books in this app
- A **Cloudinary** account (for book covers and PDFs)
- A **Gmail** account with an [App Password](https://support.google.com/accounts/answer/185833) (for sending OTP verification emails)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Apiwat-Spice/QrCode-Book-Physical-MobileApp.git
   cd QrCode-Book-Physical-MobileApp
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file in the project root:
   ```env
   MONGO_URI=your_mongodb_connection_string
   CLOUDINARY_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret
   EMAIL_USER=your_gmail_address
   EMAIL_PASS=your_gmail_app_password
   ```

4. **Start the backend API and Expo app** (use two terminals)
   ```bash
   # Terminal 1 — Express backend (http://localhost:3000)
   node server.js

   # Terminal 2 — Expo mobile client
   npm run android   # or: npm run ios / npm run web / npm start
   ```

> **Physical device tip:** Screens currently point to `http://10.0.2.2:3000` (Android Emulator loopback). Update the API host in `Components/` to your computer's local LAN IP if testing on a physical phone.

---

## 💡 Usage

### Example: Registering via OTP and Fetching Your Unlocked Books

**Input (Login & Fetch Owned Books via API):**
```bash
# 1. Log in and store the session cookie
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -c cookies.txt \
  -d '{ "email": "reader@example.com", "password": "yourpassword" }'

# 2. Fetch books unlocked via QR / BookCodes for the logged-in user
curl http://localhost:3000/api/books/my-books -b cookies.txt
```

**Output (`200 OK`):**
```json
[
  {
    "_id": "67c1a2b3c4d5e6f7a8b9c0d1",
    "title": "Digital Startup Playbook",
    "coverImage": "https://res.cloudinary.com/.../cover.jpg",
    "pdfUrl": "https://res.cloudinary.com/.../book.pdf"
  }
]
```

### End-to-End Reader Flow

1. **Input**: Open the app -> register with email -> enter the 6-digit OTP from Gmail -> tap **Scan QR** (or **Add by Code**) and scan a code generated on [QrCode-Book-Physical-Website](https://github.com/Apiwat-Spice/QrCode-Book-Physical-Website).
2. **Output**: The `BookCode` is bound to your account, the book appears immediately on the **Home** shelf (`Main_menu`), and tapping it opens the in-app **Reader**.

---

## ⚙️ Configuration

| Variable / Setting | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `MONGO_URI` | Yes | — | MongoDB connection string shared with [QrCode-Book-Physical-Website](https://github.com/Apiwat-Spice/QrCode-Book-Physical-Website) (also stores sessions via `connect-mongo`) |
| `CLOUDINARY_NAME` | Yes | — | Cloudinary cloud name for book covers and PDF files |
| `CLOUDINARY_API_KEY` | Yes | — | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Yes | — | Cloudinary API secret |
| `EMAIL_USER` | Yes | — | Gmail address used by Nodemailer to send registration OTP codes |
| `EMAIL_PASS` | Yes | — | Gmail App Password for `EMAIL_USER` |
| Backend Port (`server.js`) | — | `3000` | Express API port (`http://localhost:3000`) |
| Client API Base (`Components/*.js`) | — | `http://10.0.2.2:3000` | Local backend URL for Android Emulator (replace with LAN IP on physical devices) |

---

## 🤝 Contributing & License

### Contributing

1. Fork this repository.
2. Create a feature branch: `git checkout -b feat/your-feature`.
3. Commit your changes: `git commit -m "feat: describe your change"`.
4. Push to your branch and open a Pull Request.

Because `Book`, `BookCodes`, and `User` collections are shared with [QrCode-Book-Physical-Website](https://github.com/Apiwat-Spice/QrCode-Book-Physical-Website), please ensure any database schema changes stay compatible across both repositories.

### License

No `LICENSE` file is currently included in this repository (built for educational/coursework use under **01418371 – Project Management and Digital Startup**).
