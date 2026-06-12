# PGStay

PGStay is a student accommodation platform for discovering verified PGs, hostels, and rental rooms near colleges. It includes student browsing flows, owner onboarding, authentication, image uploads, and owner listing management.

## Features

- Browse PG and hostel listings with filters, sorting, pagination, and responsive layouts.
- View detailed property pages with images, amenities, pricing, rules, and contact actions.
- Firebase Authentication with email/password and Google sign-in.
- Role-based flows for students and property owners.
- Owner onboarding wizard for property details, photos, facilities, and verification info.
- Cloudinary image uploads for listing photos.
- Firestore-backed owner dashboard for listing management.
- Supabase user profile and role storage.
- Reusable UI components powered by shadcn/ui and Radix UI.

## Tech Stack

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-12-FFCA28?logo=firebase&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-2-3ECF8E?logo=supabase&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-Uploads-3448C5?logo=cloudinary&logoColor=white)

## Folder Structure

```text
pgstay/
├── app/
│   ├── browse/
│   ├── owner/
│   │   ├── dashboard/
│   │   └── onboarding/
│   ├── property/[id]/
│   ├── search/
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── ui/
│   ├── add-property-wizard.tsx
│   ├── auth-context.tsx
│   ├── auth-modal.tsx
│   ├── header.tsx
│   ├── property-card.tsx
│   └── property-details-content.tsx
├── hooks/
├── lib/
│   ├── firebase.ts
│   ├── supabase.ts
│   └── utils.ts
├── public/
├── styles/
├── .env.example
├── package.json
└── README.md
```

## Setup and Installation

### Prerequisites

- Node.js 20 or newer
- npm
- Firebase project with Authentication and Firestore enabled
- Supabase project with a `users` table
- Cloudinary account with an unsigned upload preset

### Frontend Setup

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

2. Install dependencies:

```bash
npm install
```

3. Create a local environment file:

```bash
cp .env.example .env.local
```

4. Fill `.env.local` with your Firebase, Supabase, and Cloudinary values.

5. Start the development server:

```bash
npm run dev
```

6. Open the app:

```text
http://localhost:3000
```

### Backend and Services Setup

This project does not include a custom Node/Express backend. It uses managed services:

- Firebase Authentication for login and signup.
- Firestore for property listings.
- Supabase for user role/profile records.
- Cloudinary for property image uploads.

Create the required projects in those services, then add their public client configuration values to `.env.local`.

## Environment Variables

Use `.env.example` as the reference and create `.env.local` for local development.

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=
NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET=
```

Do not commit `.env.local` or any file containing real credentials.

## Run Locally

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Start the production server after building:

```bash
npm run start
```

Run TypeScript checks:

```bash
npx tsc --noEmit
```

Run linting:

```bash
npm run lint
```

## Screenshots

Add screenshots manually after pushing or deploying the project.

| Page | Screenshot |
| --- | --- |
| Home | `public/screenshots/home.png` |
| Browse PGs | `public/screenshots/browse.png` |
| Property Details | `public/screenshots/property-details.png` |
| Owner Dashboard | `public/screenshots/owner-dashboard.png` |

## API Endpoints

There are no custom API routes in this project currently.

External service operations used by the app:

- Firebase Auth: email/password signup, email/password login, Google login, logout.
- Firestore: create, read, and delete documents in the `properties` collection.
- Supabase: read and upsert rows in the `users` table.
- Cloudinary: upload listing images through an unsigned upload preset.

## Notes Before Publishing

- Keep all real credentials in `.env.local`.
- Review Firebase, Supabase, Firestore, and Cloudinary security rules before public launch.
- Replace demo listing data with Firestore-backed listing reads for the student browsing flow.
- Add screenshots under `public/screenshots/` when ready.
