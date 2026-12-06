<div align="center">

# 🚕 NCB Taxi

### Smart Ride Booking & Management System

*Making every journey smarter.*

<br/>

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Ola Maps](https://img.shields.io/badge/Ola_Maps-2E7D32?style=for-the-badge)

<br/>

**[Overview](#-overview)** •
**[Features](#-key-features)** •
**[Architecture](#-system-architecture)** •
**[Fare Engine](#-dynamic-fare-calculation)** •
**[API](#-backend-api)** •
**[Setup](#-installation--setup)** •
**[Roadmap](#-development-roadmap)**

</div>

---

## 📖 Overview

**NCB Taxi** is a full-stack ride-booking platform that connects **customers**, **drivers** and **administrators** through real-time ride management, scheduled bookings, vehicle-based pricing, live location tracking and automated fare calculation.

It aims to offer an experience similar to Uber and Ola, with a focus on **reliable transportation** and **transparent pricing**.

| 🧑 Customers | 🚖 Drivers | 🛡️ Administrators |
|---|---|---|
| Book immediate or scheduled rides, pick locations, choose a vehicle and track the trip | Manage availability, accept or reserve rides, navigate and complete trips | Manage driver registrations, accounts and platform operations |

---

## ✨ Key Features

<table>
<tr>
<td width="33%" valign="top">

### 🧑 Customer App
- Registration & login
- Current location detection
- Pickup selection
- Destination autocomplete
- Route distance calculation
- Immediate & scheduled booking
- One-way & round trips
- Vehicle category selection
- Real-time driver assignment
- Driver information display
- Ride status tracking
- Estimated fare & breakdown

</td>
<td width="33%" valign="top">

### 🚖 Driver App
- Registration & login
- Online / offline status
- Availability management
- Live location tracking
- Nearby ride requests
- Ride acceptance
- Scheduled ride visibility & reservation
- OTP-based ride start
- Pickup & destination navigation
- Waiting time management
- Return trip management
- Ride completion & fare details

</td>
<td width="33%" valign="top">

### 🛡️ Admin Panel
- Admin authentication
- Driver registration management
- Driver information management
- Vehicle category management
- Driver account management
- Operational monitoring

</td>
</tr>
</table>

---

## 🧰 Technology Stack

| Layer | Technology |
|---|---|
| 🖥️ **Frontend** | Next.js, TypeScript, React, Tailwind CSS |
| ⚙️ **Backend** | Python, FastAPI |
| 🗄️ **Database** | Firebase Firestore |
| 🔐 **Authentication** | Firebase Authentication |
| 📦 **File Storage** | Firebase Storage |
| 🗺️ **Maps & Routing** | Ola Maps API (autocomplete, geocoding, route distance) |
| 💰 **Fare Engine** | Python |
| 🔌 **API Communication** | Axios / HTTP (REST) |

---

## 🏗️ System Architecture

NCB Taxi follows a **frontend–backend architecture**. The customer, driver and admin interfaces talk to the FastAPI backend over REST. Firebase handles authentication and persistence, and Ola Maps provides geographic services.

```mermaid
flowchart TD
    A["🧑 Customer App"] --> D
    B["🚖 Driver App"] --> D
    C["🛡️ Admin Panel"] --> D
    D["🖥️ Next.js Frontend"] -->|REST / Axios| E["⚙️ FastAPI Backend"]
    E --> F["🧠 Business Logic & Services"]
    F --> G[("🔥 Firebase Firestore")]
    F --> H["🔐 Firebase Authentication"]
    F --> I["🗺️ Ola Maps API"]
```

---

## 👥 User Roles

| Role | Capabilities |
|---|---|
| 🧑 **Customer** | Register & authenticate • select pickup and destination • book immediate or scheduled rides • choose a vehicle • book round trips • view driver info • monitor ride progress • view fare details |
| 🚖 **Driver** | Authenticate & manage profile • update availability • receive and accept requests • reserve scheduled rides • start rides with OTP • manage waiting periods • complete trips |
| 🛡️ **Administrator** | Manage driver registration • monitor driver accounts • manage vehicle information • maintain platform operations |

---

## 🔄 Ride Booking Workflow

### ⚡ Immediate Booking

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant S as NCB Taxi
    actor D as Driver
    C->>S: Select pickup & destination
    S-->>C: Distance + estimated fare
    C->>S: Choose vehicle (or Any) & confirm
    S->>D: Ride request becomes available
    D->>S: Accept ride
    S-->>C: Driver information
    D->>C: Reach pickup location
    C->>D: Provide OTP
    D->>S: Start ride
    D->>S: Complete trip
    S-->>C: Final fare
```

### 📅 Scheduled Booking

1. Customer selects pickup and destination.
2. Customer chooses a **future pickup date** and **time**.
3. Customer confirms; the ride is stored in Firestore.
4. Eligible drivers can view scheduled rides.
5. A driver **reserves** the ride, linking it to their ID.
6. The scheduling workflow manages the ride up to pickup time.

---

## 🚗 Vehicle Categories

| Vehicle | Base Fare | Per KM |
|---|---:|---:|
| 🚙 **Mini** | ₹50 | ₹12 |
| 🚘 **Sedan** | ₹80 | ₹15 |
| 🚐 **SUV** | ₹120 | ₹18 |
| 🚌 **SUV XL** | ₹180 | ₹22 |

> 💡 **Any Vehicle option**
> Customers with no preference can pick **Any**. A starting fare is shown first; once a driver accepts, the driver's actual vehicle category is assigned and the fare is updated accordingly.

---

## 💰 Dynamic Fare Calculation

NCB Taxi uses a **vehicle-based fare engine**, with pricing configuration maintained in the backend.

### Fare Components

| Component | Description |
|---|---|
| 🏷️ Base fare | Fixed starting amount for the vehicle category |
| 📏 Distance fare | Distance × the vehicle's per-km rate |
| 🕒 Time-based adjustment | Configured time multiplier |
| ⚡ Surge charge | Applied when applicable |
| ⏳ Waiting charge | Applied after the free waiting period |

### Formula

```text
Base trip amount = Base fare + (Distance × Per-KM rate)
```

Time-based pricing then adjusts this amount by the configured multiplier, and applicable waiting charges are added to produce the final fare.

<details>
<summary><b>📌 Illustrative example (before time multiplier and surge)</b></summary>

<br/>

A **Sedan** trip of **10 km**:

```text
Base fare      = ₹80
Distance fare  = 10 × ₹15 = ₹150
Base trip amount = ₹80 + ₹150 = ₹230
```

</details>

### 🔍 Fare Transparency

Both customer and driver can view the full breakdown: base fare, distance fare, surge charge, waiting charge, estimated fare and final fare.

---

## 🔁 Round Trip System

A round trip has two segments: **pickup → destination** and **destination → original pickup**. Return-trip status is tracked separately so the driver can manage each segment.

```mermaid
flowchart LR
    A["📍 Customer books round trip"] --> B["🚖 Driver starts first journey"]
    B --> C["🏁 Reaches first destination"]
    C --> D["⏳ Waiting period begins"]
    D --> E["✅ Customer finishes stop"]
    E --> F["⏹️ Driver ends waiting"]
    F --> G["↩️ Return journey starts"]
    G --> H["📍 Back at original pickup"]
    H --> I["🎉 Ride completed"]
```

---

## 🗓️ Scheduled Ride System

Scheduled rides let customers reserve transportation for a future date and time.

| Tracked Field | Purpose |
|---|---|
| Pickup date | Day of the ride |
| Pickup time | Time of the ride |
| Reserved driver ID | Driver who reserved the ride |
| Ride status | Current stage of the ride |
| Customer ID | Booking customer |

Drivers reserve eligible scheduled rides, the reservation is stored against the reserved driver identifier, and a scheduling mechanism manages the ride's progression toward pickup time.

---

## ⏳ Waiting Time Calculation

| Setting | Value |
|---|---|
| 🆓 Free waiting period | **15 minutes** |
| 💸 Additional waiting charge | **₹2 per minute** |

```text
Chargeable waiting time = Total waiting minutes − 15
Waiting charge          = Chargeable waiting time × ₹2
```

If waiting time is **15 minutes or less**, the waiting charge is **₹0**.

<details>
<summary><b>📌 Example</b></summary>

<br/>

Total wait of **25 minutes** → chargeable time = 25 − 15 = **10 min** → waiting charge = 10 × ₹2 = **₹20**.

</details>

**Recorded fields:** `waitStartTime` • `waitEndTime` • `waitTimeMinutes` • `waitCharge`

---

## 🗄️ Database Structure

The app uses **Firebase Firestore** with two main collections.

### `users`
Stores customer, driver and administrator information.

`uid` • `name` • `email` • `role` • `online` • `available` • `currentArea` • `currentLocation` • `vehicleType`

### `rides`
Stores ride booking and trip information.

| Group | Fields |
|---|---|
| 🆔 **Identity** | `rideId` • `customerId` • `driverId` • `reservedDriverId` |
| 📍 **Route** | `pickup` • `destination` • `distanceKm` |
| 🚗 **Vehicle** | `vehicleType` • `vehicleTypeAssigned` |
| 💰 **Fare** | `estimatedFare` • `baseEstimatedFare` • `baseFare` • `distanceFare` • `surgeCharge` • `timeMultiplier` • `finalFare` |
| ⏳ **Waiting** | `waitCharge` • `waitTimeMinutes` |
| 🗓️ **Schedule** | `rideType` • `tripType` • `pickupDate` • `pickupTime` • `returnDate` • `returnTime` |
| 📊 **State** | `status` • `otp` • `createdAt` |

> 📝 Firestore documents may contain additional fields as the application evolves.

---

## 🔌 Backend API

APIs are organized with FastAPI routers. Interactive docs are served at `/docs`.

**Rides API** — base route: `/rides`

| Method | Endpoint | Purpose |
|:---:|---|---|
| `POST` | `/create` | Create a ride |
| `POST` | `/route-data` | Retrieve route information |
| `GET` | `/available-rides/{area}` | Retrieve available rides |
| `POST` | `/manual-assign` | Manually assign a driver |
| `POST` | `/estimate-fare` | Calculate estimated fare |
| `POST` | `/calculate-distance` | Calculate travel distance |
| `POST` | `/accept` | Accept a ride |
| `POST` | `/update-status` | Update ride status |
| `POST` | `/reserve` | Reserve a scheduled ride |
| `POST` | `/cancel` | Cancel a ride |

Additional endpoints support trip progression, waiting periods, return trips and ride completion.

---

## 📁 Project Structure

> Logical structure — adjust filenames to match the actual repository.

```text
NCB-TAXI/
├── 🖥️ frontend/
│   ├── app/
│   │   ├── customer/
│   │   ├── driver/
│   │   ├── admin/
│   │   └── login/
│   ├── components/
│   ├── services/
│   ├── public/
│   ├── package.json
│   └── .env.local
│
├── ⚙️ backend/
│   ├── app/
│   │   ├── routes/
│   │   │   └── rides.py
│   │   ├── services/
│   │   │   ├── fare_engine.py
│   │   │   └── ola_maps.py
│   │   ├── firebase.py
│   │   └── main.py
│   ├── requirements.txt
│   └── .env
│
├── README.md
└── .gitignore
```

---

## 🚀 Installation & Setup

### Prerequisites

- 🐍 Python **3.10+**
- 🟢 Node.js and npm
- 🔥 A Firebase project
- 🗺️ Ola Maps API credentials
- 🌿 Git

### 1️⃣ Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd NCB-TAXI
```

### 2️⃣ Backend

```bash
cd backend
python -m venv venv

# Windows
venv\Scripts\activate

pip install -r requirements.txt
uvicorn app.main:app --reload
```

📚 API docs: <http://127.0.0.1:8000/docs>

### 3️⃣ Frontend

In a new terminal:

```bash
cd frontend
npm install
npm run dev
```

🌐 App: <http://localhost:3000>

---

## 🔑 Environment Variables

<details open>
<summary><b>Frontend — <code>frontend/.env.local</code></b></summary>

```env
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000

NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=

NEXT_PUBLIC_OLA_MAPS_API_KEY=
```

</details>

<details open>
<summary><b>Backend — <code>backend/.env</code></b></summary>

```env
FIREBASE_PROJECT_ID=

GOOGLE_APPLICATION_CREDENTIALS=

OLA_MAPS_API_KEY=
```

</details>

> ⚠️ **Important**
> - Never upload Firebase service account credentials.
> - Never commit API secrets.
> - Configure production environment variables separately.
> - Restrict API keys to authorized applications and services.

---

## 🔥 Firebase Configuration

1. Create a Firebase project.
2. Enable **Firebase Authentication**.
3. Configure the required authentication providers.
4. Create a **Cloud Firestore** database.
5. Enable **Firebase Storage** if required.
6. Configure the **Firebase Admin SDK** for the backend.
7. Configure the **Firebase client SDK** for the frontend.
8. Apply appropriate **Firestore security rules**.

The backend uses the Firebase Admin SDK for privileged server-side database operations.

---

## ▶️ Running the Application

| Step | Command | Where |
|:---:|---|---|
| 1 | `uvicorn app.main:app --reload` | `backend/` |
| 2 | `npm run dev` | `frontend/` |
| 3 | Open <http://localhost:3000> | Browser |
| 4 | Verify backend at <http://127.0.0.1:8000/docs> | Browser |

---

## 🧪 Testing

- [ ] **Customer** — registration & login • pickup & destination selection • current location • immediate booking • scheduled booking • vehicle selection • fare calculation • round-trip booking
- [ ] **Driver** — login • online/offline status • ride visibility • ride acceptance • scheduled reservation • OTP verification • waiting time • return trip • ride completion
- [ ] **Fare Engine** — Mini, Sedan, SUV and SUV XL fares • Any Vehicle assignment • time-based pricing • waiting charges • final fare
- [ ] **Database** — correct ride document creation • vehicle assignment • numeric fare fields • status transitions • reservation details

---

## 🔒 Security Considerations

- 🔐 Use **Firebase Authentication** for user authentication.
- 🎫 Verify **Firebase ID tokens** on protected backend endpoints.
- 🧭 Apply **role-based access control**.
- ✅ Validate driver and customer permissions.
- 🪪 Validate **ride ownership** before updating ride information.
- 🗝️ Protect service account credentials.
- 📜 Restrict Firestore access through **security rules**.
- 🧹 Validate all incoming API requests.
- 🙈 Avoid exposing sensitive information in application logs.

---

## 🗺️ Development Roadmap

| Phase | Module | Status |
|---|---|:---:|
| 1 – 13 | Core application development | ✅ Previously developed |
| 14.1 | Pickup, scheduling and booking improvements | ✅ Completed |
| 14.2 | Scheduled ride management and reservations | ✅ Completed |
| 14.3 | Vehicle pricing and round-trip management | ✅ Completed after final verification |
| 14.3.1 | Return-trip navigation and completion | ✅ Completed |
| 14.3.2 | Waiting time and waiting charges | ✅ Completed |
| 14.3.3 | Dynamic fare engine | 🔄 Final verification |
| 14.4 | Payment system | 🔜 Upcoming |

*Phase completion should be confirmed against the latest tested repository.*

---

## 🔮 Future Enhancements

| 💳 Payments | 🚖 Drivers | 🧑 Customers | 🛠️ Platform |
|---|---|---|---|
| Cash payment | Driver wallet | Ride history | Push notifications |
| UPI payment | Earnings dashboard | Ratings & reviews | Production deployment |
| Razorpay gateway | Ride history | | Analytics & reporting |
| Digital receipts | | | Admin commission management |
| | | | Cancellation & refund management |

---

## 👤 Author

<div align="center">

**Francis Johan M**
*Computer Science and Engineering*

[![GitHub](https://img.shields.io/badge/GitHub-Jovalentine-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Jovalentine)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Francis_Johan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/francis-johan-6ba329321/)

</div>

---

## 📄 License

Choose and add an appropriate open-source license before publishing the repository.

---

<div align="center">

**🚕 NCB Taxi – Making Every Journey Smarter.**

</div>
