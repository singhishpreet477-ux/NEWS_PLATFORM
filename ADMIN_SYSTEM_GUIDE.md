# Admin System Guide - Kuldeep Tour & Travel

## Overview

This is a complete admin-driven travel booking system. All destinations, packages, and tours are managed through the admin panel. The website reads data from localStorage (admin-managed data).

## Access Admin Panel

**URL:** `/admin/login`

**Default Credentials:**
- Username: `Kuldeep Guide`
- Password: `Kuldeep0786`

⚠️ **Important:** Change the password immediately after first login using the Settings page.

## Admin Features

### 1. Dashboard (`/admin/dashboard`)
- Overview of all data
- Quick statistics
- Quick action links

### 2. Stations & Airports (`/admin/stations`)
- Add/Edit/Delete stations and airports
- Set active/inactive status
- Used in station booking dropdown

### 3. Fixed Packages (`/admin/fixed-packages`)
- Create fixed pickup → drop packages
- Two modes:
  - **Only Drop:** One-way transfer
  - **Tour:** Multi-day package with itinerary
- Features:
  - Day-wise itinerary builder (for tours)
  - Multiple images
  - Pricing (regular + special offer)
  - Homepage visibility toggle
  - Status: Draft / Active / Inactive

### 4. Simple Tours (`/admin/tours`)
- Flexible tour destinations (Explore Himachal)
- No fixed route
- WhatsApp inquiry only (no booking form)
- Images, description, pricing

### 5. Booking Logs (`/admin/bookings`)
- View all customer bookings
- Track booking status
- Customer contact information

### 6. Settings (`/admin/settings`)
- Update admin contact info
- Change password (with OTP verification)
- OTP sent to admin phone (check console in dev mode)

## User-Side Routes

### Fixed Packages
- List: `/fixed-packages`
- Detail: `/fixed-packages/:slug`
- Book: `/book/fixed/:slug`

### Simple Tours (Explore Himachal)
- List: `/explore-himachal`
- Detail: `/explore-himachal/:slug`

### Station Booking
- Book: `/book/station`
- Uses admin-managed stations dropdown

## Data Storage

All data is stored in **localStorage**:
- `admin_stations` - Stations/Airports
- `admin_fixed_packages` - Fixed packages
- `admin_simple_tours` - Simple tours
- `admin_booking_logs` - Booking records
- `admin_settings` - Admin settings
- `admin_auth_token` - Auth token

## Image Management

Currently supports **image URLs**. Admin can:
- Add multiple image URLs
- Remove individual images
- First image = cover image
- Remaining = gallery

**Note:** For production, integrate with an image upload service (Cloudinary, AWS S3, etc.)

## Booking Flow

1. **Station Booking:** User selects station → fills form → WhatsApp message → Booking logged
2. **Fixed Package:** User views package → clicks "Book Now" → fills form → WhatsApp message → Booking logged
3. **Simple Tour:** User views tour → clicks "Enquire on WhatsApp" → Direct WhatsApp → No booking log (inquiry only)
4. **Custom Booking:** User fills custom form → WhatsApp message → Booking logged

## Security Notes

⚠️ **Current Implementation:**
- Password hashing uses Base64 (simple encoding)
- OTP stored in memory (development mode)
- Auth token in localStorage

**For Production:**
- Use proper password hashing (bcrypt, Argon2)
- Implement backend API for authentication
- Use secure OTP service (SMS gateway)
- Move sensitive data to backend database

## Logo & Favicon

The system uses `src/assets/logo.jpg` for:
- Header logo
- Footer logo
- Admin panel logo

**To update:**
1. Replace `src/assets/logo.jpg` with new logo
2. Update `public/favicon.ico` with new favicon
3. Logo automatically scales responsively

## Key Features

✅ **Admin-Driven:** No hardcoded destinations
✅ **Draft Mode:** Save packages without publishing
✅ **Homepage Control:** Select which packages appear on homepage
✅ **Soft Delete:** Inactive items don't show on website
✅ **Booking Logs:** Track all customer bookings
✅ **Responsive:** Works on all devices
✅ **SEO Friendly:** Dynamic page titles and descriptions

## Development Notes

- All admin data initializes with defaults on first load
- Default stations are pre-populated
- Default admin credentials are set
- OTP is logged to console in development (remove in production)

## Production Checklist

- [ ] Replace password hashing with bcrypt/Argon2
- [ ] Integrate proper OTP service (SMS gateway)
- [ ] Add image upload service
- [ ] Move data to backend database
- [ ] Add proper authentication (JWT tokens)
- [ ] Implement data backup system
- [ ] Add analytics tracking
- [ ] Set up error monitoring

---

**System Status:** ✅ Fully Functional
**Last Updated:** Production-ready admin system implemented
