# StepOut
 
**Step out. Something's on.**
 
StepOut is a location-based platform that helps people discover what's happening around them. Users can buy event tickets, find offers from local businesses, and explore places to visit such as parks, museums and cafés, all in one place. It supports **SDGs 8, 9 and 11**.
 
## Team Members
 
| Roll | Name | Email | Role |
|---|---|---|---|
| 00724105101132 | Aniruddha Roy Arka | aniruddharoyarka2@gmail.com | Lead |
| 00724105101124 | Ushriba Rahman | ushribarahman@gmail.com | Front-end Developer |
| 00724105101113 | Samauzzaman Zayed | samauzzaman.jayed@gmail.com | Back-end Developer |
 
## Project Overview
 
### Project Title
 
**StepOut:** A Local Discovery and Event Ticketing Platform
 
### Objective
 
Information about local events, offers and places is scattered across Facebook, Instagram, websites and other channels. People miss things happening close to them, and small businesses and organizers struggle to reach nearby customers.
 
StepOut aims to:
 
- Bring local events, offers and places together on one platform.
- Help users find what is around them by category and location.
- Let users buy event tickets online.
- Give businesses and event organizers a dashboard to publish and manage their listings.
- Keep listings trustworthy through admin approval and user reports.
 
### Target Audience
 
- **Young adults and students** looking for events, deals and places to hang out
- **Urban residents and families** planning a day out
- **Visitors** exploring a new city
- **Local businesses** that want to promote their offers
- **Event organizers** who want to promote events and sell tickets
 
The initial target market is Bangladesh.
 
### Project Category
 
- **Small Business & Professional Support Systems:** helps businesses and organizers reach nearby customers.
- **Social Impact & Civic Technology Applications:** makes public places, culture and community events easier to discover.
 
## Tech Stack
 
| Area | Technology |
|---|---|
| Backend | Laravel |
| Frontend | React (Vite) |
| Styling | Tailwind CSS |
| Authentication | JWT |
| Payment | SSLCommerz (Sandbox) |
| Version Control | GitHub |
 
## UI Design
 
Mock UI: *link will be added soon*
 
## Project Features
 
### 1. Exclusive Features
 
- **Online ticketing:** users choose ticket types, pay through SSLCommerz and get a purchase receipt.
- **Listing approval:** an admin reviews every event and offer before it goes public, and gives a reason when rejecting one.
- **Listing reports:** users can report misleading or inappropriate events and offers for admin review.
 
### 2. User Authentication and Roles
 
JWT-based registration, login and logout, with role-based access:
 
| Role | Access |
|---|---|
| User | Browse listings, buy tickets, view purchased tickets, report listings, manage own profile |
| Organizer / Business | Create and manage own events and offers, track approval status |
| Admin | Approve or reject listings, manage users, organizers and places, handle reports |
 
### 3. Core Features
 
- **Events:** browse concerts, festivals, workshops, exhibitions and sports events.
- **Offers:** find discounts and promotions from local businesses.
- **Explore:** discover parks, museums, cafés and tourist attractions.
- **Search and filters:** find listings by keyword, category and location.
- **User profile:** update personal details, profile picture and password, and view purchased tickets.
- **Organizer dashboard:** submit events and offers with cover images and follow their status.
- **Admin dashboard:** view platform statistics and manage users, organizers, listings and reports.
 
### 4. CRUD Operations
 
| Data | Create | Read | Update | Delete |
|---|---|---|---|---|
| Events | Organizer | Everyone | Organizer (own) | Organizer (own) |
| Offers | Organizer | Everyone | Organizer (own) | Organizer (own) |
| Places | Admin | Everyone | Admin | Admin |
| Ticket orders | User | User (own) | System (payment status) | - |
| Reports | User | Admin | Admin (status) | - |
| User profile | User | User (own) | User (own) | - |
 
### 5. API Endpoints (Approximate)
 
All endpoints are prefixed with `/api`.
 
**Authentication and Profile**
 
```http
POST   /auth/register
POST   /auth/login
POST   /auth/logout
GET    /auth/profile
PUT    /auth/profile
PUT    /auth/password
POST   /auth/profile-picture
DELETE /auth/profile-picture
```
 
**Events**
 
```http
GET    /events
GET    /events/{id}
GET    /events/mine
POST   /events
PUT    /events/{id}
DELETE /events/{id}
```
 
**Offers**
 
```http
GET    /offers
GET    /offers/{id}
GET    /offers/mine
POST   /offers
PUT    /offers/{id}
DELETE /offers/{id}
```
 
**Places**
 
```http
GET    /places
GET    /places/{id}
POST   /places
PUT    /places/{id}
DELETE /places/{id}
```
 
**Tickets and Payments**
 
```http
POST   /payments/checkout
POST   /payments/callback/{outcome}/{transactionId}
POST   /payments/ipn
GET    /payments/orders
GET    /payments/orders/{transactionId}
```
 
**Reports and Uploads**
 
```http
GET    /reports/reasons
POST   /reports
POST   /upload/event-image
POST   /upload/offer-image
DELETE /upload/image
```
 
**Admin**
 
```http
GET    /admin/stats
GET    /admin/users
PATCH  /admin/users/{id}/status
GET    /admin/organizers
PATCH  /admin/organizers/{id}/status
GET    /admin/events
PATCH  /admin/events/{id}/status
GET    /admin/offers
PATCH  /admin/offers/{id}/status
GET    /admin/reports
PATCH  /admin/reports/{id}/status
```
 
## Milestones
 
### Milestone 1: Foundation and Listings
 
- Set up the Laravel and React projects
- Implement JWT authentication and user roles
- Build CRUD for events, offers and places
- Add image uploads
- Create the home, events, offers and explore pages
 
### Milestone 2: Dashboards and Ticketing
 
- Build the organizer dashboard
- Build the admin dashboard with listing approval
- Add search and filters by category and location
- Integrate SSLCommerz sandbox payment
- Add ticket purchase, receipts and order history
 
### Milestone 3: Reports, Testing and Deployment
 
- Add listing reports and admin review
- Complete user and organizer profile management
- Improve responsiveness and user experience
- Test the application and fix bugs
- Deploy the project and complete the documentation
 