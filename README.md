# NGNTD Store - E-Commerce Platform

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-ngntd.my.id-blue?style=for-the-badge)](https://ngntd.my.id)
[![Next.js](https://img.shields.io/badge/Next.js-16.0.4-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-black?style=flat-square&logo=vercel)](https://vercel.com)
[![Supabase](https://img.shields.io/badge/Database-Supabase-green?style=flat-square&logo=supabase)](https://supabase.com)

> A modern, full-stack e-commerce platform for NGNTD clothing brand, built with Next.js, Supabase, and deployed on Vercel.

---

## 🎯 Project Overview

**NGNTD Store** is a production-ready e-commerce web application featuring a modern UI/UX, admin panel for content management, and seamless checkout integration with WhatsApp and QRIS payment.

**Live Website:** [ngntd.my.id](https://ngntd.my.id)

---

## ✨ Key Features

- 🎨 **Modern UI/UX** - Responsive design with smooth animations (Framer Motion)
- 🛒 **Shopping Cart** - Context-based cart management with real-time updates
- 📱 **Mobile Optimized** - Fully responsive across all devices
- 🔐 **Admin Panel** - Secure CMS for managing products and collections
- 📸 **Image Management** - Drag-and-drop upload to Supabase Storage
- 💬 **WhatsApp Checkout** - Direct order integration with WhatsApp
- 💳 **QRIS Payment** - Indonesian digital payment integration
- ⚡ **Fast Performance** - Optimized with Next.js 16 and Vercel Edge Network

---

## 🛠️ Tech Stack

### Frontend

- **Framework:** Next.js 16.0.4 (React 19)
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4
- **Animations:** Framer Motion
- **Icons:** Lucide React

### Backend & Database

- **Database:** Supabase (PostgreSQL)
- **Storage:** Supabase Storage
- **API:** Next.js API Routes
- **Authentication:** PIN-based admin access

### Deployment

- **Platform:** Vercel (Serverless)
- **DNS:** Cloudflare (DDoS protection)
- **SSL:** Automatic (Let's Encrypt)
- **Domain:** [ngntd.my.id](https://ngntd.my.id)

---

## 📸 Screenshots

### Homepage

![Homepage - Hero Section with Product Collage](screenshots/homepage.png)
*Modern hero section featuring product collage and brand story*

### Collections Page

![Collections - Product Showcase](screenshots/collections.png)
*Three main collections: Pilot Project, You Can Be Superhero, and L.O.L Collection*

---

## 🚀 Features Breakdown

### User Features

- Browse product collections with high-quality images
- Interactive image gallery with thumbnail navigation
- Size chart with detailed measurements
- Add to cart with quantity selection
- Checkout form with address persistence (localStorage)
- WhatsApp order integration
- QRIS payment modal

### Admin Features

- PIN-protected admin panel
- Create, edit, and delete collections
- Upload multiple images per product
- Real-time preview of changes
- Image management via Supabase Storage

### Technical Features

- Server-side rendering (SSR) for SEO
- Client-side routing with Next.js App Router
- Context API for state management
- Error boundaries for graceful error handling
- Toast notifications for user feedback
- Skeleton loading states
- Back-to-top button for UX

---

## 🏗️ Architecture

```
User Request
     ↓
Cloudflare DNS (DDoS Protection)
     ↓
Vercel Edge Network
     ↓
Next.js Application (Node.js Runtime)
     ↓
Supabase (PostgreSQL + Storage)
```

---

## 📊 Project Highlights

- ✅ **Production Ready** - Deployed and accessible at [ngntd.my.id](https://ngntd.my.id)
- ✅ **Fully Responsive** - Optimized for mobile, tablet, and desktop
- ✅ **SEO Optimized** - Dynamic metadata and Open Graph tags
- ✅ **Secure** - Environment variables for sensitive data
- ✅ **Scalable** - Serverless architecture on Vercel
- ✅ **Fast** - Edge network delivery and optimized images

---

## 🔗 Links

- **Live Website:** [ngntd.my.id](https://ngntd.my.id)
- **Admin Panel:** [ngntd.my.id/admin](https://ngntd.my.id/admin)
- **Detailed Walkthrough:** [WALKTHROUGH.md](WALKTHROUGH.md)

---

## 👨‍💻 Developer

**Panud007**

- GitHub: [@panud007](https://github.com/panud007)

---

## 📄 License

This project is for portfolio demonstration purposes.

---

**Built with ❤️ using Next.js, Supabase, and Vercel**
