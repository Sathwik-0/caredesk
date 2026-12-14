# CareDesk

Clinic management web app with separate areas for admins, doctors and patients.

**Live:** https://caredesk-ten.vercel.app

## What's in it

| Area | Pages |
|---|---|
| Admin | Today's appointments, patients, doctors (including adding a doctor), invoices |
| Doctor | Dashboard, prescriptions, new prescription |
| Patient | Dashboard, book an appointment, profile |

Booking confirmations are sent by email.

## Stack

Next.js, TypeScript, Tailwind CSS, Supabase (auth and database), Resend (email), Spline and Framer Motion (landing page).

## Run locally

The app lives in the `caredesk/` subfolder.

```bash
cd caredesk
npm install
npm run dev
```

Create `caredesk/.env.local`:

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase public key |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only Supabase key |
| `RESEND_API_KEY` | Sending email |
| `RESEND_FROM_EMAIL` | Sender address |
| `NEXT_PUBLIC_APP_URL` | Public address of the app |
| `NEXT_PUBLIC_SPLINE_SCENE_URL` | Optional: replaces the landing page 3D scene |

## Database

The schema is not yet in this repository. The code uses these tables: `profiles`, `clinics`, `doctors`, `patients`, `appointments`, `prescriptions`, `invoices`.

## Deploying

See [caredesk/DEPLOY.md](caredesk/DEPLOY.md). Set the Vercel root directory to `caredesk`.
