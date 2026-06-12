# OS Project - Resource Booking System

This project contains a frontend (`index.html`) and a Node.js backend with a C program (`backend/`) that calculates safe sequences using the Banker's Algorithm.


## How to host the Backend on Render

1. Go to [Render](https://render.com/) and sign in with GitHub.
2. Click **New +** and select **Web Service**.
3. Choose **Build and deploy from a Git repository** and connect your GitHub repository.
4. Fill in the following settings:
   - **Name**: `os-project-backend` (or whatever you like)
   - **Root Directory**: `backend` (this is very important!)
   - **Environment**: `Node`
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npm start`
5. Click **Create Web Service**. Render will install dependencies, compile your C code, and start the Node.js server.
6. Once deployed, Render will give you a URL like `https://os-project-backend.onrender.com`.

## How to host the Frontend on Vercel

1. Go to [Vercel](https://vercel.com/) and sign in with GitHub.
2. Click **Add New...** -> **Project**.
3. Import your GitHub repository.
4. **Important**: You do NOT need a framework. The defaults are fine.
5. Click **Deploy**.

## Final Step: Connect Frontend to Backend

Right now, your `index.html` has a `fetch` call at the very bottom:

```javascript
  function runAlgo() {
      fetch("https://online-resource-booking-system.onrender.com/run")
```

Once your backend is successfully running on Render, make sure to update this URL in `index.html` with your actual Render URL:

```javascript
  function runAlgo() {
      fetch("https://your-new-render-url.onrender.com/run")
```

Then commit and push the change to GitHub, and Vercel will automatically update your frontend!
