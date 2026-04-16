# MyGetawayRental - Workflow Analysis (Corrected)

## System Architecture

```
┌────────────────────────────────────────────────────────────────────────┐
│                       MyGetawayRental Platform                          │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   END USER (Guest)          OWNER                    ADMIN              │
│   ─────────────────         ─────                    ─────              │
│   • No authentication       • Login/Signup           • Login            │
│   • Browse properties       • Buy subscription       • Manage owners    │
│   • Submit contact form     • List properties        • View owner       │
│   • View property details   • Manage orders            inquiries        │
│                             • View earnings          • Manage plans     │
│           │                       │                       │             │
│           │                       │                       │             │
│           └───────────────────────┼───────────────────────┘             │
│                                   │                                     │
│                          ┌────────▼────────┐                            │
│                          │  BACKEND API    │                            │
│                          │  Node+Express   │                            │
│                          └─────────────────┘                            │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 1. End User Flow (No Auth)

```
Home → Search/Browse → Property Details → Submit Contact Request → Done
```

| Step | Action | Auth Required |
|------|--------|:-------------:|
| Browse properties | View listings | ❌ |
| Apply filters | Search, sort | ❌ |
| View property details | Images, amenities, pricing | ❌ |
| Submit contact request | Name, email, phone, message | ❌ |

> **Note**: Contact requests go **directly to the Owner**, not Admin.

---

## 2. Owner Flow (Authenticated)

```
Signup → Buy Subscription → Add Properties → Receive Guest Requests → Manage Orders → Earnings
```

### 2.1 Onboarding
| Step | Description |
|------|-------------|
| Register | Create owner account |
| Submit Inquiry | Request to list property (goes to Admin) |
| Buy Subscription | Pay via PayPal |
| Activation | Admin approves, owner can list |

### 2.2 Dashboard Features
| Feature | Description |
|---------|-------------|
| My Properties | Add/Edit/Deactivate listings |
| Guest Requests | View contact submissions from users |
| Orders | Manage booking lifecycle |
| Earnings | Track revenue from completed orders |
| Profile | Update personal info |

### 2.3 Order Status Lifecycle
```
Guest Request → Pending → Confirmed → Ongoing → Completed
                  ↓                      ↓
              Cancelled           (Owner Earnings)
```

---

## 3. Admin Flow

```
Login → Dashboard → Owner Inquiries → Manage Owners → Subscription Plans
```

### Admin Manages ONLY:
| Entity | Actions |
|--------|---------|
| Owner Inquiries | View owner requests to list properties |
| Owners | View profiles, properties, approve/suspend |
| Subscription Plans | Create/Edit/Delete plans |
| Properties | Overview of all listings |

> **Admin does NOT see**: Guest contact requests (those go to owners)

---

## 4. Data Flow Diagram

```
┌─────────────┐                    ┌─────────────┐
│  END USER   │                    │    OWNER    │
│  (Guest)    │                    │             │
└──────┬──────┘                    └──────┬──────┘
       │                                  │
       │ Contact Request                  │ Subscription Inquiry
       │                                  │
       ▼                                  ▼
┌──────────────┐                   ┌──────────────┐
│   OWNER      │                   │    ADMIN     │
│   Dashboard  │                   │   Portal     │
└──────────────┘                   └──────────────┘
```

---

## 5. Technology Stack

| Layer | Technology | Deployment |
|-------|------------|------------|
| Admin Portal | React + Vite + Tailwind | Vercel |
| Flutter App | User + Owner combined | Android/iOS |
| Backend | Node + Express + Prisma | Render |
| Database | SQLite (dev) → PostgreSQL (prod) | Render |
| Storage | Local (dev) → Render Disk (prod) | Render |
| Payments | PayPal | - |

---

## 6. Key Clarifications

| Item | Clarification |
|------|---------------|
| End User Auth | ❌ Not required |
| Owner Auth | ✅ Required (login/signup) |
| Admin Inquiries | Owner subscription requests |
| Guest Requests | Go to Owner dashboard, not Admin |
| Storage | Local files, Render Disk in production |
| Payments | PayPal (not Razorpay) |
