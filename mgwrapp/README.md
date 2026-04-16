# MyGetawayRental - Complete System Documentation

## System Overview

Property rental platform with three modules:

| Module | Technology | Deployment |
|--------|------------|------------|
| **Backend** | Node.js + Express + Prisma | Render |
| **Admin Portal** | React + Vite | Vercel |
| **Mobile App** | Flutter | Android/iOS |

**Backend URL:** `https://backend-getaway-rental.onrender.com`

---

## User Roles

| Role | Auth | Platform | Capabilities |
|------|:----:|----------|--------------|
| **Guest** | ❌ | Mobile | Browse, submit contact requests |
| **Owner** | ✅ | Mobile | List properties, manage bookings |
| **Admin** | ✅ | Web | Manage owners, plans, properties |

---

## System Architecture

```
┌─────────────────┐     ┌─────────────────┐
│   Flutter App   │     │  Admin Portal   │
│  (Mobile)       │     │  (React Web)    │
└────────┬────────┘     └────────┬────────┘
         │                       │
         └───────────┬───────────┘
                     │
              ┌──────▼──────┐
              │   Backend   │
              │ Node+Express│
              └──────┬──────┘
                     │
              ┌──────▼──────┐
              │ PostgreSQL  │
              │   (Render)  │
              └─────────────┘
```

---

## Workflows

### 1. Guest Contact Flow
```
Guest opens app → Browses properties → Views details → 
Submits contact form → Request saved → Owner notified
```
- **No authentication required**
- Request goes to property owner's dashboard

### 2. Owner Onboarding Flow
```
Owner registers → Submits inquiry → Admin reviews →
Admin approves → Owner buys subscription → Owner lists property
```

### 3. Owner Property Management
```
Owner logs in → Dashboard → Add Property → 
Upload images → Set rates → Publish
```

### 4. Admin Management Flow
```
Admin logs in → Dashboard → View owner inquiries →
Approve/Reject → Manage plans → View all properties
```

---

## Database Schema

### User
```
- id, email, password, firstName, lastName
- role: ADMIN | OWNER | END_USER
- countryCode, phoneNumber, address
- emailVerified, verifyToken
```

### Property
```
- id, propertyName, location, state, country
- guests, bedrooms, bathrooms, kitchens
- minRate, nightlyRate, weekendRate, weeklyRate
- amenities, images, about
- ownerId → User
- status: Active | Inactive | Pending
```

### GuestRequest
```
- id, propertyId → Property
- fullName, email, phone, message
- checkin, checkout, guests
- status: NEW | VIEWED | CONTACTED | CLOSED
```

### Inquiry (Owner Subscription Request)
```
- id, propertyName, fullName, email, phone
- status: PENDING | ACCEPTED | REJECTED
- userId → User (owner)
```

### SubscriptionPlan
```
- id, name, price, duration, features
- isActive
```

### Payment
```
- id, paypalOrderId, paypalPaymentId
- amount, currency, status, type
- userId → User
```

---

## API Reference

### Base URL
```
https://backend-getaway-rental.onrender.com
```

### Public Endpoints (No Auth)
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/properties` | GET | List properties |
| `/properties/:id` | GET | Property details |
| `/guest-requests` | POST | Submit contact request |
| `/subscriptions/plans` | GET | List plans |
| `/auth/register` | POST | Register owner |
| `/auth/login` | POST | Login |

### Protected Endpoints (JWT Required)
| Endpoint | Method | Role | Description |
|----------|--------|------|-------------|
| `/auth/me` | GET | Any | Current user |
| `/properties` | POST | Owner | Create property |
| `/guest-requests/my` | GET | Owner | My guest requests |
| `/inquiries/fetch-all` | GET | Admin | All inquiries |
| `/dashboard/stats` | GET | Admin | Stats |

---

## Environment Variables

### Backend (.env)
```env
DATABASE_URL=postgresql://...
JWT_SECRET=your-secret
NODE_ENV=production
PAYPAL_CLIENT_ID=optional
PAYPAL_CLIENT_SECRET=optional
```

### Admin Portal (.env)
```env
VITE_API_BASE_URL=https://backend-getaway-rental.onrender.com
```

### Flutter (api_end_points.dart)
```dart
static const String baseUrl = "https://backend-getaway-rental.onrender.com";
```

---

## Deployment

| Component | Platform | Command |
|-----------|----------|---------|
| Backend | Render | `npm start` |
| Admin Portal | Vercel | `npm run build` |
| Mobile | App Stores | `flutter build` |

---

## File Structure

```
mgwrapp/
├── backend/                 # Node.js API
│   ├── src/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── middleware/
│   │   ├── config/
│   │   └── app.js
│   ├── prisma/
│   │   └── schema.prisma
│   └── server.js
│
├── Admin_portal/            # React Admin
│   ├── src/
│   │   ├── Dashboard/
│   │   ├── components/
│   │   └── utils/
│   └── vite.config.js
│
├── User_owner_Flutter_app/  # Flutter Mobile
│   ├── lib/
│   │   ├── view/
│   │   ├── model/
│   │   └── api_end_points/
│   └── pubspec.yaml
│
├── FLUTTER_APP_DOCS.md
├── ADMIN_PORTAL_DOCS.md
├── README.md (this file)
└── workflow_analysis.md
```

---

## Quick Start

### Backend
```bash
cd backend
npm install
npx prisma generate
npm run dev
```

### Admin Portal
```bash
cd Admin_portal
npm install
npm run dev
```

### Flutter App
```bash
cd User_owner_Flutter_app
flutter pub get
flutter run
```

---

## Key Clarifications

| Item | Detail |
|------|--------|
| Guest auth | ❌ Not required |
| Owner inquiries | Subscription requests, NOT guest bookings |
| Admin scope | Manages owners only, not guests |
| Payments | PayPal (optional for now) |
| Storage | Local files → Render Disk |
