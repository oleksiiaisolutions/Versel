# Vacation Tracker (Supabase + Vite)

This is a clean version of the Vacation Tracker ready for deployment on Vercel.

## 🚀 How to Run Locally

1.  **Install Dependencies:**
    ```bash
    npm install
    ```

2.  **Environment Setup:**
    - Create a `.env.local` file in this directory.
    - Copy the keys from your Supabase Project Settings:
    ```env
    VITE_SUPABASE_URL=your_project_url
    VITE_SUPABASE_ANON_KEY=your_anon_key
    ```
    *(You can copy these from your old project's `.env.local`)*

3.  **Start Development Server:**
    ```bash
    npm run dev
    ```
    Open the link shown in the terminal (usually `http://localhost:5173`).

## ☁️ How to Deploy to Vercel

1.  Go to [Vercel.com](https://vercel.com/) and Log in.
2.  Click **"Add New..."** -> **"Project"**.
3.  Import this repository (or upload the `vacation-tracker-vercel` folder).
4.  **Important:** In the "Environment Variables" section of the deployment screen:
    - Add `VITE_SUPABASE_URL` with your value.
    - Add `VITE_SUPABASE_ANON_KEY` with your value.
5.  Click **Deploy**.

## 🛠 Project Structure

- `src/` - Application logic (Supabase client, UI logic).
- `index.html` - Entry point.
- `vite.config.js` - Build configuration.
