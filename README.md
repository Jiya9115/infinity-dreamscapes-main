# Infinity Dreamscapes

A text-to-image generation platform. Users describe an image, optionally pick a style, and receive a generated image. Generation is metered with a credit system, and credits can be bought through a Stripe checkout running in test mode.

## Features

- Text-to-image generation with optional style presets
- User authentication and a personal image gallery
- Credit-based usage, with three purchasable tiers (Stripe test mode)
- Admin pages for users, generated images and payments
- Responsive interface built from accessible UI components

## Architecture

```
React + TypeScript (Vite)
        │
        ├── Supabase Auth / PostgreSQL  ── users, credits, images
        │
        └── Supabase Edge Functions (Deno)
              ├── generate-image   → Hugging Face Inference API (Stable Diffusion v1.5)
              ├── create-checkout  → Stripe Checkout (test mode)
              └── stripe-webhook   → adds credits after successful payment
```

The Hugging Face key and Stripe secrets live only in Supabase secrets. They never reach the browser.

## Tech stack

- **Front end:** React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query
- **Back end:** Supabase (Auth, PostgreSQL, Edge Functions)
- **AI:** Stable Diffusion v1.5 via the Hugging Face Inference API
- **Payments:** Stripe Checkout and webhooks (test mode)

## Getting started

```sh
git clone https://github.com/Jiya9115/infinity-dreamscapes-main.git
cd infinity-dreamscapes-main
npm install
npm run dev
```

Set these as Supabase secrets for the Edge Functions: `HF_API_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`.

## Notes

- The front end was scaffolded with Lovable and then extended.
- Payments run in Stripe test mode; no real charges are made.

## Author

Jiya Unadkat · [Portfolio](https://myportfolio-seven-ebon-40.vercel.app) · [LinkedIn](https://www.linkedin.com/in/jiya-unadkat-55647931a/)
