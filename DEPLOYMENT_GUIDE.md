# 🚀 Vacation Tracker - Verification & Deployment Guide

This guide details how to verify the application functionality locally and deploy it to Vercel.

## 🛠 1. Prerequisites

Before starting, ensure you have:
1.  **Node.js installed** (Run `node -v` to check).
2.  **Supabase Project** created with `employees` and `requests` tables from `schema.sql`.
3.  **Supabase API Keys** (`Project URL` and `anon public key`) from your Supabase Dashboard settings.

---

## ✅ 2. Local Verification (How to Check)

Follow these steps to run the app locally and verify all features are working.

### Step 2.1: Setup Environment
1.  In the project root, make sure you have a `.env.local` file.
2.  It should contain your specific Supabase keys:
    ```env
    VITE_SUPABASE_URL=https://your-project-id.supabase.co
    VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5c...
    ```

### Step 2.2: Install & Run
Open your terminal in the project folder and run:
```bash
npm install
npm run dev
```
> You should see a message like:  
> `➜  Local:   http://localhost:5173/`

Click the link to open the app in your browser.

### Step 2.3: Functional Testing Checklist
Perform these actions to ensure the connection to Supabase and logic is correct:

1.  **Test: Add Team Member**
    *   Click **+ Add New** in the sidebar.
    *   **Name**: `Test User`
    *   **Birthday**: `01-01` (Use distinct day/month)
    *   **Start Date**: `01-01-2023`
    *   Click **Create Employee**.
    *   *Expected Result*: The modal closes, "Test User" appears in the sidebar, and their details load.

2.  **Test: View Statistics**
    *   Select "Test User" from the sidebar.
    *   Check **Regular Earned**. (Example: if simulating June, should be 12 days).
    *   Check **Available Balance**.

3.  **Test: Log Vacation Request**
    *   In the "Log Vacation" form (bottom right):
    *   **Date**: `15-05-2024` (Any future date)
    *   **Days**: `2`
    *   Click **Confirm**.
    *   *Expected Result*: The "Used" count increases by 2. The "History" panel appears showing the request.

4.  **Test: Birthday Bonus (Optional)**
    *   Set the "Simulate Date" input (top header) to the user's birthday month (e.g., `01-01-2024`).
    *   *Expected Result*: You should see a "Party Popper" badge: `🎉 Birthday Bonus Available!`.
    *   The **Available Balance** should increase by 1.

5.  **Test: Delete Employee**
    *   Click the **Delete** button next to the employee name.
    *   Confirm the dialog.
    *   *Expected Result*: Employee is removed from the list.

---

## ☁️ 3. Deployment (Vercel)

Vercel is the recommended host for Vite applications.

### Step 3.1: Preparation
1.  Push your code to a Git repository (GitHub, GitLab, or Bitbucket).
    *   *Alternatively, you can deploy using the Vercel CLI from your terminal, but Git integration is easier.*

### Step 3.2: Create Project on Vercel
1.  Log in to [Vercel.com](https://vercel.com).
2.  Click **Add New...** > **Project**.
3.  **Import** your `vacation-tracker-vercel` repository.
4.  (If using a monorepo, select the root directory, otherwise leave default).

### Step 3.3: Configure Environment Variables (CRITICAL)
In the "Configure Project" screen, look for **Environment Variables**. You MUST add these two:

| Key | Value |
| :--- | :--- |
| `VITE_SUPABASE_URL` | Your Supabase Project URL |
| `VITE_SUPABASE_ANON_KEY` | Your Supabase Anon Key |

> **Note:** Vercel automatically detects `Vite`, so the "Build Command" (`vite build`) and "Output Directory" (`dist`) should be correct by default.

### Step 3.4: Deploy
1.  Click **Deploy**.
2.  Wait ~1 minute for the build to finish.
3.  Once complete, you will get a live URL (e.g., `https://vacation-tracker-xi.vercel.app`).
4.  Open the link and perform a quick check (same as Step 2.3) to ensure the database connection works in production.

---

### ⚠️ Common Troubleshooting

*   **White Screen / Loading Forever?**
    *   Check the browser console (F12). If you see 401 or 500 errors, your **Environment Variables** are likely missing or incorrect in Vercel.
*   **"Supabase keys missing" in Console?**
    *   Re-check Step 3.3. You usually need to redeploy after adding environment variables if you forgot them initially.
