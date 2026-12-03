# VillageCare - Community Complaint Management Platform

VillageCare is a real-world, production-style civic grievance management system designed to connect citizens with municipal maintenance departments for transparent problem reporting, GPS validation, staff assignment, and on-site resolution tracking.

---

## 🏛️ Key Capabilities

1. **Citizen Portal**:
   - **5-Step Civic Report Wizard**: Category selection, Title & Description, Camera capture / File upload, GPS Geolocation & Map Pinning with automatic reverse-geocoding, and Review before submission.
   - **Unique Complaint ID Generation**: `VC-YYYY-XXXXXX` (e.g. `VC-2026-000101`).
   - **My Complaints Tracking**: Filterable by status and category with full chronological audit timeline (`Received` $\rightarrow$ `Verified` $\rightarrow$ `In Progress` $\rightarrow$ `Resolved`).
   - **Photo Evidence & Verification**: Review citizen photo evidence alongside staff on-site resolution proof photos.
   - **In-App Notifications**: Real-time alerts for verification, staff assignment, and resolution.
   - **Offline Draft Resilience**: Safe local storage of complaint drafts during intermittent connectivity.

2. **Field Operations Portal**:
   - Dedicated work queue for assigned technicians and field engineers.
   - 1-Click **"Start Field Work"** updating status to `In Progress`.
   - **"Mark as Resolved"** modal with on-site completion photo proof upload and resolution remarks.

3. **Municipal Administration Console**:
   - Executive Dashboard with 6 real-time KPIs and interactive SVG analytics charts.
   - Comprehensive Complaint Management Table with instant status changes, staff assignments, priority overrides, and rejection reasons.
   - Full-Screen GIS Map with priority and status-coded pins, search, and detailed inspection popups.
   - Staff & Citizen directory with workload counters.

---

## 🛠️ Technology Stack

- **Framework**: Next.js 14 (App Router, Server Actions, API Routes)
- **Database**: Zero-dependency SQLite with Node.js built-in `node:sqlite` (`DatabaseSync`)
- **Authentication**: Stateless JWT (`jose`) in secure HTTP-only cookies with `bcryptjs` password hashing
- **Mapping**: Leaflet & OpenStreetMap with dynamic tile rendering and client-side reverse-geocoding
- **Styling**: Tailwind CSS & Lucide Icons

---

## 🚀 Getting Started

### 1. Install Dependencies
```bash
npm install
```

### 2. Run the Application Locally
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🔑 Demo Access Accounts

For evaluation and testing, quick role login buttons are provided on the top utility bar and login screen:

| Role | Email | Password | Pre-configured Profile |
| :--- | :--- | :--- | :--- |
| **Citizen** | `citizen.user@gmail.com` | `citizen123` | Ravi Kumar |
| **Field Staff (Civil)** | `works.engineer@villagecare.in` | `staff123` | P. Rajesh Kumar (Public Works) |
| **Field Staff (Electrical)** | `electrical.staff@villagecare.in` | `staff123` | M. Suresh Varma (Street Lighting) |
| **Field Staff (Sanitation)** | `sanitation.officer@villagecare.in` | `staff123` | K. Anitha Reddy (Sanitation) |
| **Administrator** | `admin@villagecare.in` | `admin123` | Community Administrator |
