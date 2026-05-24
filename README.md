# 🛒 ShopFusion — AI-Powered Hyperlocal Multi-Vendor Commerce Platform

ShopFusion is a modern, high-fidelity, full-stack Next.js 14 super-app designed to unify hyperlocal shopping experiences. Users can purchase groceries, order food delivery from local restaurants, buy electronics, and schedule rides — all grouped into a single unified checkout, split by vendor location, and processed securely via Stripe.

## ✨ Features

- **Secure Authentication:** Integrated secure authentication utilizing Supabase Auth.
- **Hyperlocal Order Split System:** Dynamic cart engine splits user transactions into dedicated hyperlocal order waves by vendor and category.
- **Stripe Payment Gateway:** End-to-end payment integration using the Stripe SDK creating verified PaymentIntent sessions.
- **Multi-Vendor Inventory & Storage:** Seller Portal supporting direct drag-and-drop product catalog creation with Supabase Storage.
- **Real-Time Admin Analytics & AI Fraud Engine:** Dynamic analytics dashboard fetching live revenue aggregates using Postgres CDC WebSockets.

## 📸 Screenshots

*(Add screenshots here showing the Homepage, Admin Dashboard, and Checkout process)*
- `![Homepage Demo](/docs/home.png)`
- `![Seller Portal](/docs/seller.png)`

## 💻 Tech Stack

- **Framework**: [Next.js 14 (App Router)](https://nextjs.org/)
- **Database & Backend Services**: [Supabase](https://supabase.com/)
- **Payment Processing**: [Stripe](https://stripe.com/)
- **UI Styling**: Vanilla CSS / Tailwind CSS
- **Animations**: [Framer Motion](https://www.framer.com/motion/)
- **Icons**: [Lucide React](https://lucide.dev/)

## 🚀 Installation Steps

### Prerequisites
- Node.js (v18.x or later)
- Supabase Project
- Stripe Developer Account

### 1. Clone & Setup Workspace
```bash
git clone https://github.com/nagarajhela/shoppingS_app.git
cd shoppingS_app
```

### 2. Install Dependencies
```bash
npm install
```

## ⚙️ Environment Variables Setup

Create a `.env` file in the root directory and copy the variables from `.env.example`:
```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-public-anon-key
SUPABASE_JWT_SECRET=your-supabase-jwt-secret-key
STRIPE_SECRET_KEY=sk_test_your_secret_stripe_key
STRIPE_WEBHOOK_SECRET=whsec_your_stripe_webhook_signing_secret
```

## 🛠️ Supabase Setup

Execute these configurations inside your Supabase SQL Editor:
- Redefine custom roles query check:
  ```sql
  CREATE OR REPLACE FUNCTION public.user_role()
  RETURNS text AS $$
    SELECT role::text FROM public.users WHERE id = auth.uid();
  $$ LANGUAGE sql STABLE SECURITY DEFINER;
  ```
- Set up the public storage bucket named `product-images` and enable insert/read RLS policies.

## 💳 Stripe Setup

1. Get your API keys from the Stripe Dashboard (Test Mode).
2. Set `STRIPE_SECRET_KEY` in your `.env` file.
3. For local webhooks, use Stripe CLI: `stripe listen --forward-to localhost:3000/api/webhooks/stripe`
4. Set the generated webhook secret to `STRIPE_WEBHOOK_SECRET`.

## 📖 Usage Guide

Launch Local Dev Server:
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.
- **Customers**: Browse products, add to cart, and checkout.
- **Sellers**: Access `/dashboard/seller` to manage inventory.
- **Admins**: Access `/dashboard/admin` to view live analytics.

## 📂 Folder Structure

```text
├── app/
│   ├── api/
│   ├── dashboard/
│   ├── product/[id]/page.tsx
│   ├── globals.css
│   └── page.tsx
├── components/
├── supabase/
├── tsconfig.json
└── package.json
```

## ☁️ Deployment Instructions

1. Push your code to a GitHub repository.
2. Link the repository to [Vercel](https://vercel.com/) or another Next.js compatible host.
3. Configure the Environment Variables in the hosting provider's dashboard.
4. Run deployment. Ensure your Supabase and Stripe are configured for production (using production keys).

## 🔮 Future Improvements

1. **Interactive Delivery Tracking**: Connect rider coordinates using live Mapbox interfaces.
2. **Dynamic Product Recommendations**: Connect OpenAI or local LLM pipelines to evaluate and recommend matches to users.
3. **Multi-Currency Support**: Expand the checkout endpoint to handle global Stripe payments in local denominations.

## ✍️ Author Information

- **Nagaraj Hela** — [GitHub](https://github.com/nagarajhela)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
