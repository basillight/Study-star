# OBSESSED SCORE ACADEMY – JAMB MASTER AI

## Overview

This repository contains a lightweight, fast‑loading, mobile‑friendly website that acts as a waiting‑list for the **JAMB MASTER AI** launch.  The site is built with **React** and **Vite** and styled with **Tailwind CSS**.

### Key requirements the site satisfies

* Clean dark‑navy/white design with blue accents.
* Hero section with a live second‑by‑second countdown to **5 January 2027**.
* A **Join the Waitlist** form that stores records in a Supabase `waitlist` table.
* Row‑level security (RLS) is enforced on the table – only the user who created a row can see it.
* Social contact via a floating WhatsApp button, hero button and a dedicated contact section.
* FAQ, about, subject‑combination and feature‑cards sections.
* Mobile‑first responsive layout.

## Setup

> **Prerequisites** – Node 18+ (or the environment you normally use for React projects) and a Supabase project with a `waitlist` table.

```bash
# Clone the repository
git clone <repo-url>
cd obssessed-score-academy

# Install dependencies
npm install

# Create a local copy of the environment file and fill in your keys
cp .env.example .env

# Run the dev server
npm run dev
```

The development server will be available at `http://localhost:5173`.  The site will automatically refresh when you modify source files.

## Supabase Configuration

1. Go to your Supabase dashboard.
2. Create a table called `waitlist` with the following schema.  Make sure it is public‑callable but not readable by anyone else.

| Column          | Type   | Description                               |
|-----------------|--------|-------------------------------------------|
| id              | uuid   | Default `uuid_generate_v4()`               |
| name            | text   | Full name of the registrant               |
| email           | text   | Registering email (unique)                |
| whatsapp        | text   | WhatsApp number, stored as a string       |
| target_score    | int    | Desired target score (e.g. 300)           |
| created_at      | timestamp | Automatically set to now (server side) |

3. Add an **INSERT** policy that allows anyone to insert into the table:

```sql
-- Allow any user to insert a waitlist row
create policy "Insert waitlist" on waitlist
for insert
with check (true);
```

4. Add a **SELECT** policy that restricts reads – only the row owner can see their own data (if using authenticated users), or keep it private:

```sql
-- Only allow the row owner to read their data
create policy "Read own waitlist" on waitlist
for select
using (auth.uid() = user_id);
```

> For the public form without authentication, you can simply keep the insert policy above and handle duplicate checking in the frontend code.  The table will still be writeable but not readable by other visitors.

5. Enable **RLS** on the table (set to `ON`).

## Running Tests

There are no automated tests included yet.  For manual verification you can:

1. Open the site on a mobile‑screen emulation or a real Android device.
2. Verify the countdown updates every second.
3. Submit the waitlist form; verify that the record appears in the Supabase database.
4. Check that duplicate emails are prevented.
5. Confirm that the WhatsApp links open with the correct number and pre‑filled message.

## Deployment

A simple deployment can be done with Vercel, Netlify or any static‑site host.

1. Build the production assets:

```bash
npm run build
```

2. Deploy `dist/` to your hosting provider.

Make sure the environment variables are available as `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in the hosting environment.

## Project Structure

```
src/
├─ components/           # Small reusable components (Button, WhatsAppButton, etc)
│  └─ pages/             # Full‑page views like Hero, About, etc.
├─ hooks/                # Custom hooks (useCountdown)
├─ supabase.js           # Supabase client initialization
├─ App.jsx               # App root with all page sections
├─ main.jsx              # Main entry point (mounts App)
├─ index.css             # Tailwind config + global styles
├─ index.html
├─ vite.config.js
├─ package.json
└─ README.md
```

## Environment Variables

Copy `.env.example` to `.env` and fill in your Supabase credentials:

```
VITE_SUPABASE_URL=your-project-url.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-public-key
```

These keys are safe to expose in frontend code because they only provide read access to public data and insert access to the `waitlist` table.

## Licensing

This project is released under the MIT license.

---

**Co-Authored-By: Claude Code**