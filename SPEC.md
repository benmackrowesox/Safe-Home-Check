# Holiday Safety Checklist App - MVP Specification

## 1. Project Overview

**Project Name:** SafeHome Check
**Type:** Mobile-First Web Application (PWA)
**Core Functionality:** A checklist app that prompts users to photograph household appliances (ovens, irons, etc.) to verify they are turned OFF before leaving home for extended periods (holidays, travel).
**Target Users:** Homeowners, renters, and travelers who want peace of mind when leaving their home unattended.

---

## 2. UI/UX Specification

### Layout Structure

**Pages:**
1. **Landing Page** - App intro, sign up / login buttons
2. **Auth Pages** - Sign Up, Login (separate pages)
3. **Dashboard** - Home screen showing upcoming trips/checklists
4. **Checklist Create/Edit** - Add/edit checklist with item prompts
5. **Checklist Execution** - Go through checklist, take photos, mark complete
6. **Checklist History** - View past completed checklists

**Navigation:**
- Bottom tab navigation (Dashboard, New Checklist, History, Profile)
- Modal for quick actions
- Step-by-step wizard for checklist execution

### Visual Design

**Color Palette:**
- Primary: `#1B4D3E` (Deep Forest Green - trust/safety)
- Secondary: `#F4A261` (Warm Amber - attention/action)
- Accent: `#E76F51` (Coral Red - alerts/important)
- Background: `#FEFAE0` (Warm Cream)
- Surface: `#FFFFFF` (White)
- Text Primary: `#2D3436` (Dark Charcoal)
- Text Secondary: `#636E72` (Gray)
- Success: `#2D6A4F` (Green)
- Error: `#D62828` (Red)

**Typography:**
- Headings: "Fraunces" (serif, distinctive character)
- Body: "DM Sans" (clean, readable)
- Font sizes: H1: 32px, H2: 24px, H3: 20px, Body: 16px, Small: 14px

**Spacing System:**
- Base unit: 8px
- XS: 4px, SM: 8px, MD: 16px, LG: 24px, XL: 32px, XXL: 48px

**Visual Effects:**
- Card shadows: `0 4px 12px rgba(27, 77, 62, 0.1)`
- Hover lift: translateY(-2px) with shadow increase
- Button press: scale(0.98)
- Page transitions: slide + fade (300ms ease-out)
- Progress animations: smooth fill with easing

### Components

**Buttons:**
- Primary: Filled green, white text, rounded (12px)
- Secondary: Outlined green, green text
- Danger: Coral red filled
- States: Default, Hover (lift), Active (pressed), Disabled (50% opacity)

**Cards:**
- Checklist Item Card: Icon, name, photo thumbnail, status badge
- Trip Card: Date range, item count, completion status

**Forms:**
- Input fields: Rounded borders, floating labels
- Photo capture: Large tap zone with camera icon
- Prompts: Expandable cards with common items

**Navigation:**
- Bottom tabs: Icon + label, active state indicator
- Header: Title + back button + action buttons

---

## 3. Functionality Specification

### Core Features (MVP)

**1. Account System:**
- Email/password sign up
- Email/password login
- Password reset via email
- Session persistence (localStorage + simple token)
- Logout functionality

**2. Checklist Management:**
- Create new checklist with trip name and dates
- Pre-defined prompt suggestions (appliances to check):
  - Oven/Range
  - Iron
  - Hair straightener
  - Space heaters
  - Air conditioners
  - Washing machine
  - Dryer
  - Dishwasher
  - Coffee maker
  - TV/entertainment
  - Water heater
  - Outdoor equipment
- Custom item addition
- Edit/delete checklists
- View checklist details

**3. Checklist Execution:**
- Step-by-step walkthrough
- Photo capture for each item (using device camera)
- "Verify OFF" confirmation button per item
- Photo preview before submitting
- Notes field per item (optional)
- Progress indicator
- Mark checklist as complete

**4. History & Review:**
- View past completed checklists
- See photos taken at time of check
- Trip details and dates
- Filter by date range

**5. Prompts System:**
- Show contextual prompts when creating list
- "Did you remember X?" suggestions
- Common holiday scenarios

### User Flows

**Sign Up Flow:**
1. Landing → Click "Sign Up"
2. Enter name, email, password
3. Confirm password
4. Submit → Redirect to Dashboard

**Create Checklist Flow:**
1. Dashboard → Click "New Checklist"
2. Enter trip name (e.g., "Summer Holiday 2024")
3. Select dates (optional)
4. Add items from prompts OR add custom items
5. Save → Redirect to Dashboard

**Execute Checklist Flow:**
1. Dashboard → Select checklist → Click "Start Check"
2. For each item:
   - See item name and prompt
   - Take photo of item
   - Confirm "Item is OFF"
   - Add optional note
3. Complete all items
4. Mark checklist complete
5. View summary → Save to history

### Data Handling

**Local Storage Schema:**
```javascript
{
  user: { id, name, email },
  checklists: [
    {
      id: "uuid",
      name: "Summer Holiday",
      startDate: "2024-07-01",
      endDate: "2024-07-14",
      items: [
        {
          id: "uuid",
          name: "Oven",
          photo: "base64 or blob URL",
          verified: true,
          note: "",
          completedAt: "timestamp"
        }
      ],
      status: "pending" | "in_progress" | "completed",
      createdAt: "timestamp",
      completedAt: "timestamp"
    }
  ],
  settings: { notifications: true }
}
```

### Edge Cases
- Camera permission denied: Show manual fallback (mark as checked without photo)
- No items in checklist: Prevent starting execution
- Incomplete checklist: Save as draft, allow resuming
- Browser doesn't support camera: Show file upload alternative
- Storage full: Warn user, suggest clearing old data

---

## 4. Technical Implementation

**Stack:**
- Single HTML file with embedded CSS and JavaScript
- Vanilla JavaScript (no frameworks for MVP)
- LocalStorage for data persistence
- MediaDevices API for camera access
- File API for photo handling
- Service Worker for PWA capabilities (optional)

**File Structure:**
```
/Holiday Checklist/
  index.html      (main app)
  manifest.json   (PWA manifest)
  sw.js          (service worker)
  SPEC.md        (this file)
```

---

## 5. Future Enhancements (Post-MVP)

- Integration with travel booking sites (Booking.com, Expedia, etc.)
- Push notifications for upcoming trips
- Cloud sync and backup
- Share checklist with family members
- Export checklist as PDF
- Dark mode
- Multiple homes/properties
- Insurance documentation feature

---

## 6. Acceptance Criteria

- [ ] User can sign up with email/password
- [ ] User can log in and log out
- [ ] User can create a new checklist with items
- [ ] User can add items from prompt suggestions
- [ ] User can add custom items
- [ ] User can execute checklist by taking photos
- [ ] User can mark items as verified OFF
- [ ] User can view completed checklist history
- [ ] App is responsive and works on mobile
- [ ] Data persists between sessions (localStorage)
- [ ] UI matches color palette and typography specs
- [ ] Animations are smooth and purposeful

