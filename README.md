# Seaside Villa — Booking Website & Hotel Backoffice

A full-stack booking platform for a small holiday rental with a spa/wellness section. Guests check availability and book online; the owner manages rooms, allotments, offers, bookings and marketing from an admin backoffice.

> This repository is a **showcase**: screenshots and a short demo recording. All names, prices and contact details shown are demo data; photos are from Unsplash. Source code is available on request.

![Demo](seaside-villa-demo.gif)

## Screenshots

**Home page**
![Home](screenshots/home.jpg)
![Home gallery](screenshots/home-gallery.jpg)

**Online booking** — availability search with offers and price breakdown
![Booking](screenshots/booking.jpg)

**Admin dashboard** — bookings, room types, offers, visitor tracking and revenue chart
![Admin dashboard](screenshots/admin-dashboard.jpg)

**Hotel calendar** — multi-month availability view with quick manual reservations
![Hotel calendar](screenshots/admin-calendar.jpg)

## Features

**Public site**
- Room availability calendar and online booking flow
- Early-booking and other offers (percentage or flat discount)
- Cart and checkout with Stripe and PayPal, coupons and gift cards
- Spa treatments, packages and a multi-step appointment wizard
- Five languages (EN, DE, FR, IT, NL), cookie banner, promo pop-ups

**Admin backoffice**
- Dashboard with KPIs and revenue/booking charts
- Room types, allotments, release days, minimum stay and rate overrides
- Hotel calendar with manual reservations and closures
- Bookings, revenue report, guests CRM and email campaigns (SMTP)
- Visitor and campaign tracking, Google Ads / Meta pixel settings
- Editable site texts and images, media library

## Tech stack

Next.js 15 (App Router) · React 19 · TypeScript · Prisma · SQLite / PostgreSQL · NextAuth · Tailwind CSS · Zustand · React Hook Form + Zod · Stripe · PayPal · Nodemailer · Recharts

Deployed in production on a Plesk/Node.js host.

## Author

George Limnios — web developer in Crete, Greece
