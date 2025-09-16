# Google Clone 🔍

A simple **Google Search Clone** built with **React.js**, **Firebase**, and **Material-UI**, using the official [Google Custom Search API](https://developers.google.com/custom-search/v1/overview).

👉 **Live Demo:** [Coming Soon](https://github.com/anshuldeewan)

---

## 🚀 Features

* Google-like search UI
* Real search results powered by Google Custom Search API
* Responsive design using Material-UI
* Firebase hosting support

---

## 🛠️ Tech Stack

* [React.js](https://reactjs.org/) – Frontend framework
* [Material-UI](https://mui.com/) – Styling & components
* [Firebase](https://firebase.google.com/) – Hosting
* [Google Custom Search API](https://developers.google.com/custom-search) – Search results

---

## ⚡ Getting Started

**1. Clone the repository**

```
git clone https://github.com/anshuldeewan/google-clone.git
cd google-clone
```

**2. Install dependencies**

```
npm install
```

**3. Add your API keys**

* Create a `.env` file in the root folder and add:

  ```
  REACT_APP_GOOGLE_API_KEY=your_google_api_key
  REACT_APP_SEARCH_ENGINE_ID=your_search_engine_id
  ```
* (Optional) Add your Firebase config in `firebase.js`.

**4. Start the app**

```
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📦 Available Scripts

* `npm start` → Run the app in development mode
* `npm run build` → Build the app for production
* `npm test` → Run tests (if available)
* `npm run eject` → Eject configuration (not reversible)

---

## 🌐 Deployment (Firebase Hosting)

**Step 1: Install Firebase CLI**

```
npm install -g firebase-tools
```

**Step 2: Login to Firebase**

```
firebase login
```

**Step 3: Initialize Firebase in your project**

```
firebase init
```

* Select **Hosting**
* Choose your Firebase project (or create a new one)
* Set `build` as your public directory
* Configure as a single-page app: **Yes**

**Step 4: Build the project**

```
npm run build
```

**Step 5: Deploy**

```
firebase deploy
```

🎉 Your project will now be live at:
`https://<your-project-id>.web.app`

---

## 📸 Screenshot

<img width="2554" height="1326" alt="image" src="https://github.com/user-attachments/assets/7b5cc3ca-0b6a-4952-ae1b-ff3ba8ca5817" />
<img width="2559" height="1326" alt="image" src="https://github.com/user-attachments/assets/60fe15d7-7728-4d8d-b9b7-e8ed30b0d737" />

---

## 👤 Author

**Anshul Deewan**
🔗 [GitHub Profile](https://github.com/anshuldeewan)

---

⭐ If you like this project, give it a star on GitHub!
