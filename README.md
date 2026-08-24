<div align="center">

  <img src="public/images/sr_jewellery_logo.jpg" alt="SR Jewellery Collections Logo" width="160" style="border-radius: 50%; border: 3px solid #D4AF37; box-shadow: 0 10px 25px rgba(212,175,55,0.3);" />

  # 👑 SR Jewellery Collections
  ### *Luxury Indian Heritage E-Commerce Platform & SaaS Operations Portal*

  [![Next.js 14](https://img.shields.io/badge/Next.js-14.2.3-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
  [![React 18](https://img.shields.io/badge/React-18.3.1-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
  [![TypeScript 5](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
  [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
  [![Supabase](https://img.shields.io/badge/Supabase-Database_%26_Auth-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
  [![Vercel Deployment](https://img.shields.io/badge/Vercel-Deployment_Ready-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)
  [![OWASP Hardened](https://img.shields.io/badge/OWASP-Top_10_Hardened-22C55E?style=for-the-badge&logo=shield&logoColor=white)](#-security--compliance)
  [![Developed By Vision Verse24](https://img.shields.io/badge/Developed_By-Vision_Verse24-E1306C?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/vision_verse24)

  ---

  [**Executive Summary**](#-executive-summary) • [**Showcase Gallery**](#-real-jewellery-collection-showcase) • [**Key Features**](#-key-features) • [**Tech Stack**](#-tech-stack--architecture) • [**Quick Start**](#-quick-start-guide) • [**Admin Access**](#-admin-portal-setup--access) • [**Security**](#-security--owasp-hardening-compliance)

</div>

---

## 💎 Executive Summary

**SR Jewellery Collections** is an end-to-end, high-converting luxury Indian heritage e-commerce web platform paired with a feature-rich SaaS-style Admin Operations Portal. 

Engineered with a **3D perspective depth design language**, rich **Kundan, Polki & Gold theme**, and ultra-responsive layout, it provides a seamless shopping experience for customers and comprehensive enterprise management tools for store administrators.

> [!NOTE]
> 🚀 **Designed & Developed by**: **[Vision Verse24 (@vision_verse24)](https://instagram.com/vision_verse24)** — *Crafting high-performance digital experiences, modern web applications, and scalable e-commerce solutions.*

---

## 📸 Real Jewellery Collection Showcase

<div align="center">
  <table>
    <tr>
      <td align="center" width="25%">
        <img src="public/images/earrings_blue_lotus.jpg" width="100%" alt="Laher Cyan Blue Lotus Jhumka" style="border-radius: 8px;" /><br /><br />
        <b>Laher Cyan Blue Lotus</b><br />
        <sub><i>Handcrafted Kundan Jhumka</i></sub>
      </td>
      <td align="center" width="25%">
        <img src="public/images/earrings_emerald_dhara.jpg" width="100%" alt="Dhara Emerald Green Jhumka" style="border-radius: 8px;" /><br /><br />
        <b>Dhara Emerald Green</b><br />
        <sub><i>Heritage Floral Jhumka</i></sub>
      </td>
      <td align="center" width="25%">
        <img src="public/images/earrings_silver_emerald.jpg" width="100%" alt="AJ Art Silver Emerald Chandbali" style="border-radius: 8px;" /><br /><br />
        <b>AJ Art Silver Emerald</b><br />
        <sub><i>Royal Chandbali</i></sub>
      </td>
      <td align="center" width="25%">
        <img src="public/images/earrings_silver_ruby.jpg" width="100%" alt="Royal Silver Ruby Chandbali" style="border-radius: 8px;" /><br /><br />
        <b>Royal Silver Ruby</b><br />
        <sub><i>Classic Heritage Earring</i></sub>
      </td>
    </tr>
    <tr>
      <td align="center" width="25%">
        <img src="public/images/earrings_laher_royal_blue.jpg" width="100%" alt="Laher Royal Blue Lotus Jhumka" style="border-radius: 8px;" /><br /><br />
        <b>Laher Royal Blue</b><br />
        <sub><i>Royal Lotus Jhumka</i></sub>
      </td>
      <td align="center" width="25%">
        <img src="public/images/earrings_powder_pink_chandbali.jpg" width="100%" alt="Powder Pink Chandbali" style="border-radius: 8px;" /><br /><br />
        <b>Powder Pink Chandbali</b><br />
        <sub><i>Elegant Pastel Collection</i></sub>
      </td>
      <td align="center" width="25%">
        <img src="public/images/earrings_maroon_red_lotus_jhumka.jpg" width="100%" alt="Maroon Red Lotus Jhumka" style="border-radius: 8px;" /><br /><br />
        <b>Maroon Red Lotus</b><br />
        <sub><i>Bridal Edition Jhumka</i></sub>
      </td>
      <td align="center" width="25%">
        <img src="public/images/earrings_lavender_purple_chandbali.jpg" width="100%" alt="Lavender Purple Chandbali" style="border-radius: 8px;" /><br /><br />
        <b>Lavender Chandbali</b><br />
        <sub><i>Artisan Gemstone Series</i></sub>
      </td>
    </tr>
  </table>
</div>

---

## ✨ Key Features

### 🛍️ 1. Customer Storefront
* **🎨 3D Glassmorphism & Metallic Gold UI**: Dynamic interactive tilt cards (`card-3d`), golden gradients, smooth micro-interactions, and dark luxury aesthetics.
* **🔎 Instant Search & Smart Filtering**: Real-time multi-attribute search across categories (Kundan, Polki, Chandbali, Jhumka), price sorting, and instant stock indicators.
* **📲 100% Mobile & Cross-Device Optimized**: Pixel-perfect responsive rendering across smart phones, tablets, laptops, and 4K displays.
* **🛒 Cart & Wishlist Persistence**: Seamless session hydration via `localStorage` and React Context (`StoreContext`, `CartContext`), retaining active items even across full page reloads (`F5`).
* **🔐 Guest & Authenticated Guard**: Multi-step checkout guard protecting user profiles and keeping customer address books strictly isolated.
* **💳 Direct UPI 0% Commission Payment Gateway**: Dynamic QR code modal generated per order amount supporting Google Pay, PhonePe, Paytm, BHIM, and 12-digit UTR reference verification.
* **⭐ Customer Review & Rating System**: Interactive 5-star rating submission and review stream directly on product detail pages and order history.

### 🛡️ 2. Admin Operations Portal (`/admin/login`)
* **🔒 Role-Based Access Control (RBAC)**: Protected `/admin/*` routes guarded by Supabase Auth and middleware checks.
* **📊 Analytics Dashboard**: Real-time sales trends, order status breakdown (Confirmed, Packed, Shipped, Delivered), revenue metrics, and stock alerts.
* **📦 Product & Inventory Suite**: Complete CRUD operational dashboard for catalog management, stock replenishment, category mapping, and pricing updates.
* **📑 Order Lifecycle & Printable Tax Invoices**: Full order tracking with status progression and instant 1-click printable tax invoices (`/admin/orders/[id]/invoice`).
* **🎟️ Promo & Coupon Engine**: Create flat amount (₹) or percentage (%) discount codes with minimum purchase limits and expiry tracking.
* **💬 Customer Contact Desk**: Integrated message center for inbound inquiries with 1-click Direct Call, Email, and WhatsApp response triggers.
* **⚙️ Dynamic Store Profile Configuration**: Instantly update storefront contact details, social media links, store location, and WhatsApp contact numbers from the admin panel.

---

## 🛠️ Tech Stack & Architecture

| Layer | Technology | Description |
| :--- | :--- | :--- |
| **Frontend Framework** | ![Next.js](https://img.shields.io/badge/-Next.js_14-000000?style=flat-square&logo=next.js) | React 18, App Router, Server/Client Components |
| **Language** | ![TypeScript](https://img.shields.io/badge/-TypeScript_5-3178C6?style=flat-square&logo=typescript&logoColor=white) | Strict type safety across components and APIs |
| **Styling & Design** | ![Tailwind CSS](https://img.shields.io/badge/-Tailwind_CSS_3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) | Custom 3D tilt utility, Glassmorphic overlays, Metallic Gold palette |
| **Icons & UI Elements** | ![Lucide](https://img.shields.io/badge/-Lucide_React-F97316?style=flat-square) | Modern vector icon set |
| **Analytics & Charts** | ![Recharts](https://img.shields.io/badge/-Recharts-22C55E?style=flat-square) | Responsive sales analytics and revenue chart visualization |
| **Backend & Database** | ![Supabase](https://img.shields.io/badge/-Supabase_PostgreSQL-3ECF8E?style=flat-square&logo=supabase&logoColor=white) | PostgreSQL DB schema, Auth, RLS Policies, SSR client (`@supabase/ssr`) |
| **State Management** | ![React Context](https://img.shields.io/badge/-React_Context-61DAFB?style=flat-square&logo=react&logoColor=black) | Global Store Context + Cart State Hydrator |

<details>
<summary>📂 <b>View Directory Structure</b></summary>

```text
SR-Jewellery-Collections/
├── app/                      # Next.js App Router Pages & API routes
│   ├── admin/                # Admin Portal (Dashboard, Products, Orders, Coupons, Invoices)
│   ├── cart/                 # Customer Shopping Cart
│   ├── checkout/             # Payment & Address Entry
│   ├── login/                # User Authentication
│   ├── products/             # Product Details & Category Listings
│   ├── layout.tsx            # Root Layout with Navigation & Footer
│   └── page.tsx              # Landing Page / Storefront Showcase
├── components/               # Reusable UI Components
│   ├── admin/                # Admin Panel Components & Navigation
│   ├── customer/             # Customer Storefront (Navbar, Footer, Product Cards, UPI Modal)
│   └── ui/                   # Modular UI Elements (Buttons, Inputs, Badges)
├── context/                  # React Context Providers (Cart, User, Store Settings)
├── lib/                      # Helper Utilities, Supabase Clients, Schema Validations
├── public/                   # Static Assets, Logos & High-Res Jewellery Images
│   └── images/               # Product Catalog Images & Banners
├── supabase/                 # Supabase Migration Files & SQL Schemas
│   └── schema.sql            # Master PostgreSQL Table Schema & RLS Policies
├── README.md                 # Project Documentation
└── package.json              # Project Dependencies & Build Scripts
```
</details>

---

## 🚀 Quick Start Guide

### Prerequisites
* **Node.js**: v18.0.0 or higher
* **npm**: v9.0.0 or higher
* **Supabase Account**: (Optional for full backend features; local fallback supported)

### Step 1: Clone Repository
```bash
git clone https://github.com/YOUR_USERNAME/SR-Jewellery-Collections.git
cd SR-Jewellery-Collections
```

### Step 2: Install Dependencies
```bash
npm install
```

### Step 3: Configure Environment Variables
Create a `.env.local` file in the root directory:
```env
NEXT_PUBLIC_SUPABASE_URL=https://your-supabase-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-supabase-service-role-key
```

### Step 4: Run Local Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser to view the customer storefront.

---

## 🛡️ Admin Portal Setup & Access

1. Navigate to `http://localhost:3000/admin/login`
2. Create an admin user account via Supabase Auth Console or execute SQL:
```sql
UPDATE public.profiles 
SET role = 'ADMIN' 
WHERE email = 'admin@srjewellery.com';
```
3. Log in to access full inventory management, live order processing, coupon creation, and print tax invoices.

---

## 🌐 1-Click Production Deployment

This application is fully optimized for **Vercel** deployment out of the box.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/SR-Jewellery-Collections)

Or deploy directly via Vercel CLI:
```bash
npx vercel
```

---

## 🔒 Security & OWASP Hardening Compliance

SR Jewellery Collections has undergone comprehensive security audit and hardening:

* ✅ **OWASP Top 10 Hardened**: Role authorization guards, anti-tampering protection, IDOR prevention, and XSS sanitization.
* 🔐 **Middleware Protection**: Strict path routing preventing unauthorized access to `/admin/*`.
* 🛡️ **Sanitized Inputs & SQL Injection Defense**: Structured Zod validations and parameterized Supabase queries.
* 📄 **Security Audit Records**:
  * [`SECURITY_AUDIT.md`](file:///c:/Users/loq/Desktop/Cherry/Projects/Sushmitha%20Proj/SECURITY_AUDIT.md) — Vulnerability findings & fix logs
  * [`PRODUCTION_CHECKLIST.md`](file:///c:/Users/loq/Desktop/Cherry/Projects/Sushmitha%20Proj/PRODUCTION_CHECKLIST.md) — Pre-launch security checklist

---

## 🎨 Designed & Developed By: Vision Verse24

<div align="center">

  ### ⚡ **Vision Verse24** — *Ideas. Code. Impact.*

  [![DM on Instagram](https://img.shields.io/badge/DM_US_ON_INSTAGRAM-@vision__verse24-E1306C?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/vision_verse24)

</div>

> [!TIP]
> ### 💡 Need a Custom Website or Application?
> We design and build modern, high-converting e-commerce platforms, web applications, custom SaaS products, and academic projects!
> 
> * 🌐 **Business & E-Commerce Websites**: Custom themes, payment gateways, admin panels.
> * 🎓 **College & Final Year Projects**: High-quality full-stack web applications with complete documentation.
> * 🚀 **Deployment & Cloud Support**: Free Vercel, Supabase & domain setup assistance.
> 
> 📲 **Connect with us on Instagram**: [@vision_verse24](https://instagram.com/vision_verse24)

## 📄 License & Attribution

© 2026 **SR Jewellery Collections**. Built with precision and care in India 🇮🇳  
Developed by **[Vision Verse24](https://instagram.com/vision_verse24)**. All rights reserved.


