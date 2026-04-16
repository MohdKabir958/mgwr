# MyGetawayRental - Flutter Mobile App Documentation

## Overview
Property rental app with **Owner** (authenticated) and **Guest** (no auth) modules.

**Backend URL:** `https://backend-getaway-rental.onrender.com`

---

## Architecture

```
lib/
├── api_end_points/     # API configuration
├── auth/               # Authentication logic
├── components/         # Reusable UI components
├── core/               # App core (themes, constants)
├── model/              # Data models
├── view/               # Screens
│   ├── login_screen/   # Owner login
│   ├── sign_up_screen/ # Owner registration
│   ├── home_screen/    # Main home
│   ├── search_screen/  # Property browsing + guest form
│   ├── my_property_screen/  # Owner's properties
│   ├── inquiry_screen/ # Owner's inquiries
│   ├── subscription_screen/ # Subscription plans
│   └── profile_screen/ # User profile
├── viewmodel/          # Business logic (BLoC/GetX)
└── widgets/            # Custom widgets
```

---

## User Roles

| Role | Auth Required | Features |
|------|:-------------:|----------|
| **Guest** | ❌ | Browse properties, submit contact requests |
| **Owner** | ✅ | Login, manage properties, view guest requests, subscriptions |

---

## API Endpoints

### Base URL
```dart
static const String baseUrl = "https://backend-getaway-rental.onrender.com";
```

### Authentication (Owner Only)
| Endpoint | Method | Auth | Description |
|----------|--------|:----:|-------------|
| `/auth/register` | POST | ❌ | Register owner |
| `/auth/login` | POST | ❌ | Login owner |
| `/auth/me` | GET | ✅ | Get current user |
| `/auth/forgot-password` | POST | ❌ | Request password reset |
| `/auth/reset-password` | POST | ❌ | Reset password |

### Properties
| Endpoint | Method | Auth | Description |
|----------|--------|:----:|-------------|
| `/properties` | GET | ❌ | List all properties |
| `/properties/:id` | GET | ❌ | Get property details |
| `/properties` | POST | ✅ | Create property (owner) |
| `/properties/:id` | PUT | ✅ | Update property |
| `/properties/fetch-property-by-email` | GET | ✅ | Owner's properties |

### Guest Requests (NEW - No Auth for POST)
| Endpoint | Method | Auth | Description |
|----------|--------|:----:|-------------|
| `/guest-requests` | POST | ❌ | Submit contact request |
| `/guest-requests/my` | GET | ✅ | Owner's guest requests |
| `/guest-requests/:id/status` | PATCH | ✅ | Update status |

### Subscriptions
| Endpoint | Method | Auth | Description |
|----------|--------|:----:|-------------|
| `/subscriptions/plans` | GET | ❌ | List subscription plans |
| `/subscriptions` | POST | ✅ | Subscribe to plan |
| `/subscriptions/my` | GET | ✅ | Owner's subscriptions |

### File Uploads
| Endpoint | Method | Auth | Description |
|----------|--------|:----:|-------------|
| `/uploads/public` | POST | ✅ | Upload image |

---

## Key Flows

### 1. Guest Flow (No Auth)
```
Home → Browse Properties → View Details → Submit Contact Form → Done
```

**Submit Guest Request:**
```dart
POST /guest-requests
{
  "propertyId": "property-id",
  "fullName": "John Doe",
  "email": "john@example.com",
  "phone": "+1234567890",
  "message": "Interested in property",
  "checkin": "2024-01-15",
  "checkout": "2024-01-20",
  "guests": 2
}
```

### 2. Owner Flow (Authenticated)
```
Register → Login → Buy Subscription → Add Property → View Guest Requests
```

**Register Owner:**
```dart
POST /auth/register
{
  "email": "owner@example.com",
  "password": "password123",
  "firstName": "John",
  "lastName": "Owner",
  "countryCode": "+1",
  "phoneNumber": "1234567890"
}
// Returns: { token, user }
```

**Login:**
```dart
POST /auth/login
{
  "email": "owner@example.com",
  "password": "password123"
}
// Returns: { token, user }
```

---

## State Management

Uses **flutter_bloc** and **GetX**:
- GetX for navigation (`Get.to()`, `Get.off()`)
- GetStorage for local storage
- BLoC for complex state

---

## Key Files to Modify

| File | Purpose |
|------|---------|
| `lib/api_end_points/api_end_points.dart` | API URLs |
| `lib/view/search_screen/submit_inquery.dart` | Guest contact form |
| `lib/view/login_screen/` | Owner login |
| `lib/view/sign_up_screen/` | Owner registration |
| `lib/model/` | Data models |

---

## Data Models

### Property
```dart
class Property {
  String id;
  String propertyName;
  String location;
  int guests;
  int bedrooms;
  int bathrooms;
  int minRate;
  List<String> images;
  List<String> amenities;
  String status; // Active, Inactive
}
```

### GuestRequest
```dart
class GuestRequest {
  String id;
  String propertyId;
  String fullName;
  String email;
  String phone;
  String message;
  DateTime checkin;
  DateTime checkout;
  int guests;
  String status; // NEW, VIEWED, CONTACTED, CLOSED
}
```

---

## Authentication Headers

For protected routes, add JWT token:
```dart
headers: {
  'Authorization': 'Bearer $token',
  'Content-Type': 'application/json',
}
```

Token stored in GetStorage:
```dart
GetStorage().write('token', token);
GetStorage().read('token');
```

---

## Quick Start

```bash
cd User_owner_Flutter_app
flutter pub get
flutter run
```

## Dependencies
- `dio` - HTTP client
- `get` - Navigation & state
- `get_storage` - Local storage
- `flutter_bloc` - State management
- `google_maps_flutter` - Maps
- `image_picker` - Image upload
- `cached_network_image` - Image caching
