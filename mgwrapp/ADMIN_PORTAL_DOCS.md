# MyGetawayRental - Admin Portal Documentation

## Overview
React web admin portal for managing **Owners** and **Subscription Plans**.

**Backend URL:** `https://backend-getaway-rental.onrender.com`

---

## Tech Stack
- React 19 + Vite
- Tailwind CSS v4
- React Router DOM
- Axios
- Lucide React (icons)
- React Hot Toast

---

## Project Structure

```
Admin_portal/
├── src/
│   ├── main.jsx          # App entry + routing
│   ├── App.jsx           # Root component
│   ├── components/
│   │   ├── Login.jsx     # Admin login
│   │   ├── ProtectedRoute.jsx
│   │   └── ConfirmModal.jsx
│   ├── Dashboard/
│   │   ├── Dashboard.jsx      # Main dashboard
│   │   ├── InquiryTable.jsx   # Owner inquiries
│   │   ├── Properties.jsx     # All properties
│   │   ├── SubscriptionPlans.jsx
│   │   ├── OwnerDetails.jsx   # Single owner view
│   │   └── Profile.jsx        # Admin profile
│   ├── utils/
│   │   └── api.js        # Axios instance
│   └── assets/
└── .env                  # Environment variables
```

---

## Environment Variables

```env
VITE_API_BASE_URL=https://backend-getaway-rental.onrender.com
```

---

## Routes

| Route | Component | Auth |
|-------|-----------|:----:|
| `/` | Login | ❌ |
| `/dashboard` | Dashboard | ✅ |
| `/profile` | Profile | ✅ |
| `/owner/:ownerId` | OwnerDetails | ✅ |

---

## Dashboard Tabs

| Tab | Component | Description |
|-----|-----------|-------------|
| **Owner Inquiries** | InquiryTable.jsx | Owner subscription requests |
| **Properties** | Properties.jsx | All property listings |
| **Subscription Plans** | SubscriptionPlans.jsx | Manage plans |

---

## API Endpoints Used

### Authentication
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/auth/login` | POST | Admin login |
| `/auth/me` | GET | Get current admin |

### Inquiries (Owner Subscription Requests)
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/inquiries/fetch-all` | GET | List all inquiries |
| `/inquiries/:id` | GET | Get inquiry details |
| `/inquiries/:id/accept` | PUT | Accept inquiry |
| `/inquiries/:id/reject` | PUT | Reject inquiry |
| `/inquiries/:id` | DELETE | Delete inquiry |

### Properties
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/properties` | GET | List all properties |
| `/properties/:id` | GET | Get property details |
| `/properties` | POST | Create property |
| `/properties/:id` | PUT | Update property |
| `/properties/:id` | DELETE | Delete property |

### Subscription Plans
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/subscriptions/plans` | GET | List plans |
| `/subscriptions/plans` | POST | Create plan |
| `/subscriptions/plans/:id` | PUT | Update plan |
| `/subscriptions/plans/:id` | DELETE | Delete plan |

### Owners
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/owners` | GET | List all owners |
| `/owners/:id` | GET | Get owner details |

### Dashboard Stats
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/dashboard/stats` | GET | Get dashboard statistics |

---

## Key Components

### InquiryTable.jsx
- Displays **Owner Subscription Requests** (not guest bookings)
- Actions: View, Accept, Reject, Delete
- Filters: Status, Date Range

### Properties.jsx
- Manage all property listings
- CRUD operations
- Filter by status

### SubscriptionPlans.jsx
- Create/Edit subscription plans
- Set pricing and features

---

## Authentication Flow

```javascript
// Login
const response = await api.post('/auth/login', { email, password });
localStorage.setItem('authToken', response.data.data.token);

// Protected requests (handled by api.js interceptor)
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('authToken');
  if (token) {
    config.headers['Authorization'] = `Bearer ${token}`;
  }
  return config;
});
```

---

## Quick Start

```bash
cd Admin_portal
npm install
cp .env.example .env
npm run dev
```

Open http://localhost:5173

---

## Build for Production

```bash
npm run build
# Output in dist/ folder
```

Deploy `dist/` to Vercel or any static host.
