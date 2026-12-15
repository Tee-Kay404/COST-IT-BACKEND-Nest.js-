# COST-IT Backend API (NestJS)

🏗️ **COST-IT API** — Scalable, Modular RESTful Backend for the Construction Commerce Ecosystem.

**COST-IT** is a digital-first construction e-commerce marketplace empowering suppliers, contractors, and individual buyers to seamlessly buy, sell, and procure construction materials, heavy machinery, tools, and professional services. This repository contains the architectural layout of the **NestJS + TypeScript + PostgreSQL** backend that powers the COST-IT web and mobile applications.

---

## 📁 Project Architecture (Portfolio Showcase)sssssss

> **Note:** To respect company confidentiality and intellectual property, proprietary business logic, database credentials, and internal configurations have been omitted from this public repository. The complete directory tree, modular domain layout, TypeORM entity structure, and `.ts` file organization are preserved to showcase the backend architecture and engineering contributions.

```text
├── bruno/COST-IT_API/                # Bruno API Collection & environment specs
│   ├── Auth/                         # Login, Google OAuth, SMS/Email OTP & password flows
│   ├── Billing/                      # Vendor subscription & billing endpoints
│   ├── Chat/                         # Buyer-vendor messaging endpoints
│   ├── Product/
│   │   ├── Categories/               # Construction category catalog endpoints
│   │   ├── Product-Listing/          # Vendor CRUD & Cloudinary multi-image upload specs
│   │   ├── Products/                 # Trending, For-You, Special Offers & Services feeds
│   │   └── Saved-Products/           # Buyer wishlist / saved listings endpoints
│   ├── Search/                       # Full-text & filtered marketplace search
│   └── User/                         # Registration, OTP generation & profile photo upload
├── src/
│   ├── auth/                         # Authentication & Authorization domain
│   │   ├── dto/                      # Validated auth request DTOs
│   │   ├── providers/                # JWT issuance, Google OAuth2 & OTP verification service
│   │   ├── types/                    # Auth payload & token interfaces
│   │   ├── auth.controller.ts        # Auth routes (/auth/*)
│   │   └── auth.module.ts            # Auth module definition
│   ├── common/                       # Cross-cutting infrastructure modules
│   │   ├── guards/                   # JWT authentication & role/permission guards
│   │   ├── mailer/                   # Transactional email service (Nodemailer / Resend)
│   │   │   └── templates/            # 12 Handlebars (.hbs) transactional email templates
│   │   ├── sms/                      # Twilio SMS OTP delivery service
│   │   └── utils/                    # Shared utility providers & helper endpoints
│   ├── custom-validator/             # Custom class-validator decorators (e.g., phone numbers)
│   ├── database/                     # Persistence & seeding layer
│   │   ├── seed/                     # Initial construction categories & marketplace seeders
│   │   ├── typeorm.config.ts         # PostgreSQL + TypeORM connection configuration
│   │   └── typeorm.entities.ts       # Centralized entity registration
│   ├── product/                      # Marketplace Catalog & Vendor Listings domain
│   │   ├── product_category/         # Construction categories CRUD, DTOs & TypeORM entity
│   │   └── products/
│   │       ├── dtos/                 # Product listing, query filter & special offer DTOs
│   │       ├── entity/               # Products, SavedProduct & SpecialOffer TypeORM entities
│   │       ├── upload/               # Multer + Cloudinary media upload pipeline
│   │       ├── product.controller.ts # Marketplace & vendor listing endpoints
│   │       └── product.module.ts     # Product domain module
│   ├── users/                        # User & Vendor Account management domain
│   │   ├── dtos/                     # User registration & OTP generation DTOs
│   │   ├── providers/                # User profile & account lifecycle service
│   │   ├── user.entity.ts            # User TypeORM entity
│   │   ├── users.controller.ts       # User routes (/users/*)
│   │   └── users.module.ts           # Users domain module
│   ├── utils/
│   │   ├── cache/                    # Global Redis cache module (cache-manager-redis)
│   │   ├── generators/               # OTP, slug & unique identifier generators
│   │   └── interfaces/               # Standardized API response & pagination interfaces
│   ├── app.module.ts                 # Root application module, Throttler & AdminJS setup
│   └── main.ts                       # Application bootstrap, ValidationPipe & Swagger setup
└── test/                             # End-to-End (E2E) Supertest + Jest test suite
```

---

## 🚀 Key Backend Capabilities & Engineering Highlights

- **🔐 Multi-Channel Authentication & Security (`src/auth`, `src/common/guards`):**
  - Stateless **JWT Authentication** with custom route guards.
  - **Google OAuth 2.0** integration (`google-auth-library`, `googleapis`) for seamless one-tap mobile/web sign-in.
  - Multi-step **Email & SMS OTP Verification** for registration, phone number verification, email updates, and password recovery.
  - API rate-limiting and brute-force protection via `@nestjs/throttler`.
- **📦 Construction Marketplace & Vendor Listings (`src/product`):**
  - Full lifecycle management for vendor product and service listings (`Create`, `Update`, `Delete`, `My Listings`).
  - Curated marketplace discovery feeds: **Trending Products**, **For You Recommendations**, **Popular Construction Services**, and **Time-Bound Special Offers / Discounts**.
  - Advanced search and multi-parameter filtering (`product_query.dto.ts`) across categories, price ranges, and locations.
  - Buyer bookmarking / wishlist management (`saved_product.entity.ts`).
- **☁️ Cloud Media Processing (`src/product/products/upload`):**
  - Multi-file image upload pipeline built with **Multer** and **Cloudinary** for product galleries and user profile avatars.
- **📧 Transactional Email & SMS Engine (`src/common/mailer`, `src/common/sms`):**
  - **12 Handlebars (`.hbs`) email templates** powered by **Resend / Nodemailer** covering welcome emails, OTP verification, order confirmation, delivery processing, out-for-delivery alerts, and booking statuses.
  - **Twilio SMS** integration for real-time phone verification OTPs.
- **⚡ High-Performance Caching & Persistence (`src/database`, `src/utils/cache`):**
  - **PostgreSQL** relational data modeling with **TypeORM** (`User`, `Products`, `ProductCategory`, `SavedProduct`, `SpecialOffer`).
  - **Redis Global Caching** (`@nestjs/cache-manager`, `cache-manager-redis`) for low-latency category trees, OTP state, and high-traffic marketplace feeds.
  - Automated database seeding (`src/database/seed`) for baseline marketplace categories and initial data.
- **🛠️ Admin Backoffice & API Documentation:**
  - Integrated **AdminJS** (`@adminjs/nestjs`, `@adminjs/typeorm`) backoffice panel for marketplace moderation and entity management.
  - Interactive **OpenAPI / Swagger** documentation (`@nestjs/swagger`) alongside a version-controlled **Bruno API Collection** (`bruno/COST-IT_API`).

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework & Language** | NestJS v11, TypeScript v5.7, Node.js |
| **Database & ORM** | PostgreSQL (`pg`), TypeORM v0.3 |
| **Caching & Rate Limiting** | Redis (`cache-manager-redis`), `@nestjs/cache-manager`, `@nestjs/throttler` |
| **Authentication & Security** | `@nestjs/jwt`, `jsonwebtoken`, `bcrypt`, `google-auth-library` |
| **Validation & Serialization** | `class-validator`, `class-transformer`, Custom Decorators |
| **Media & Storage** | Cloudinary (`cloudinary`), Multer (`multer`) |
| **Messaging (Email & SMS)** | Resend, Nodemailer, Handlebars (`.hbs`), Twilio |
| **Admin & API Docs** | AdminJS (`@adminjs/nestjs`), Swagger (`@nestjs/swagger`), Bruno |
| **Testing & CI/CD** | Jest, Supertest, GitHub Actions (Azure Web App CI/CD) |
