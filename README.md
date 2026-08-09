Here's a complete README for your project:

---

# 📚 The Manga Corner

A cozy, personal manga tracker built with vanilla JavaScript and Firebase. Track your reading progress, rate your favorites, organize by genre, and browse your collection through a beautiful 3D bookshelf interface.
---

## ✨ Features

- **🔐 Private & Secure** — Google OAuth login, owner-only access
- **☁️ Cloud Sync** — All data saved to Firebase Firestore in real-time
- **📖 3D Bookshelf Home** — Animated scrolling shelves for Currently Reading, Completed, Plan to Read, and Dropped
- **⭐ 10-Star Rating** — Rate manga from 1–10 with an interactive star system
- **🏷️ Genre Management** — Auto-sorted A–Z genres with include/exclude filtering
- **📸 Photo Gallery** — Upload and view favorite panels/screenshots with a lightbox viewer
- **📑 Chapter Tracking** — Log favorite chapters with reasons, quick +/- controls for progress
- **📅 Year of Creation** — Track when each manga was published
- **🔍 Smart Search & Filters** — Search by title or alternative titles, filter by status, genre, and more
- **🌙 Dark Mode** — Toggle between cozy light and dark themes
- **📱 Responsive Design** — Works beautifully on desktop, tablet, and mobile

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Vanilla JavaScript (ES Modules), HTML5, CSS3 |
| **Backend/DB** | Firebase Firestore (NoSQL) |
| **Auth** | Firebase Authentication (Google Sign-In) |
| **Hosting** | Static (Firebase Hosting / any static host) |
| **Styling** | CSS Variables, custom animations, responsive grid |

---

## 🚀 Setup

### 1. Clone or download the project

```bash
git clone <your-repo-url>
cd manga-corner
```

### 2. Configure Firebase

Open `app.js` and replace the `firebaseConfig` with your own Firebase project credentials:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.firebasestorage.app",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### 3. Set the owner email

In `app.js`, change the `OWNER_EMAIL` to your Google account:

```javascript
const OWNER_EMAIL = "your-email@gmail.com";
```

### 4. Deploy

Since this is a static site with Firebase modules loaded via CDN, you can deploy it anywhere:

- **Firebase Hosting** (recommended)
- **GitHub Pages**
- **Netlify / Vercel**
- Or simply open `index.html` locally for testing

---

## 📁 File Structure

```
manga-corner/
├── index.html          # Main HTML structure (pages, modals, layout)
├── app.js              # All JavaScript logic (auth, state, rendering, Firebase)
├── styles.css          # All styling (themes, animations, responsive)
├── mascot.png          # App mascot (chibi with manga stack)
├── hero.jpg            # Hero background (cozy library)
├── hero-bg.jpg         # Alternative hero background
├── empty-state.png     # Empty shelf illustration
└── README.md           # This file
```

---

## 🎨 Pages

| Page | Route | Description |
|------|-------|-------------|
| **Home** | `#` | 3D bookshelf overview of your collection |
| **Add Manga** | `#add` | Form to add a new manga with all details |
| **My List** | `#list` | Grid view with search, filters, sort, and pagination |
| **Detail** | `#detail/:id` | Full manga view with edit mode, photos, chapters |

---

## 🖼️ Visual Highlights

### 3D Bookshelf
Your home page displays manga as realistic 3D books on wooden shelves. Hover to lift a book, click to open a detailed modal.

### Book Open Modal
Clicking a book on the shelf opens an animated "open book" modal showing cover, title, badges, rating, and synopsis.

### Lightbox
Click any photo in the gallery to open a fullscreen lightbox with keyboard navigation (← → ESC).

---

## 🧩 Data Model

Each manga document in Firestore contains:

```javascript
{
  id: "manga_timestamp_random",
  title: "Manga Title",
  otherTitles: "Alt Title 1\nAlt Title 2",
  genre: ["Action", "Romance"],
  mangaStatus: "Ongoing" | "Completed (at chapter 100)" | "Stopped (at chapter 50)",
  myStatus: "Didn't start yet" | "In Chapter 42" | "Completed" | "Dropped (at chapter 10)",
  summary: "Description text...",
  cover: "data:image/jpeg;base64,...",
  rating: 8,           // 0–10
  year: "2020",
  favoriteChapters: [{ number: 1, reason: "Amazing intro!" }],
  favoritePhotos: ["data:image/..."],
  createdAt: "2026-08-09T12:00:00.000Z"
}
```

---

## 🌙 Themes

Toggle between **Cozy Light** (cream/pink) and **Dark** (deep brown) modes. Your preference is saved in `localStorage`.

---

## 🔒 Privacy

This app is **private by design**. Only the email address set in `OWNER_EMAIL` can sign in and view the data. All other users are immediately signed out.

---

## 📝 Notes

- Photos and covers are stored as **Base64 strings** in Firestore (resized to max 1200px to stay within limits).
- Genres are auto-sorted A–Z and synced across all devices.
- The app includes migration logic to upgrade older manga entries when new fields are added.

---

## 💖 Credits

- **Design & Code** — Built with love for personal manga collections
- **Icons** — Inline SVGs throughout
- **Fonts** — Nunito & Quicksand via Google Fonts

---

*Happy reading! 📖✨*
