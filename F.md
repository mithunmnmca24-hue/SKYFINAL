# Frontend Technology Stack

## Overview
The Skyways frontend is a modern React-based single-page application built with the following technologies:

## Core Technologies

### Framework & Build Tool
- **React** (v18.2.0) - UI library for building interactive user interfaces
- **Vite** (v8.0.10) - Next-generation frontend build tool providing fast development and optimized production builds
- **React Router DOM** (v6.12.1) - Client-side routing for navigation between pages

### HTTP & Network
- **Axios** (v1.4.0) - Promise-based HTTP client for making API requests to backend services

### UI & Styling
- **Bootstrap** (v5.3.8) - CSS framework for responsive design and pre-built components
- **Bootstrap Icons** (v1.13.1) - Icon library integrated with Bootstrap

### Testing
- **Vitest** (v1.1.5) - Unit testing framework powered by Vite
- **React Testing Library** (v14.0.0) - Testing utilities for React components
- **jsdom** (v22.1.0) - JavaScript implementation of DOM for testing environments
- **Jest DOM** (@testing-library/jest-dom v6.0.0) - Custom matchers for DOM testing

### Additional Libraries
- **jsPDF** (v2.5.2) - PDF generation library (used for document creation/export)
- **React DOM** (v18.2.0) - React rendering engine for the DOM

## Development Scripts
- `npm run dev` - Start development server with hot module reloading
- `npm run build` - Compile and optimize for production
- `npm run preview` - Preview production build locally
- `npm test -- --run` - Run test suite

---
 Password Validation
✅ Minimum 8 characters
✅ At least one uppercase letter
✅ At least one lowercase letter
✅ At least one number
✅ At least one special character (!@#$%^&*)
Helper text shows: "Minimum 8

# Frontend Folder Structure

## 1. **Components Folder** (`src/components/`)
Reusable UI components that are used across multiple pages. These are standalone, self-contained building blocks.

### Key Components:
- **Header.jsx** - Navigation header displayed across pages
- **Footer.jsx** - Footer section
- **FormInput.jsx** - Reusable form input field component
- **SearchFilters.jsx** - Flight search filters component
- **FlightCard.jsx** - Card component displaying individual flight information
- **DestinationCard.jsx** - Card showing destination details
- **PassengerForm.jsx** - Form for entering passenger information
- **SeatMap.jsx** - Seat selection visualization component
- **WalletCard.jsx** - Payment wallet display component
- **Toast.jsx & ToastProvider.jsx** - Notification/alert system components
- **HeroSection.jsx** - Large banner/hero section component
- **flights/** - Subfolder with flight-related components
- **admin/** - Subfolder with admin-specific components

## 2. **Pages Folder** (`src/pages/`)
Full page components representing different routes/screens in the application. Each page typically combines multiple smaller components.

### Key Pages:
- **Home.jsx** - Landing/home page
- **SearchFlights.jsx** - Flight search and listing page
- **FlightDetails.jsx** - Detailed view of a specific flight
- **Booking.jsx** - Booking/reservation creation page
- **Confirmation.jsx** - Order confirmation page after successful booking
- **Reservations.jsx** - User's existing reservations/bookings list
- **Login.jsx** - User authentication page
- **Register.jsx** - User registration/sign-up page
- **admin/** - Subfolder containing admin dashboard pages

## 3. **Styles Folder** (`src/styles/`)
CSS stylesheets organized by feature/page. Contains all styling for the application.

### Style Files:
- **global.css** - Global styles applied across entire application
- **theme.css** - Color scheme, typography, and design tokens
- **auth.css** - Styles for login and registration pages
- **admin.css** - Styles for admin dashboard
- **flights.css** - Styles for flight-related pages and components
- **premium.css** - Styles for premium features
- **premium-features.css** - Additional premium feature styling

## 4. **Utils Folder** (`src/utils/`)
Helper functions and utility modules that provide reusable business logic and API communication.

### Utility Files:
- **apiService.js** - Central HTTP client configuration and base API calls
- **bookingApi.js** - Booking-related API functions (create, cancel, modify bookings)
- **flightData.js** - Flight data processing and helper functions

---

# Admin Components Deep Dive

## 1. **MapSelector Component** (`admin/MapSelector.jsx`)

### Purpose
Displays an interactive airport location preview using Google Maps. Allows admins to view airports on a map and open full maps in a new tab.

### Key Concepts

#### **hasAirport Variable**
```
const hasAirport = Boolean(airport);
```
- Converts the `airport` prop into a boolean value
- `Boolean(airport)` returns `true` if airport object exists, `false` if undefined/null
- Used to conditionally render the map or empty state

#### **mapEmbedUrl** 
```
const mapEmbedUrl = hasAirport
  ? `https://maps.google.com/maps?q=${encodeURIComponent(airportQuery)}&z=11&output=embed`
  : '';
```
- Creates an embedded Google Maps URL for the iframe
- `encodeURIComponent()` safely converts the airport name to URL-safe format (replaces spaces, special characters)
- `z=11` sets the zoom level (11 is appropriate for city/airport view)
- `output=embed` tells Google Maps to return embed-friendly HTML
- This URL is only generated if an airport is selected

#### **mapOpenUrl**
```
const mapOpenUrl = hasAirport
  ? `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(airportQuery)}`
  : '';
```
- Creates a full Google Maps URL (not embedded)
- Opens in a new browser tab when user clicks "Open in Google Maps" link
- Uses `api=1` to indicate programmatic access
- Used for a more detailed, full-screen map experience

#### **iframe Element**
```html
<iframe
  title={`${airport.code} map preview`}
  className="map-preview-embed"
  src={mapEmbedUrl}
  loading="lazy"
  referrerPolicy="no-referrer-when-downgrade"
/>
```
- **iframe** = "inline frame" - embeds Google Maps directly in the page
- `src={mapEmbedUrl}` - sources the Google Maps embed
- `loading="lazy"` - delays loading until the iframe is about to be visible (improves performance)
- `referrerPolicy="no-referrer-when-downgrade"` - privacy setting for HTTP requests
- This creates the lightweight map preview shown in the component

### Flow
1. Admin selects an airport
2. `hasAirport` becomes `true`
3. Map URLs are generated using airport name/code
4. Embedded map displays via iframe
5. User can click link to open full Google Maps

---

## 2. **SeatClassConfiguration Component** (`admin/SeatClassConfiguration.jsx`)

### Purpose
Allows admins to configure airplane seating classes (Economy, Business) with auto-generated seat numbers and pricing.

### Key Concepts

#### **useEffect Hook**
```javascript
useEffect(() => {
  if (Array.isArray(seatClasses) && seatClasses.length > 0) {
    setLocalConfig(seatClasses)
  }
}, [seatClasses])
```

**What is useEffect?**
- A React hook that runs side effects (functions with external impacts)
- Runs AFTER the component renders
- Dependencies array `[seatClasses]` controls when it runs

**When does it run?**
- First: When component initially mounts (loads)
- After: Whenever `seatClasses` prop changes
- This synchronizes local state with parent props

**Use Case Here:**
- If parent component passes `seatClasses` data
- Update the local component state (`localConfig`) to match
- Ensures component displays latest data from parent

**Real Example Flow:**
1. Admin opens config with existing seat classes from database
2. useEffect runs and updates local state
3. Component displays the current seating configuration

#### **formatCurrency Function**
```javascript
const formatCurrency = (amount) => `₹ ${Number(amount || 0).toLocaleString('en-IN')}`
```

**Purpose:** Converts numbers to Indian currency format

**Breakdown:**
- `amount || 0` - Use 0 if amount is undefined/null
- `Number(amount)` - Ensure it's a number
- `.toLocaleString('en-IN')` - Format with Indian locale:
  - Adds commas as thousands separator
  - Example: `5000` becomes `5,000`
- Prepends `₹` (Rupee symbol)
- **Output:** `₹ 5,000` or `₹ 150,000`

**Use Cases in Component:**
- Display price per seat: `₹ 5,000`
- Show total revenue potential: `₹ 30,00,000` (if plane full)

#### **generateSeatPreview Function**
```javascript
const generateSeatPreview = (rows, columns, classType) => {
  const seats = []
  const columns_arr = ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'J', 'K']
  const prefix = classType === 'ECONOMY' ? 'E' : 'B'

  for (let row = 1; row <= rows; row++) {
    for (let col = 0; col < columns && col < columns_arr.length; col++) {
      seats.push(`${prefix}${row}${columns_arr[col]}`)
    }
  }
  return seats
}
```

**Purpose:** Auto-generates seat numbers based on rows and columns

**How It Works:**
1. Takes number of rows, columns, and class type
2. Defines column letters (A, B, C, D, E, F, G, H, J, K)
   - Note: Skips 'I' (looks like 1, causes confusion)
3. Sets prefix: 'E' for Economy, 'B' for Business
4. Nested loops create seat numbers:
   - Row 1, Column A = E1A (Economy, Row 1, Seat A)
   - Row 1, Column B = E1B (Economy, Row 1, Seat B)
   - Row 2, Column A = E2A (Economy, Row 2, Seat A)
5. Returns array of all seat numbers

**Example Output:**
- 10 rows × 6 columns Economy = 60 seats: [E1A, E1B, E1C, E1D, E1E, E1F, E2A, E2B, ...]

#### **handleClassChange Function**
```javascript
const handleClassChange = (classType, field, value) => {
  const updatedConfig = localConfig.map((config) => {
    if (config.classType === classType) {
      const updated = {
        ...config,
        [field]: field === 'className' ? value : parseInt(value, 10)
      }

      const rows = field === 'rows' ? parseInt(value, 10) : config.rows
      const columns = field === 'columnsPerRow' ? parseInt(value, 10) : config.columnsPerRow
      updated.totalSeats = rows * columns
      updated.previewSeats = generateSeatPreview(rows, columns, classType)
      
      return updated
    }
    return config
  })

  setLocalConfig(updatedConfig)
  onChange(updatedConfig)
}
```

**Purpose:** Handles when admin changes seating configuration

**Process:**
1. **Find matching class:** Loop through config array to find Economy/Business
2. **Update field:** Change the specific field (rows, columns, className)
3. **Recalculate totals:**
   - `totalSeats = rows × columns`
4. **Regenerate seats:** Call `generateSeatPreview()` with new numbers
5. **Update state:** Call `setLocalConfig()` to re-render component
6. **Notify parent:** Call `onChange()` callback to inform parent component

**Real Scenario:**
- Admin changes Economy rows from 10 to 12
- Component updates internal state
- Total seats recalculates: 12 × 6 = 72 (was 60)
- Seat preview regenerates: [E1A, E1B, ..., E12F]
- Parent component notified of changes

### Data Flow Summary
```
User adjusts rows/columns → handleClassChange() → 
  Calculate totalSeats → generateSeatPreview() → 
    Update localConfig → Component re-renders → 
      Display new seat grid
```

### Integration Pattern
- `useEffect` syncs incoming props to local state
- Admin changes fields → `handleClassChange()` updates state
- `formatCurrency()` displays prices beautifully
- `generateSeatPreview()` creates realistic seat numbers
- Component sends changes back to parent via `onChange()`

---

# Core Components Explanation

## 1. **DestinationCard.jsx**

### Purpose
Displays a clickable card for airport destinations (Mumbai, Delhi, Goa, etc.). Part of the home page showcase.

### Theory & Code Breakdown

#### Props Structure
```javascript
destination = {
  id: 1,
  city: "Mumbai",
  subtitle: "Gateway of India",
  image: "url-to-image.jpg",
  flag: "🇮🇳"
}
```

#### Image Handling with Error Fallback
```javascript
<img 
  src={image} 
  alt={city}
  onError={(e) => {
    // If image fails to load
    e.target.src = 'data:image/svg+xml,%3Csvg...'
  }}
/>
```
- **onError handler:** If the image URL breaks or server is down, it displays an SVG placeholder
- SVG data URL embeds image directly in HTML instead of external file
- Fallback shows "Add Image" text with dark blue background

#### Link Navigation
```javascript
<Link to={`/flights?destination=${encodeURIComponent(city)}`} className="destination-card-link">
```
- Uses React Router's `Link` component (client-side navigation, no page reload)
- Creates URL: `/flights?destination=Mumbai` (URL parameter)
- `encodeURIComponent()` safely encodes city name (handles spaces, special chars)
- When user clicks card → navigates to flights search page with destination pre-filled

#### Card Layers
1. **Background Image Layer** - `destination-image` div
2. **Overlay Layer** - Dark overlay for text readability
3. **Content Layer** - Title, subtitle, CTA button
4. **Hover Effect** - `destination-glow` creates glow effect on hover

#### Flow
```
User sees destination card with image → 
Click on card → 
URL becomes /flights?destination=Mumbai → 
Flight search page loads with "Mumbai" pre-selected
```

---

## 2. **FlightCard.jsx**

### Purpose
Shows individual flight information in a card format (flight number, route, departure time, price).

### Theory & Code Breakdown

#### Props Structure
```javascript
flight = {
  id: 1,
  flightNumber: "SL-101   ",  // Note: may have extra spaces
  sourceAirport: "BOM",
  destinationAirport: "DEL",
  departureTime: "2026-05-13T10:30:00",
  baseFare: 5000,
  flightImage: "url-to-image.jpg"
}
```

#### Flight Number Cleaning
```javascript
const displayFlightNumber = (typeof flightNumber === 'string' ? flightNumber.trim() : flightNumber) || 'Skyline'
```
- **Problem:** Flight numbers from database may have extra whitespace
- **Solution:** `trim()` removes leading/trailing spaces
- **Fallback:** If flightNumber is empty, displays "Skyline"
- **Type safety:** Checks if it's a string before calling `trim()`

#### Time Formatting
```javascript
const formatTime = (timeStr) => {
  if (!timeStr) return '--'
  try {
    return new Date(timeStr).toLocaleTimeString('en-IN', { 
      hour: '2-digit',       // 10
      minute: '2-digit',     // 30
      hour12: true           // AM/PM format
    })
  } catch {
    return timeStr
  }
}
```
- Converts ISO timestamp `2026-05-13T10:30:00` to readable time `10:30 AM` (Indian format)
- `toLocaleTimeString()` formats according to locale
- Try-catch handles invalid dates gracefully

#### Image Error Handling
```javascript
onError={(e) => {
  e.target.src = 'https://images.unsplash.com/photo-1606148291147-a3a89b5d27e6?w=600&h=400&fit=crop'
}}
```
- If flight image fails, replaces with Unsplash default airplane image
- Fallback is always available

#### Price Display with Locale
```javascript
<span className="price-amount">₹{baseFare?.toLocaleString()}</span>
```
- `baseFare?.toLocaleString()` converts `5000` to `5,000` (Indian format with commas)
- `?.` (optional chaining) safely accesses if baseFare exists

#### Navigation Link
```javascript
<Link to={`/flight/${id}`} className="btn btn-flight-view">
  View Details
</Link>
```
- Routes to `/flight/1` (individual flight details page)
- Passes flight ID via URL parameter

---

## 3. **Footer.jsx**

### Purpose
Display company information and contact details at bottom of every page.

### Theory & Code Breakdown

#### Structure
```javascript
<footer className="site-footer">
  <div className="container d-flex flex-column flex-md-row justify-content-between align-items-center">
```

- **Container layout:** Uses Bootstrap responsive flexbox
- **d-flex:** Display flex
- **flex-column:** Stack vertically on mobile
- **flex-md-row:** Stack horizontally only on medium+ screens
- **justify-content-between:** Space elements apart
- **align-items-center:** Vertically center items

#### Dynamic Year
```javascript
<small>© {new Date().getFullYear()} Skyline Airways — All rights reserved.</small>
```
- `new Date().getFullYear()` always shows current year (2026)
- No hardcoding needed - automatically updates yearly

#### Purpose
- Provides contact info: email and phone
- Shows copyright notice
- Improves SEO (company information visible to search engines)
- Footer appears on every page via Layout component

---

## 4. **FormInput.jsx**

### Purpose
Reusable form input component that adapts based on props (validates, shows errors, supports floating labels).

### Theory & Code Breakdown

#### Props Parameters
```javascript
{
  id: "email",                    // HTML form ID
  label: "Email Address",         // Display label
  type: "email",                  // HTML input type
  value: "",                      // Current value
  onChange: handleChange,         // Function on input change
  placeholder: "you@example.com", // Placeholder text
  error: "Invalid email",         // Error message to display
  autoFocus: false,               // Focus on mount?
  floating: true                  // Floating label style?
}
```

#### Two Rendering Modes

**Mode 1: Floating Label (Default)**
```javascript
if (floating) {
  <div className="form-floating">
    <input ... placeholder="..." />
    <label htmlFor={id}>{label}</label>
  </div>
}
```
- Label floats above input when user types
- Modern, minimalist design
- Used in login/registration pages

**Mode 2: Standard Label**
```javascript
if (!floating) {
  <div className="mb-3">
    <label htmlFor={id} className="form-label">{label}</label>
    <input ... />
  </div>
}
```
- Label positioned above input
- More traditional form style
- Used in longer forms

#### Error Display
```javascript
{error && <div className="invalid-feedback d-block">{error}</div>}
```
- Only shows if `error` prop is truthy
- Red text with Bootstrap styling
- Guides user on form validation

#### Rest Props Spread
```javascript
{...inputProps}
```
- Passes additional props to input: `required`, `disabled`, `maxLength`, etc.
- Makes component flexible and reusable

#### Reusability Pattern
```javascript
// Usage in parent component
<FormInput 
  id="email"
  label="Email"
  type="email"
  value={email}
  onChange={(e) => setEmail(e.target.value)}
  error={emailError}
  autoFocus
/>
```
- Same component used throughout app for consistency
- Reduces code duplication

---

## 5. **Header.jsx** (Navigation & Wallet)

### Purpose
Top navigation bar displayed on all pages. Shows logo, user menu, wallet balance, and logout option.

### Theory & Code Breakdown

#### Token & User Management
```javascript
const [token, setToken] = useState(
  localStorage.getItem('skyline_user_token') || 
  sessionStorage.getItem('skyline_user_token')
)
const [userName, setUserName] = useState(
  localStorage.getItem('skyline_user_name') || 
  sessionStorage.getItem('skyline_user_name')
)
```

**localStorage vs sessionStorage:**
- **localStorage:** Persists across browser restarts (remember me)
- **sessionStorage:** Cleared when browser closes (temporary login)
- Tries localStorage first, falls back to sessionStorage

#### Route-Based Rendering
```javascript
const isAdminRoute = location.pathname.startsWith('/admin')
```
- Detects if user is on admin pages
- Shows different header UI for admin vs regular users

#### Wallet Balance Loading
```javascript
const loadWalletBalance = async () => {
  try {
    setWalletLoading(true)
    const response = await walletApi.fetchBalance()
    setWalletBalance(response.balance)
  } catch (error) {
    setWalletError(error)
  } finally {
    setWalletLoading(false)
  }
}
```
- Makes API call to fetch wallet balance
- Shows loading state while fetching
- Handles errors gracefully
- Called on component mount via useEffect

#### User Initials Display
```javascript
const initials = userName ? userName.split(' ').map((part) => part[0]).join('').toUpperCase() : ''
```
- **Input:** "John Doe" 
- **Split:** ["John", "Doe"]
- **Map to first letters:** ["J", "D"]
- **Join:** "JD"
- Shows as avatar in header

#### Logout Handler
```javascript
const handleLogout = () => {
  localStorage.removeItem('skyline_user_token')
  sessionStorage.removeItem('skyline_user_token')
  localStorage.removeItem('skyline_user_name')
  sessionStorage.removeItem('skyline_user_name')
  setToken(null)
  setUserName(null)
  navigate('/')
}
```
- Clears all auth tokens from storage
- Resets state to logged-out
- Redirects to home page

#### Delete Account Handler
```javascript
const handleDeleteAccount = async () => {
  try {
    setAccountDeleteLoading(true)
    await authApi.deleteAccount(accountDeletePassword)
    // Clear storage & redirect
  } catch (error) {
    setAccountDeleteError(error.message)
  }
}
```
- Calls backend API with password confirmation
- Only allowed if password matches
- Clears all user data

#### Wallet Menu Toggle with Timer
```javascript
const scheduleWalletMenuClose = () => {
  closeTimerRef.useRef(null)
  closeTimerRef.current = setTimeout(() => {
    setWalletMenuOpen(false)
  }, 3000)  // Auto-close after 3 seconds
}
```
- User clicks wallet → menu opens
- If user doesn't interact for 3 seconds → menu auto-closes
- `useRef` preserves timer ID across renders

---

## 6. **HeroSection.jsx**

### Purpose
Large banner/hero section at top of home page with background video, company tagline, and call-to-action button.

### Theory & Code Breakdown

#### Background Video
```javascript
<video 
  className="hero-video" 
  autoPlay 
  muted 
  loop 
  preload="auto"
  poster="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg'..."
>
  <source src="https://videos.pexels.com/..." type="video/mp4" />
</video>
```

**Attributes:**
- **autoPlay:** Starts automatically
- **muted:** Required for autoPlay to work (browser policy)
- **loop:** Restarts after ending
- **preload="auto":** Load video immediately
- **poster:** Shows placeholder image while video loads
- **source:** Video file URL from Pexels (free stock footage)

#### Gradient Overlay
```javascript
<div className="hero-overlay"></div>
```
- Dark semi-transparent layer on top of video
- Makes text readable over moving background

#### Animated Text
```javascript
<h1 className="hero-title">
  <span className="hero-word">Fly</span>
  <span className="hero-word">Beyond</span>
  <span className="hero-word">Luxury</span>
</h1>
```
- Each word has separate `<span>`
- CSS animates them with staggered timing
- Creates wave/cascade effect

#### Call-to-Action Button
```javascript
<Link to="/flights" className="btn btn-hero">
  <i className="bi bi-search"></i>
  Search Flights
</Link>
```
- Routes to `/flights` page
- Shows search icon from Bootstrap Icons
- Primary action user should take

#### Floating Stats Cards
```javascript
<div className="hero-stats">
  <div className="stat-card">
    <div className="stat-value">500+</div>
    <div className="stat-label">Destinations</div>
  </div>
  // ... more stat cards
</div>
```
- Decorative cards showing company stats
- Float over hero section
- Visible on desktop, hidden on mobile

#### Scroll Indicator
```javascript
<div className="scroll-indicator">
  <span>Scroll to explore</span>
</div>
```
- Shows user there's more content below
- Usually has down arrow animation
- Encourages scrolling

---

## 7. **PassengerForm.jsx**

### Purpose
Collects passenger information (name, email, phone, age, documents) for flight booking.

### Theory & Code Breakdown

#### Form Data Structure
```javascript
const [formData, setFormData] = useState({
  fullName: '',
  email: '',
  phone: '',
  age: '',
  aadhaarNumber: '',    // Indian ID
  passportNumber: '',
  mealPreference: 'standard',
  wheelchairAssistance: false
})
```

#### Multiple Passengers
```javascript
const [additionalPassengers, setAdditionalPassengers] = useState(
  Array.from({ length: Math.max((selectedSeats?.length || 0) - 1, 0) }, () => ({
    fullName: '',
    email: '',
    phone: '',
    age: '',
    passportNumber: '',
    mealPreference: 'standard'
  }))
)
```

- **Auto-generates form fields** based on number of seats selected
- If user selected 3 seats → 1 main passenger + 2 additional passenger forms
- Each passenger has own fields
- Reduces clicking - fields ready on load

#### Form Validation
```javascript
const validateForm = () => {
  const newErrors = {}
  
  if (!formData.fullName.trim()) {
    newErrors.fullName = 'Name is required'
  }
  if (!formData.email || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(formData.email)) {
    newErrors.email = 'Valid email required'
  }
  // ... more validations
  
  return Object.keys(newErrors).length === 0
}
```

**Validation Logic:**
- Check name not empty
- Email matches regex pattern: `user@domain.com`
- Phone is valid Indian format
- Age between 1-150
- Documents present if needed

#### Duplicate Passenger Check
```javascript
const validateDuplicatePassengers = (newErrors) => {
  const passengers = [formData, ...additionalPassengers]
  const emails = passengers.map(p => p.email?.toLowerCase())
  
  if (emails.length !== new Set(emails).size) {
    newErrors.duplicate = 'Duplicate email addresses found'
  }
}
```

- Ensures no two passengers have same email
- Uses Set to detect duplicates

#### Total Price Calculation
```javascript
const calculateTotalPrice = () => {
  const baseFareTotal = flight.baseFare * selectedSeats.length
  const mealCost = selectedSeats.length * 300  // ₹300 per meal
  const wheelchairCost = formData.wheelchairAssistance ? 500 : 0
  
  return baseFareTotal + mealCost + wheelchairCost
}
```

- Multiplies base fare by number of passengers
- Adds optional extras (meals, wheelchair)
- Shows total before booking

#### Form Submission
```javascript
const handleSubmit = (e) => {
  e.preventDefault()
  
  if (validateForm()) {
    const passengers = [formData, ...additionalPassengers]
    onNext({
      passengers,
      totalPrice: calculateTotalPrice()
    })
  }
}
```

- Validates all data
- Collects all passengers into one array
- Passes to parent component (payment page)

---

## 8. **SearchFilters.jsx**

### Purpose
Filter and sort flights by price, time of day, route, and date.

### Theory & Code Breakdown

#### Filter State
```javascript
const [filters, setFilters] = useState({
  source: '',              // BOM, DEL, etc.
  destination: '',
  date: 'YYYY-MM-DD',
  priceMin: 2000,          // ₹2000 minimum
  priceMax: 50000,         // ₹50000 maximum
  timeOfDay: 'all',        // morning, afternoon, evening, night
  sortBy: 'price-low'      // Sort order
})
```

#### Airport Options
```javascript
const airports = [
  { code: 'BOM', label: 'Mumbai' },
  { code: 'DEL', label: 'Delhi' },
  { code: 'BLR', label: 'Bangalore' },
  // ... more airports
]
```

- Maps airport codes to readable names
- Used in dropdown selects

#### Time of Day Categories
```javascript
const timeOptions = [
  { value: 'morning', label: 'Morning (6AM - 12PM)' },
  { value: 'afternoon', label: 'Afternoon (12PM - 6PM)' },
  { value: 'evening', label: 'Evening (6PM - 12AM)' },
  { value: 'night', label: 'Night (12AM - 6AM)' }
]
```

- Groups flights by departure time
- Helps users find convenient departure times

#### Sorting Options
```javascript
const sortOptions = [
  { value: 'price-low', label: 'Price: Low to High' },
  { value: 'price-high', label: 'Price: High to Low' },
  { value: 'duration', label: 'Duration: Shortest First' },
  { value: 'rating', label: 'Rating: Highest First' }
]
```

- Different ways to organize flight list
- Backend uses these values to sort results

#### useEffect - Auto-Trigger Filter
```javascript
useEffect(() => {
  onFiltersChange(filters)
}, [filters, onFiltersChange])
```

- Every time filter changes → calls parent's `onFiltersChange()`
- Parent receives updated filters → API call
- Real-time filtering as user adjusts sliders/dropdowns

#### Form Change Handler
```javascript
const handleChange = (e) => {
  const { name, value } = e.target
  setFilters(prev => ({
    ...prev,
    [name]: value
  }))
}
```

- Updates filter state when user changes input
- Uses bracket notation: `filters[name]` = value
- Triggers useEffect automatically

#### Price Range Slider
```javascript
<input type="range" name="priceMin" value={filters.priceMin} onChange={handleChange} min="500" max="50000" step="500" />
```

- Allows user to drag slider for price range
- Updates as user moves slider
- Backend filters flights within range

---

## 9. **SeatMap.jsx**

### Purpose
Interactive airplane seat selection. Shows available/booked seats and allows user to select seats.

### Theory & Code Breakdown

#### Seat Generation
```javascript
const SEAT_COLUMNS = ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'J', 'K']

function generateSeatLayout(classType, rows, columnsPerRow) {
  const prefix = classType === 'BUSINESS' ? 'B' : 'E'
  const seats = []

  for (let row = 1; row <= rows; row++) {
    for (let col = 0; col < columnsPerRow; col++) {
      seats.push({
        seatNumber: `${prefix}${row}${SEAT_COLUMNS[col]}`,
        seatStatus: 'AVAILABLE'  // or BOOKED, HOLD
      })
    }
  }
  return seats
}
```

- Generates all seats based on airplane row/column config
- Seat names: E1A (Economy, Row 1, Seat A), B2C (Business, Row 2, Seat C)
- Skips 'I' to avoid confusion with number 1

#### Seat Status Tracking
```javascript
const [seatLocks, setSeatLocks] = useState({})  // User's selected seats
const [lockTimers, setLockTimers] = useState({})  // Countdown timers
```

**Statuses:**
- **AVAILABLE:** Can be booked
- **BOOKED:** Already sold
- **HOLD:** Currently being booked by another user (countdown timer)
- **BLOCKED:** Out of service/not available

#### Polling for Real-Time Updates
```javascript
useEffect(() => {
  const interval = setInterval(() => {
    // Fetch latest seat data from backend every 8 seconds
    fetchFlightData()
  }, 8000)
  
  return () => clearInterval(interval)
}, [flight?.id])
```

- Every 8 seconds: checks if other users booked/held seats
- Updates component to show HOLD/BOOKED status
- Prevents overbooking
- Example: User A holds seat E2A → User B sees it as HOLD

#### Seat Lock Timer
```javascript
useEffect(() => {
  Object.keys(seatLocks).forEach(seatNumber => {
    // Each selected seat has countdown timer (usually 10-15 minutes)
    // If user doesn't complete booking → seat releases back to available
  })
}, [seatLocks])
```

- When user selects seat → 10 min timer starts
- Timer visible below seat (5:45 remaining)
- If timer expires → seat returned to pool
- Encourages user to complete checkout

#### Seat Selection Handler
```javascript
const handleSeatClick = (seat) => {
  // Can't select if already booked
  if (seat.seatStatus === 'BOOKED') return
  
  // Toggle selection
  setSelectedSeats(prev => {
    if (prev.includes(seat.seatNumber)) {
      // Deselect
      return prev.filter(s => s !== seat.seatNumber)
    } else {
      // Select (if within seat limit)
      if (prev.length < selectedSeats.length) {
        return [...prev, seat.seatNumber]
      }
    }
  })
}
```

- User clicks seat → toggles selection
- Can't select more seats than booked
- Selected seats highlighted in different color
- Shows total price update

#### Render Seat Display
```javascript
const renderSeat = (seat) => {
  const isSelected = isSeatSelected(seat.seatNumber)
  const isLocked = isSeatLocked(seat.seatNumber)
  
  return (
    <div 
      className={`seat ${seat.seatStatus.toLowerCase()} ${isSelected ? 'selected' : ''}`}
      onClick={() => handleSeatClick(seat)}
      title={seat.seatNumber}
    >
      {seat.seatNumber}
      {isLocked && <span className="countdown">{lockTimers[seat.seatNumber]}</span>}
    </div>
  )
}
```

- Renders individual seat as clickable div
- Color coding:
  - Gray: BOOKED
  - Green: AVAILABLE
  - Yellow: HOLD (with countdown)
  - Blue: SELECTED
- Shows seat number inside

---

## 10. **Toast.jsx** & **ToastProvider.jsx**

### Purpose
Notification system for success/error/warning messages throughout the app.

### Theory & Code Breakdown

#### Toast Component
```javascript
const Toast = ({ message, type = 'info', duration = 4000, onClose }) => {
  const [isVisible, setIsVisible] = useState(true)

  useEffect(() => {
    if (!duration) return
    const timer = setTimeout(() => {
      setIsVisible(false)
      onClose?.()
    }, duration)

    return () => clearTimeout(timer)
  }, [duration, onClose])
}
```

**Props:**
- **message:** `"Flight booked successfully!"`
- **type:** `'success'`, `'error'`, `'warning'`, `'info'`
- **duration:** How long to show (ms) - default 4 seconds
- **onClose:** Callback when toast closes

**Behavior:**
- Shows notification
- After 4 seconds → automatically disappears
- User can click X to close early
- Timer is cleaned up if component unmounts

#### Icon Display
```javascript
<span className="toast-icon">
  {type === 'success' && '✓'}
  {type === 'error' && '✕'}
  {type === 'warning' && '⚠'}
  {type === 'info' && 'ℹ'}
</span>
```

- Different icon for each notification type
- Visual indicator without needing images

---

#### ToastProvider Component
```javascript
export const ToastContext = React.createContext()

export function ToastProvider({ children }) {
  const [toasts, setToasts] = useState([])

  const addToast = useCallback((message, type = 'info', duration = 4000) => {
    const id = Date.now()
    setToasts(prev => [...prev, { id, message, type, duration }])
  }, [])

  const removeToast = useCallback((id) => {
    setToasts(prev => prev.filter(toast => toast.id !== id))
  }, [])

  return (
    <ToastContext.Provider value={{ addToast, removeToast }}>
      {children}
      <div className="toast-container">
        {toasts.map(toast => (
          <Toast
            key={toast.id}
            message={toast.message}
            type={toast.type}
            duration={toast.duration}
            onClose={() => removeToast(toast.id)}
          />
        ))}
      </div>
    </ToastContext.Provider>
  )
}
```

**Provider Pattern:**
- Wraps entire app in index.js
- Makes `addToast()` available everywhere via context
- Centralized toast management

#### useToast Hook
```javascript
export function useToast() {
  const context = React.useContext(ToastContext)
  if (!context) {
    throw new Error('useToast must be used within ToastProvider')
  }
  return context
}
```

**Usage in Components:**
```javascript
const { addToast } = useToast()

// Show success
addToast('Booking confirmed!', 'success', 4000)

// Show error
addToast('Payment failed', 'error', 4000)
```

**Advantages:**
- No prop drilling needed
- Global notification system
- Clean, reusable API

---

## 11. **WalletCard.jsx**

### Purpose
Display user's wallet balance and allow adding money for payments.

### Theory & Code Breakdown

#### Initial Load
```javascript
useEffect(() => {
  loadWalletBalance()
}, [])
```

- Fetches wallet balance when component mounts
- Called once on initial render

#### Loading Wallet Balance
```javascript
const loadWalletBalance = async () => {
  try {
    setLoading(true)
    const response = await walletApi.getBalance()
    setWalletBalance(response.balance || 0)
  } catch (error) {
    setWalletBalance(0)
  } finally {
    setLoading(false)
  }
}
```

**Flow:**
1. Set loading state → shows "Loading..."
2. API call to fetch balance
3. Store balance in state
4. Catch errors → default to 0
5. Always set loading false (finally block)

#### Adding Money
```javascript
const handleAddMoney = async () => {
  const numAmount = parseFloat(amount)

  // Validation
  if (!amount || numAmount <= 0) {
    onToast({ message: 'Enter valid amount', type: 'error' })
    return
  }

  try {
    setAdding(true)
    const response = await walletApi.addMoney(numAmount)
    
    // Update displayed balance
    setWalletBalance(response.balance || 0)
    
    // Notify other components
    window.dispatchEvent(new Event('walletUpdated'))
    
    // Clear input
    setAmount('')
    
    // Show success
    onToast({ 
      message: `₹${numAmount.toFixed(2)} added successfully`, 
      type: 'success' 
    })
  } catch (error) {
    onToast({ message: error.message, type: 'error' })
  } finally {
    setAdding(false)
  }
}
```

**Steps:**
1. Parse input amount to number
2. Validate (can't be 0 or empty)
3. Show loading state
4. API call: POST to add money
5. Update local balance state
6. **Dispatch event:** Notifies Header component to refresh its wallet display
7. Show success toast
8. Clear input field

#### Global Event Dispatch
```javascript
window.dispatchEvent(new Event('walletUpdated'))
```

- Fires custom event accessible to entire app
- Header component listens for this event
- Updates wallet balance in header immediately
- User sees balance change everywhere

#### Keyboard Support
```javascript
const handleKeyPress = (e) => {
  if (e.key === 'Enter') {
    handleAddMoney()
  }
}
```

- User can press Enter to submit instead of clicking button
- Better UX - faster for keyboard users

#### Display State Management
```javascript
const displayBalance = walletBalance !== null ? walletBalance.toFixed(2) : '0.00'
```

- Ensures always 2 decimal places: `₹5000.00`
- Handles null/undefined gracefully

#### Button Disable States
```javascript
<button
  disabled={adding || loading}
  onClick={handleAddMoney}
>
  {adding ? 'Adding...' : 'Add Money'}
</button>
```

- Button disabled while loading or adding
- Prevents double-click submissions
- Changes text to show current action

---

# Component Integration Flow (Complete User Journey)

```
USER ARRIVES ON HOMEPAGE
↓
HeroSection shows brand + Search CTA
↓
USER CLICKS "Search Flights"
↓
SearchFlights Page loads with SearchFilters
↓
USER FILTERS BY: Route, Date, Price, Time
↓
FlightCards display filtered results
↓
USER CLICKS FLIGHT CARD
↓
FlightDetails Page shows full details + SeatMap
↓
SeatMap allows user to select seats (real-time sync)
↓
USER CLICKS NEXT
↓
PassengerForm collects name, email, age, docs for all passengers
↓
USER CLICKS NEXT
↓
Payment page shows with WalletCard balance
↓
USER CAN ADD MONEY to wallet (Toast confirms success)
↓
USER COMPLETES PAYMENT
↓
Header shows Toast: "Booking Confirmed!"
↓
Confirmation Page displays ticket details
↓
USER RECEIVES EMAIL with PNR and flight details
```

---

# Pages (Full Page Components)

## 1. **Booking.jsx**

### Purpose
Placeholder page for booking step (link between seat selection and payment).

### Imports
```javascript
import React from 'react'
import { useParams, Link } from 'react-router-dom'
```

- **React:** Core library
- **useParams:** Hook to extract URL parameters (`:flightId`)
- **Link:** Component for client-side navigation

### Theory & Code Breakdown

#### URL Parameters
```javascript
const { flightId } = useParams()
```

- Extracts `flightId` from URL route: `/booking/:flightId`
- Example: `/booking/5` → `flightId = "5"`
- Used to fetch flight details for booking

#### Current Implementation
```javascript
return (
  <section className="page booking container">
    <h1>Booking</h1>
    <p>Booking form for flight <strong>{flightId}</strong>.</p>
    <Link to="/payment/sample-booking-id">Proceed to payment (demo)</Link>
  </section>
)
```

**Current Status:** This is a stub/placeholder page
- Shows minimal UI
- Demo link to payment page
- In production, would contain detailed booking summary

#### Role in Flow
```
User selects seats (SeatMap) → Booking page displays → 
Link to Payment page → Completes booking
```

**Note:** This page could be enhanced to show:
- Flight summary
- Seat selections
- Price breakdown
- Passenger information summary

---

## 2. **Confirmation.jsx**

### Purpose
Displays success message and booking details after successful payment.

### Imports
```javascript
import React, { useEffect, useState } from 'react'
import { useParams, useLocation, useNavigate } from 'react-router-dom'
import { useToast } from '../components/ToastProvider'
import '../styles/flights.css'
```

- **useParams:** Extract `:bookingId` from URL
- **useLocation:** Access state passed from previous page
- **useNavigate:** Redirect if no booking data
- **useToast:** Show success notification

### Theory & Code Breakdown

#### Extracting Data from Navigation
```javascript
const location = useLocation()
const [bookingData] = useState(location.state?.bookingData || null)
const [payment] = useState(location.state?.payment || null)
```

**Flow:**
1. User completes payment on Payment page
2. Payment page calls: `navigate('/confirmation/ABC123', { state: { bookingData, payment } })`
3. Confirmation page receives data via `location.state`
4. Stores in state
5. Displays booking details

**Why not fetch from backend?**
- Immediate display (no loading)
- Better UX (instant confirmation)
- Data already at hand from payment

#### Confirmation Timestamp
```javascript
const [confirmationTime] = useState(new Date().toLocaleString('en-IN'))
```

- Records exact time confirmation page opened
- Format: `13/05/2026, 10:30:45 AM` (Indian locale)
- Static value (doesn't update on re-render)

#### Auto-Show Toast on Mount
```javascript
useEffect(() => {
  if (bookingData) {
    addToast(`✓ Your booking #${bookingId} has been successfully confirmed!`, 'success', 5000)
  } else {
    // If no booking data, redirect after 3 seconds
    setTimeout(() => navigate('/flights'), 3000)
  }
}, [bookingId, bookingData, navigate, addToast])
```

**Logic:**
1. If `bookingData` exists → Show success toast for 5 seconds
2. If no data → User directly accessed URL (shouldn't happen)
   - Wait 3 seconds
   - Redirect to flights search
3. Toast disappears after 5 seconds (user can stay on page)

#### Loading State
```javascript
if (!bookingData) {
  return (
    <section className="page confirmation container">
      <div className="loading-message">
        <div className="spinner"></div>
        <p>Loading confirmation details...</p>
      </div>
    </section>
  )
}
```

- If no booking data received → show loader
- Should rarely happen (normally always has data)

#### Confirmation Header Section
```javascript
<div style={{ background: 'linear-gradient(135deg, #1F4DA0 0%, #D4AF37 100%)', ... }}>
  <div style={{ fontSize: '3rem' }}>✓</div>
  <h1>Booking Confirmed!</h1>
</div>
```

- Gradient background: Company branding colors
- Large checkmark icon (✓) 
- Celebratory tone

#### Booking Reference Display
```javascript
<div style={{ background: '#f9f9f9', border: '2px dashed #D4AF37' }}>
  <p>Booking ID</p>
  <p style={{ fontSize: '1.8rem', fontWeight: '700', fontFamily: 'monospace' }}>
    #{bookingId}
  </p>
</div>
```

- Highlighted box with booking ID
- Monospace font for easy copying
- Dashed border emphasizes importance

#### Passenger Details Grid
```javascript
<div style={{ display: 'grid', gap: '12px' }}>
  <div>
    <p style={{ color: '#999' }}>Name</p>
    <p>{bookingData.passengerName}</p>
  </div>
  // ... more fields
</div>
```

- Displays all passenger data from `bookingData`
- Label above value
- Clean grid layout

#### Seat Display
```javascript
<div style={{ display: 'flex', flexWrap: 'wrap', gap: '10px' }}>
  {bookingData.seatNumbers.map((seat, idx) => (
    <div key={idx} style={{ background: '#1F4DA0', color: 'white', ... }}>
      Seat {seat}
    </div>
  ))}
</div>
```

- Maps through all selected seats
- Shows as separate badges
- Blue background with white text

#### Co-Passengers Section
```javascript
{bookingData.additionalPassengers && bookingData.additionalPassengers.length > 0 && (
  <div>
    <h3>Co-Passengers</h3>
    {bookingData.additionalPassengers.map((passenger, idx) => (
      // Display each passenger
    ))}
  </div>
)}
```

- Only shows if additional passengers exist
- Maps through array showing names, ages, meal prefs

#### Payment Details
```javascript
<div style={{ background: 'linear-gradient(...)', ... }}>
  <span>Total Amount Paid:</span>
  <span style={{ color: '#D4AF37', fontSize: '1.5rem' }}>
    ₹{bookingData.totalAmount.toLocaleString('en-IN')}
  </span>
</div>
```

- Shows total amount in Indian Rupees
- Highlighted in gold color (#D4AF37)
- Transaction ID from payment provider

#### Important Information Box
```javascript
<div style={{ background: '#fff3cd', border: '1px solid #ffc107', ... }}>
  <h4>📧 Next Steps</h4>
  <ul>
    <li>Confirmation email sent to {email}</li>
    <li>Check email for boarding pass</li>
    <li>Arrive 2 hours before departure</li>
    <li>Bring valid ID and Aadhar card</li>
  </ul>
</div>
```

- Yellow warning/info box
- Lists important instructions
- Email address inserted dynamically

#### Action Buttons
```javascript
<button onClick={() => navigate('/account/reservations')}>
  View My Bookings
</button>
<button onClick={() => navigate('/flights')}>
  Book Another Flight
</button>
```

- Two options:
  1. View existing bookings in account
  2. Search for new flights

#### Contact Information
```javascript
<p>Need help? Contact support@skylineairways.com or 1800-SKYLINE</p>
```

- Support contact details

---

## 3. **FlightDetails.jsx**

### Purpose
Shows complete flight information with seat map and booking flow (3-step process: Details → Seats → Passenger Info).

### Imports
```javascript
import React, { useEffect, useState } from 'react'
import { useParams, useNavigate } from 'react-router-dom'
import { useToast } from '../components/ToastProvider'
import SeatMap from '../components/SeatMap'
import PassengerForm from '../components/PassengerForm'
import '../styles/flights.css'
```

- **useParams:** Extract `:id` (flight ID)
- **useNavigate:** Switch between steps
- **useToast:** Show notifications
- **SeatMap:** Embedded seat selection component
- **PassengerForm:** Embedded passenger info component

### Theory & Code Breakdown

#### State Management
```javascript
const [flight, setFlight] = useState(null)
const [loading, setLoading] = useState(true)
const [error, setError] = useState(null)
const [selectedSeats, setSelectedSeats] = useState([])
const [currentStep, setCurrentStep] = useState('details') // 'details', 'seats', 'passenger'
const [walletBalance, setWalletBalance] = useState(null)
const [bookingConfirmed, setBookingConfirmed] = useState(false)
```

**States Track:**
- Flight data fetching (loading/error)
- User selected seats
- Current 3-step progress
- Wallet balance for payment
- Booking success

#### Fetch Flight Data
```javascript
useEffect(() => {
  const loadFlight = async () => {
    try {
      setLoading(true)
      const response = await flightApi.getFlightById(id)
      setFlight(response)
    } catch (err) {
      setError(err.message)
    } finally {
      setLoading(false)
    }
  }
  
  loadFlight()
  window.scrollTo(0, 0)
}, [id, addToast])
```

- Loads flight when page mounts or ID changes
- Handles loading/error states
- Scrolls to top
- Cleans up on unmount

#### Time Formatting Functions
```javascript
const formatTime = (timeStr) => {
  if (!timeStr) return '--'
  try {
    return new Date(timeStr).toLocaleTimeString('en-IN', { 
      hour: '2-digit',
      minute: '2-digit',
      hour12: true
    })
  } catch {
    return timeStr
  }
}
```

- Converts `2026-05-13T10:30:00` to `10:30 AM`
- Error handling for invalid dates

#### Duration Calculation
```javascript
const getDuration = (departure, arrival) => {
  if (!departure || !arrival) return '--'
  try {
    const diff = new Date(arrival) - new Date(departure)
    const hours = Math.floor(diff / 3600000)
    const mins = Math.floor((diff % 3600000) / 60000)
    return `${hours}h ${mins}m`
  } catch {
    return '--'
  }
}
```

- Calculates flight duration
- Subtracts arrival - departure timestamps
- Converts milliseconds to hours:minutes

#### Service Detection
```javascript
const hasService = (key) => {
  const services = flight?.services
  if (Array.isArray(services)) {
    return services.includes(key)
  }
  if (typeof services === 'object') {
    return services[key] === true
  }
  return false
}
```

- Flexible service detection
- Handles both array and object formats
- Example: `services: ['meals', 'wifi']` or `services: { meals: true }`

#### Seat Class Sorting
```javascript
const sortedSeatClasses = [...(flight?.seatClasses || [])].sort((a, b) => {
  const order = { BUSINESS: 0, ECONOMY: 1 }
  return (order[a.classType] ?? 2) - (order[b.classType] ?? 2)
})
```

- Premium business seats first
- Economy seats second
- Unknown types last
- Non-mutating spread prevents original array modification

#### Seat Statistics
```javascript
const bookedSeats = allSeats.filter(s => s.seatStatus === 'BOOKED' || s.seatStatus === 'OCCUPIED')
const availableSeats = allSeats.filter(s => s.seatStatus === 'AVAILABLE')
const totalSeats = allSeats.length || flight?.totalSeats
```

- Counts seats by status
- Used in availability display

#### Authentication Check
```javascript
const ensureAuthenticated = () => {
  const token = localStorage.getItem('skyline_user_token') || sessionStorage.getItem('skyline_user_token')
  if (token) return true
  
  addToast('Please sign in to continue booking.', 'error', 3500)
  navigate('/login')
  return false
}
```

- Checks if user has auth token
- Forces login if not authenticated
- Shows error toast

#### Step Handlers
```javascript
const handleStartBooking = () => {
  setCurrentStep('seats')
  addToast('Select your seats to continue', 'info', 3000)
}

const handleSeatsSelected = (seats) => {
  setSelectedSeats(seats)
  setCurrentStep('passenger')
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const handleBackStep = () => {
  if (currentStep === 'passenger') {
    setCurrentStep('seats')
  } else if (currentStep === 'seats') {
    setCurrentStep('details')
  }
}
```

- Navigate between 3 steps
- Smooth scrolling between steps
- Back button to previous step

#### 3-Step Rendering
```javascript
if (currentStep === 'details') {
  return <FlightDetailsDisplay ... />
}

if (currentStep === 'seats') {
  return <SeatMapDisplay ... />
}

if (currentStep === 'passenger') {
  return <PassengerFormDisplay ... />
}
```

- Conditional rendering based on `currentStep`
- Each step shows different UI

#### Step 1: Flight Details Display
```javascript
<div className="flight-details-hero">
  <div className="flight-image-container">
    <img src={flight.flightImage} ... />
  </div>
  
  <div className="flight-details-main">
    <h1>{flight.flightNumber}</h1>
    <p>{flight.aircraftType}</p>
  </div>
</div>
```

- Shows flight image
- Flight number and aircraft type
- Header with premium badge

#### Route Display
```javascript
<div className="route-section">
  <div className="route-segment">
    <div className="airport-code">{flight.sourceAirport}</div>
    <div className="time">{formatTime(flight.departureTime)}</div>
    <div className="date">{formatDate(flight.departureTime)}</div>
  </div>
  
  <div className="route-divider">
    <span>{getDuration(...)}</span>
    <svg><!-- Arrow line --></svg>
  </div>
  
  <div className="route-segment">
    {/* Same for destination */}
  </div>
</div>
```

- Shows departure and arrival airports
- Times and dates
- Duration with arrow graphic
- Visual representation of route

#### Seat Classes Information
```javascript
<div className="seat-classes-info">
  <h3>Available Seat Classes</h3>
  {sortedSeatClasses.map(seatClass => (
    <div className="class-card">
      <div>{seatClass.className}</div>
      <div>Total Seats: {seatClass.totalSeats}</div>
      <div>Booked Seats: {bookedCount}</div>
      <div>Available Seats: {availableCount}</div>
      <div>Price per Seat: ₹{seatClass.pricePerSeat}</div>
    </div>
  ))}
</div>
```

- Card for each seat class
- Shows availability
- Price per seat
- Helps user choose class

#### Step 2: SeatMap Component
```javascript
<SeatMap 
  flight={flight} 
  selectedSeats={selectedSeats} 
  setSelectedSeats={setSelectedSeats}
  onBack={handleBackStep}
  onNext={handleSeatsSelected}
  isLoading={processingBooking}
/>
```

- Passes flight data to SeatMap
- SeatMap handles seat selection logic
- Returns selected seats on `onNext`

#### Generate Booking Amount
```javascript
const calculateBookingAmount = () => {
  let totalAmount = 0
  
  selectedSeats.forEach(seatNumber => {
    const seat = allSeats.find(s => s.seatNumber === seatNumber)
    const seatClass = sortedSeatClasses.find(...)
    const pricePerSeat = Number(...)
    totalAmount += pricePerSeat
  })
  
  return totalAmount
}
```

- Calculates total by summing seat prices
- Finds each seat's associated class
- Uses class pricing

#### Step 3: PassengerForm Component
```javascript
<PassengerForm 
  flight={flight}
  selectedSeats={selectedSeats}
  onBack={handleBackStep}
  onNext={handlePassengerSubmit}
  isLoading={processingBooking}
/>
```

- Collects passenger information
- Email, name, age, documents
- Additional passengers for group bookings

#### Wallet Payment Handler
```javascript
const handleApproveWalletPayment = async () => {
  try {
    setConfirmingWalletPayment(true)
    
    // 1. Create booking in backend
    const bookingResponse = await bookingApi.createBooking({
      flightId,
      userId,
      seats: selectedSeats,
      passengers: pendingPassengerData.passengers,
      totalAmount: pendingTotalAmount
    })
    
    // 2. Process wallet payment
    const paymentResponse = await walletApi.deductFare(pendingTotalAmount)
    
    // 3. Mark booking as confirmed
    await bookingApi.confirmBooking(bookingResponse.id)
    
    // 4. Redirect to confirmation
    navigate(`/confirmation/${bookingResponse.id}`, {
      state: {
        bookingData: {...},
        payment: paymentResponse
      }
    })
  } catch (err) {
    addToast(err.message, 'error')
  }
}
```

**Payment Flow:**
1. Create booking record
2. Deduct payment from wallet
3. Update booking status
4. Navigate to confirmation with state

#### Error States
```javascript
if (loading) {
  return <LoadingSpinner />
}

if (error) {
  return <ErrorMessage error={error} />
}

if (!flight) {
  return <NotFoundMessage />
}
```

- Graceful error handling
- User-friendly messages
- Back button to flights list

---

## 4. **Reservations.jsx** (My Bookings Page)

### Purpose
Displays all user bookings with cancel/download boarding pass functionality.

### Imports
```javascript
import React, { useEffect, useState } from 'react'
import { useNavigate } from 'react-router-dom'
import { bookingApi } from '../utils/apiService'
```

- **useNavigate:** For future redirects
- **bookingApi:** Fetch and cancel bookings

### Theory & Code Breakdown

#### Formatting Helpers
```javascript
const formatDate = (value) => {
  if (!value) return '—'
  const date = new Date(value)
  if (Number.isNaN(date.getTime())) return '—'
  return date.toLocaleDateString('en-IN', {
    month: 'short',
    day: 'numeric',
    year: 'numeric'
  })
}
// Output: "13 May 2026"

const formatAmount = (value) => {
  if (!value) return '—'
  const amount = Number(value)
  if (Number.isNaN(amount)) return '—'
  return `₹${amount.toLocaleString('en-IN')}`
}
// Output: "₹5,00,000"

const formatDateTime = (value) => {
  // Same as formatDate but includes time
}
```

- Defensive formatting (null checks)
- Indian locale formatting
- Consistent UI display

#### State Management
```javascript
const [bookings, setBookings] = useState([])
const [loading, setLoading] = useState(false)
const [error, setError] = useState(null)
const [successBanner, setSuccessBanner] = useState('')
const [userId, setUserId] = useState(null)
const [cancellingBookingId, setCancellingBookingId] = useState(null)
```

- Bookings data array
- Loading/error states
- Success message banner
- Track which booking is being cancelled

#### Success Message from Session
```javascript
useEffect(() => {
  const message = sessionStorage.getItem('skyline_booking_success')
  if (message) {
    setSuccessBanner(message)
    sessionStorage.removeItem('skyline_booking_success')  // Clear after use
  }
}, [])
```

- Payment page sets: `sessionStorage.setItem('skyline_booking_success', message)`
- This page retrieves it
- Shows in banner, then clears
- One-time display per booking

#### Fetch User's Bookings
```javascript
useEffect(() => {
  async function fetchBookings() {
    const currentUserId = getCurrentUserId()
    setUserId(currentUserId)
    
    if (!currentUserId) {
      setError('Please sign in to view bookings')
      return
    }
    
    try {
      setLoading(true)
      const response = await bookingApi.getUserBookings(currentUserId)
      setBookings(response)
    } catch (err) {
      setError(err.message)
    } finally {
      setLoading(false)
    }
  }
  
  fetchBookings()
}, [])
```

- Gets current user ID from auth storage
- Fetches all bookings for that user
- Error if not logged in
- Runs once on mount

#### Cancel Booking Handler
```javascript
const handleCancelBooking = async (bookingId) => {
  // Confirm with user first
  if (!window.confirm('Sure you want to cancel? Refund based on timing.')) {
    return
  }
  
  setCancellingBookingId(bookingId)
  
  try {
    const cancelledBooking = await bookingApi.cancelBooking(bookingId)
    
    // Update local state
    setBookings(prevBookings => 
      prevBookings.map(booking => 
        booking.id === bookingId ? cancelledBooking : booking
      )
    )
    
    setSuccessBanner('Booking cancelled. Refund processed to wallet.')
    setTimeout(() => setSuccessBanner(''), 5000)  // Auto-clear
  } catch (err) {
    setError(err.message)
  } finally {
    setCancellingBookingId(null)
  }
}
```

**Steps:**
1. Confirm with user
2. Show loading state
3. API call to cancel
4. Update local bookings list
5. Show success message
6. Auto-clear after 5 seconds

**Refund Policy:**
```
< 1 day: No refund
1-2 days: 25% refund
2-4 days: 50% refund
4-5 days: 75% refund
> 5 days: 75% refund (penalty for last-minute)
```

#### Download Boarding Pass
```javascript
const triggerBoardingPassDownload = async (booking) => {
  try {
    setError(null)
    
    // Fetch flight details
    const flightDetails = await flightApi.getFlightById(booking.flightId)
    
    // Generate PDF using jsPDF
    const pdf = new jsPDF()
    pdf.text(`Boarding Pass - ${booking.id}`, 10, 10)
    pdf.text(`Flight: ${flightDetails.flightNumber}`, 10, 30)
    pdf.text(`From: ${flightDetails.sourceAirport}`, 10, 50)
    pdf.text(`To: ${flightDetails.destinationAirport}`, 10, 70)
    pdf.text(`Seats: ${booking.seatNumbers.join(', ')}`, 10, 90)
    // ... more details
    
    // Download PDF
    pdf.save(`boarding-pass-${booking.id}.pdf`)
  } catch (err) {
    setError(err.message)
  }
}
```

**Flow:**
1. Fetch full flight details from API
2. Generate PDF document using jsPDF library
3. Add flight info, passenger, seats, QR code
4. Download as `.pdf` file

#### Page Header
```javascript
<h1 className="text-6xl md:text-7xl font-black">My Reservations</h1>
<p className="text-gray-400">Manage your premium flight bookings</p>
<div className="w-20 h-1 bg-gradient-to-r from-[#D4AF37]" />
```

- Large title
- Subtitle description
- Gold underline (brand color)

#### Loading State
```javascript
{loading && (
  <div>
    <div className="spinner"></div>
    <p>Loading your reservations...</p>
  </div>
)}
```

- Animated spinner while fetching

#### Empty State
```javascript
{!loading && bookings.length === 0 && (
  <div>
    <p>No active bookings</p>
    <a href="/flights">Book a Flight</a>
  </div>
)}
```

- Guidance when no bookings
- Link to search flights

#### Booking Card Structure
```javascript
{bookings.map((booking) => (
  <div key={booking.id} style={{ ... }}>
    
    {/* Header with ID and Status */}
    <div style={{ display: 'flex', justifyContent: 'space-between' }}>
      <div>
        <div>Booking Reference</div>
        <div>#{booking.id}</div>
      </div>
      <div>{booking.status}</div>
    </div>
    
    {/* Cancel & Download Buttons */}
    {booking.status === 'CONFIRMED' && (
      <button onClick={() => downloadBoardingPass(booking)}>
        Download Boarding Pass
      </button>
      <button onClick={() => handleCancelBooking(booking.id)}>
        Cancel Booking
      </button>
    )}
    
    {/* Flight Info */}
    <div>
      <div>Flight</div>
      <a href={`/flight/${booking.flightId}`}>
        View Flight #{booking.flightId}
      </a>
    </div>
    
    {/* Seat Numbers */}
    <div>
      <div>Seats</div>
      <div>{booking.seatNumbers.map(s => <span>{s}</span>)}</div>
    </div>
    
    {/* Primary Passenger */}
    <div>
      <div>{booking.passengerName}</div>
      <div>📧 {booking.passengerEmail}</div>
      <div>📱 {booking.passergerPhone}</div>
    </div>
    
    {/* Total Amount */}
    <div>
      <div>₹{formatAmount(booking.totalAmount)}</div>
    </div>
    
    {/* Additional Passengers Grid */}
    {booking.additionalPassengers.length > 0 && (
      <div>
        <div>Additional Passengers</div>
        {booking.additionalPassengers.map((p, idx) => (
          <div>
            <div>{p.fullName}</div>
            <div>Age: {p.age}</div>
            <div>Meal: {p.mealPreference}</div>
          </div>
        ))}
      </div>
    )}
    
  </div>
))}
```

**Card Sections:**
1. **Booking ID & Status** - Reference and current status
2. **Flight Link** - Clickable link to flight details
3. **Booked Date** - When the booking was made
4. **Seat Numbers** - Selected seats displayed as badges
5. **Primary Passenger** - Name, email, phone
6. **Total Amount** - Large, highlighted price
7. **Additional Passengers** - Grid of co-travelers

#### Responsive Styling
```javascript
style={{ 
  background: 'linear-gradient(135deg,#0b0f1a 0%, #111827 100%)',
  borderRadius: 20,
  boxShadow: '0 24px 48px rgba(2,6,23,0.6)',
  border: '1px solid rgba(212,175,55,0.08)'
}}
```

- Dark gradient background
- Shadow for depth
- Gold accent border
- Matches company theme

#### Button States
```javascript
<button
  onClick={() => handleCancelBooking(booking.id)}
  disabled={cancellingBookingId === booking.id}
  style={{
    background: cancellingBookingId === booking.id ? '#374151' : '#dc2626',
    opacity: cancellingBookingId === booking.id ? 0.7 : 1,
    cursor: cancellingBookingId === booking.id ? 'not-allowed' : 'pointer'
  }}
>
  {cancellingBookingId === booking.id ? 'Cancelling...' : 'Cancel Booking'}
</button>
```

**States:**
- Normal: Red background, clickable
- Loading: Gray background, disabled, "Cancelling..."
- Prevents double-click submissions

---

## Pages Import Structure in App.jsx

```javascript
import Home from './pages/Home'
import SearchFlights from './pages/SearchFlights'
import FlightDetails from './pages/FlightDetails'
import Booking from './pages/Booking'
import Confirmation from './pages/Confirmation'
import Reservations from './pages/Reservations'
import Login from './pages/Login'
import Register from './pages/Register'

// In routing:
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/flights" element={<SearchFlights />} />
  <Route path="/flight/:id" element={<FlightDetails />} />
  <Route path="/booking/:flightId" element={<Booking />} />
  <Route path="/confirmation/:bookingId" element={<Confirmation />} />
  <Route path="/account/reservations" element={<Reservations />} />
  <Route path="/login" element={<Login />} />
  <Route path="/register" element={<Register />} />
</Routes>
```

---

## Complete Booking Flow Diagram

```
1. USER LOGS IN (Login page)
   ↓
2. SEARCHES FLIGHTS (SearchFlights page with FlightCard components)
   ↓
3. CLICKS FLIGHT (Navigates to /flight/:id)
   ↓
4. FLIGHT DETAILS PAGE (FlightDetails.jsx - Step 1: Details)
   - Shows flight info, route, seat classes
   - Click "Book This Flight" button
   ↓
5. SEAT SELECTION (FlightDetails.jsx - Step 2: Seats)
   - SeatMap component shows airplane layout
   - User selects seats
   - Real-time availability sync every 8 seconds
   - Click "Next" to continue
   ↓
6. PASSENGER INFO (FlightDetails.jsx - Step 3: Passenger)
   - PassengerForm collects details
   - Auto-generates forms for co-passengers
   - Validates email, phone, age
   - Click "Proceed to Payment"
   ↓
7. PAYMENT MODAL (In FlightDetails)
   - Shows wallet balance
   - User approves deduction
   - API creates booking + processes payment
   ↓
8. CONFIRMATION PAGE (Confirmation.jsx)
   - Shows booking #, passenger details, seats, amount
   - Toast notification: "Booking confirmed!"
   - Email sent with details
   - Links to "View My Bookings" or "Book Another"
   ↓
9. MY BOOKINGS (Reservations.jsx)
   - User can view all bookings
   - Download boarding pass (PDF)
   - Cancel booking (with refund policy)
   - Shows status and passenger info
```

---

## Data Flow Between Pages

```
SearchFlights (shows flights)
  ↓ (click flight)
  ↓
FlightDetails (Step 1: showsDetails)
  ↓ (click Book This Flight)
  ↓
FlightDetails (Step 2: SeatMap)
  selectedSeats = ["E1A", "E1B", ...]
  ↓ (click Next)
  ↓
FlightDetails (Step 3: PassengerForm)
  passengerData = {
    passengers: [...],
    totalAmount: 10000
  }
  ↓ (click Proceed to Payment)
  ↓
Wallet Payment Modal
  ↓ (approve payment)
  ↓
navigate('/confirmation/ABC123', {
  state: {
    bookingData: { passengers, seats, flight... },
    payment: { id, amount, timestamp... }
  }
})
  ↓
Confirmation Page
  ↓ (click View My Bookings)
  ↓
Reservations Page (shows all bookings)
```

**Key Point:** Data passed via `location.state` in navigate - not via URL parameters

---

# Utility Files Deep Dive

## 1. **apiService.js** - Central API Gateway Handler

### WHAT?
Central gateway for all HTTP API calls to backend microservices. Acts as a middleware between React components and backend APIs.

### WHY?
- **Centralized Configuration:** All API URLs in one place (easier to change)
- **Authentication Management:** Automatically attaches JWT token to all requests
- **Error Handling:** Consistent error handling and user-friendly messages
- **Token Refresh:** Clears auth on 401 (unauthorized) errors
- **Timeout Management:** Prevents hanging requests

### HOW?

#### API Gateway URL Configuration
```javascript
const API_GATEWAY_URL = import.meta.env.VITE_API_GATEWAY_URL || '/api'
const AUTH_SERVICE_WALLET_URL = import.meta.env.VITE_AUTH_SERVICE_WALLET_URL || 'http://localhost:8086/api'
const REQUEST_TIMEOUT_MS = 10000
```

**How it works:**
- Reads environment variables from `.env` file
- Falls back to default local URLs if not set
- Example: `/api` routes through proxy during dev, actual gateway in production

#### Get Auth Token
```javascript
function getAuthToken() {
  return localStorage.getItem('skyline_user_token') || sessionStorage.getItem('skyline_user_token')
}
```

**How it works:**
- Checks localStorage first (persistent login)
- Falls back to sessionStorage (temporary session)
- Returns token string or undefined
- Token format: JWT token like `eyJhbGc...`

#### Fetch with Timeout
```javascript
async function fetchWithTimeout(url, options = {}) {
  const controller = new AbortController()
  const timeoutMs = Number(options.timeoutMs ?? REQUEST_TIMEOUT_MS)
  const timeoutId = window.setTimeout(() => controller.abort(...), timeoutMs)
  
  try {
    return await fetch(url, {
      ...fetchOptions,
      signal: controller.signal
    })
  } finally {
    window.clearTimeout(timeoutId)
  }
}
```

**How it works:**
- Creates AbortController to cancel requests
- Sets timer for timeout duration (default 10 seconds)
- If timer fires before response → aborts request
- Clears timer after response (prevents memory leaks)

**Example:** If booking takes > 10 seconds, request aborts with "timeout" error

#### Main API Request Function
```javascript
async function apiRequest(endpoint, options = {}) {
  const url = `${API_GATEWAY_URL}${endpoint}`
  const authToken = getAuthToken()
  
  const response = await fetchWithTimeout(url, {
    headers: {
      'Content-Type': 'application/json',
      ...(authToken ? { Authorization: `Bearer ${authToken}` } : {}),
      ...options.headers
    },
    ...options
  })

  if (!response.ok) {
    // Handle error responses
    if (response.status === 401) {
      clearAuthState()  // Force re-login
    }
    throw new Error(errorMessage)
  }

  return await response.json()
}
```

**Flow:**
1. Build full URL: `/api` + `/v1/bookings`
2. Get auth token from storage
3. Add Authorization header: `Authorization: Bearer TOKEN`
4. Send request with timeout
5. Check response status
6. If 401 (unauthorized) → clear auth, force logout
7. Parse and return JSON

#### Clear Auth State
```javascript
function clearAuthState() {
  localStorage.removeItem('skyline_user_token')
  localStorage.removeItem('skyline_user_name')
  localStorage.removeItem('skyline_user_id')
  sessionStorage.removeItem('skyline_user_token')
  window.dispatchEvent(new Event('authChange'))
}
```

**When called:**
- User token expires (401 error)
- User clicks logout
- Account deleted

**What happens:**
- Removes all auth data from storage
- Fires event so Header component updates
- User redirected to login page

#### Wallet-Specific Request
```javascript
async function walletRequest(endpoint, options = {}) {
  try {
    return await apiRequest(endpoint, { ...options, silent: true })
  } catch (error) {
    if (/401|Unauthorized/i.test(String(error?.message || ''))) {
      throw error
    }
    throw error
  }
}
```

**Why separate function?**
- Wallet endpoints may have different routing
- CORS issues in development require special handling
- Silent errors for less critical wallet operations

#### Validate Passenger Identifiers
```javascript
function validatePassengerIdentifiers(bookingData) {
  const seen = new Set()
  const fields = [
    ['EMAIL', bookingData.passengerEmail],
    ['PHONE', bookingData.passengerPhone],
    ['AADHAAR', bookingData.aadhaarNumber],
    ['PASSPORT', bookingData.passportNumber]
  ]

  for (const [type, value] of fields) {
    if (addIdentifier(seen, type, value)) {
      throw new Error('Duplicate passenger details found')
    }
  }
  
  // Check additional passengers too
  bookingData.additionalPassengers.forEach(passenger => {
    // Same validation for co-passengers
  })
}
```

**Why?**
- Prevents double-booking (same person in multiple seats)
- Ensures unique identifiers per passenger
- Email, phone, Aadhar, passport cannot repeat

**Example:** User books 2 seats, tries to use same email for both → Error!

### WHERE?
Used in **every page/component** that needs backend data:
- FlightDetails page (fetch flight data)
- Confirmation page (create booking)
- Header (load wallet balance)
- Reservations page (fetch bookings)

### WHEN?
```javascript
// In components:
const response = await apiRequest('/v1/flights/5', { method: 'GET' })
const booking = await apiRequest('/v1/bookings', {
  method: 'POST',
  body: JSON.stringify(bookingData)
})
```

---

## 2. **bookingApi.js** - Booking-Specific API Methods

### WHAT?
Wrapper around API calls for booking operations. Contains helper functions for generating booking IDs, validating passengers, and managing user authentication.

### WHY?
- **Booking-Specific Logic:** Booking operations are complex and need dedicated methods
- **ID Generation:** Creates meaningful booking references (SKY-260513-A1B2C)
- **User ID Extraction:** Decodes JWT tokens to get user information
- **Local Fallback:** Saves bookings locally if backend fails
- **Passenger Deduplication:** Ensures no duplicate passengers

### HOW?

#### Generate Booking Reference
```javascript
export function generateBookingReference() {
  const now = new Date()
  const year = String(now.getFullYear()).slice(-2)      // 26
  const month = String(now.getMonth() + 1).padStart(2, '0')  // 05
  const date = String(now.getDate()).padStart(2, '0')   // 13
  
  const chars = '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ'
  let suffix = ''
  for (let i = 0; i < 5; i++) {
    suffix += chars.charAt(Math.floor(Math.random() * chars.length))
  }
  
  return `SKY-${year}${month}${date}-${suffix}`
}
```

**Example Output:** `SKY-260513-A1B2C`

**How it works:**
1. Extract current date (year, month, day)
2. Generate 5 random alphanumeric characters
3. Combine into reference format: `SKY-YYMMDD-XXXXX`

**When used:**
- When creating a new booking
- Display to user as confirmation reference
- Later used to find booking in database

#### Get Current User ID
```javascript
function getCurrentUserId() {
  // Try localStorage first
  const localUserId = getStoredUserId()
  if (localUserId !== null) return localUserId

  // Decode from JWT token
  const token = getAuthToken()
  if (token) {
    try {
      const payload = JSON.parse(atob(token.split('.')[1]))
      const rawId = payload.userId || payload.id || payload.sub
      if (/^\d+$/.test(String(rawId).trim())) {
        return Number(rawId)
      }
    } catch (e) {
      console.error('Error decoding JWT:', e)
    }
  }

  return null
}
```

**JWT Decoding:**
- JWT format: `header.payload.signature`
- Split by `.` gets middle part (payload)
- `atob()` decodes Base64
- Parse JSON to get user info

**Example:**
```
Token: eyJhbGc...eyJ1c2VySWQiOjEyM...signature
       └─────┘  └──────────────────────────┘
       header   payload with userId: 123

Decoded userId: 123
```

#### Create Booking
```javascript
async createBooking(bookingData) {
  validatePassengerIdentifiers(bookingData)

  const response = await fetch(`${API_BASE_URL}/bookings`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${getAuthToken()}`
    },
    body: JSON.stringify(bookingData)
  })
  
  if (!response.ok) throw new Error(...)
  
  const created = await response.json()
  addLocalBooking(userId, created)  // Save locally too
  return created
}
```

**Flow:**
1. Validate all passengers (no duplicates)
2. POST to `/bookings` endpoint
3. Backend creates booking record
4. Save to localStorage as backup
5. Return booking data to UI

#### Get User Bookings with Fallback
```javascript
async getUserBookings(userId) {
  const localBookings = getLocalBookings(userId)  // Get backup
  
  try {
    const response = await fetch(`${API_BASE_URL}/bookings/user/${userId}`)
    const data = await response.json()
    return data  // Prefer backend truth
  } catch (error) {
    // Backend down? Use local backup
    if (localBookings.length > 0) {
      return localBookings
    }
    throw error
  }
}
```

**Fallback Strategy:**
- **Best case:** Fetch from backend
- **Backend down:** Use localStorage backup
- **No backup:** Throw error, show "try again" to user

**Why?**
- User can still view bookings even if backend is temporarily down
- Better UX (graceful degradation)

#### Local Storage Helpers
```javascript
function getLocalBookings(userId) {
  const key = `skyline_user_bookings_${userId}`
  const stored = localStorage.getItem(key)
  return stored ? JSON.parse(stored) : []
}

function addLocalBooking(userId, booking) {
  const key = `skyline_user_bookings_${userId}`
  const existing = getLocalBookings(userId)
  const updated = [booking, ...existing]
  localStorage.setItem(key, JSON.stringify(updated))
}
```

**Key format:** `skyline_user_bookings_123` (userId = 123)

**Example:**
```javascript
// User ID 5 books a flight
addLocalBooking(5, { id: 'ABC123', ... })

// Stored as:
localStorage['skyline_user_bookings_5'] = '[{ id: "ABC123", ... }]'

// Later, retrieve:
getLocalBookings(5)  // Returns [{ id: "ABC123", ... }]
```

#### Merge Bookings
```javascript
function mergeBookings(remoteBookings, localBookings) {
  const merged = []
  const seen = new Set()

  // Add remote bookings (prefer these as source of truth)
  remoteBookings.forEach(booking => {
    const key = getBookingKey(booking)
    if (!seen.has(key)) {
      seen.add(key)
      merged.push(booking)
    }
  })

  // Add local bookings not in remote
  localBookings.forEach(booking => {
    const key = getBookingKey(booking)
    if (!seen.has(key)) {
      seen.add(key)
      merged.push(booking)
    }
  })

  // Sort by date (newest first)
  merged.sort((a, b) => {
    const aTime = new Date(a.createdAt).getTime()
    const bTime = new Date(b.createdAt).getTime()
    return bTime - aTime
  })

  return merged
}
```

**Example:**
```
Remote:  Booking A, Booking B
Local:   Booking B, Booking C (offline created)

Merged:  Booking A, Booking B, Booking C (sorted by date)
         
Note: Booking B only appears once (deduped)
```

### WHERE?
Used in pages that manage bookings:
- FlightDetails (create booking)
- Reservations (view/cancel bookings)
- Payment flow (confirm booking)

### WHEN?
```javascript
// Create new booking
const booking = await bookingApi.createBooking({
  flightId: 5,
  passengers: [...],
  seatNumbers: ['E1A', 'E1B']
})

// Get user's bookings
const bookings = await bookingApi.getUserBookings(userId)

// Cancel booking
const cancelled = await bookingApi.cancelBooking(bookingId)
```

---

## 3. **flightData.js** - Flight Data Processing & Normalization

### WHAT?
Handles all flight data operations: fetching, normalizing, caching, seat generation, and merging server/local data.

### WHY?
- **Data Normalization:** Different backends may provide flights in different formats → normalize to consistent schema
- **Seat Generation:** Creates airplane seat layouts dynamically (rows × columns)
- **Fallback Seating:** If no seat data provided, generates reasonable defaults
- **Local Caching:** Stores flights locally for offline access
- **Image Optimization:** Reduces inline image size for localStorage limits

### HOW?

#### Seat Layout Generation
```javascript
export function generateSeatLayout(classType, rows, columnsPerRow, occupiedSeatNumbers = []) {
  const prefix = classType === 'BUSINESS' ? 'B' : 'E'
  const occupiedSet = new Set((occupiedSeatNumbers || []).map(String))
  const seats = []

  for (let row = 1; row <= rows; row++) {
    for (let col = 0; col < columnsPerRow && col < SEAT_COLUMNS.length; col++) {
      const seatNumber = `${prefix}${row}${SEAT_COLUMNS[col]}`
      seats.push({
        seatNumber,
        seatStatus: occupiedSet.has(seatNumber) ? 'OCCUPIED' : 'AVAILABLE',
        row,
        column: SEAT_COLUMNS[col],
        seatType: col === 0 || col === columnsPerRow - 1 ? 'WINDOW' 
                : col === 1 || col === columnsPerRow - 2 ? 'AISLE'
                : 'MIDDLE'
      })
    }
  }
  return seats
}
```

**Seat Layout Example (3 rows, 4 columns, Economy):**
```
Row 1: E1A(WINDOW), E1B(AISLE), E1C(MIDDLE), E1D(WINDOW)
Row 2: E2A(WINDOW), E2B(AISLE), E2C(MIDDLE), E2D(WINDOW)
Row 3: E3A(WINDOW), E3B(AISLE), E3C(MIDDLE), E3D(WINDOW)
```

**Seat Types:**
- **WINDOW:** Seat A or D (window view)
- **AISLE:** Seat B or C (easy access)
- **MIDDLE:** Seat in middle (less desirable)

**Seat Status:**
- **AVAILABLE:** Can be booked
- **OCCUPIED/BOOKED:** Already sold

#### Normalize Flight Data
```javascript
function normalizeFlight(raw) {
  // Extract numeric ID from various possible fields
  const numericId = [raw.id, raw._id, raw.flightId]
    .map(v => String(v).trim())
    .find(v => /^\d+$/.test(v))
  const id = numericId ? Number(numericId) : `flight-${Date.now()}`

  // Clean flight number (trim spaces)
  const cleanFlightNumber = typeof raw.flightNumber === 'string' 
    ? raw.flightNumber.trim() 
    : raw.flightNumber

  // Extract prices
  const baseFare = Number(raw.baseFare ?? raw.price ?? 0)
  const taxes = Number(raw.taxes ?? 0)

  // Normalize seat classes
  let seatClasses = raw.seatClasses
    ? raw.seatClasses.map(sc => ({
        ...sc,
        classType: sc.classType,  // 'BUSINESS' or 'ECONOMY'
        totalSeats: Number(sc.totalSeats || sc.rows * sc.columnsPerRow),
        pricePerSeat: Number(sc.pricePerSeat || 0),
        seats: sc.seats || []  // Array of seat objects
      }))
    : []

  // If no seatClasses provided, generate fallback
  if (seatClasses.length === 0) {
    seatClasses = buildFallbackSeatClasses(raw.totalSeats, baseFare, taxes)
  }

  return {
    ...raw,
    id,
    flightNumber: cleanFlightNumber,
    baseFare,
    taxes,
    seatClasses,
    totalSeats: seatClasses.reduce((sum, sc) => sum + sc.totalSeats, 0)
  }
}
```

**Why normalize?**
Backend might provide:
```javascript
// Format 1
{ id: 123, flightNo: "SL001", baseFare: 5000 }

// Format 2
{ _id: "123", flight_number: "SL001", price: 5000 }

// Format 3
{ flightId: "123", flightNumber: "SL001", fare: 5000 }
```

**After normalization, all become:**
```javascript
{
  id: 123,
  flightNumber: "SL001",
  baseFare: 5000,
  seatClasses: [...]
}
```

#### Build Fallback Seat Classes
```javascript
function buildFallbackSeatClasses(totalSeats, baseFare, taxes, businessMultiplier) {
  // Calculate split: ~25% Business, ~75% Economy
  const businessCount = Math.min(Math.round(totalSeats * 0.25), totalSeats - 1)
  const economyCount = totalSeats - businessCount

  // Business: 2 seats per row (smaller)
  // Economy: 6 seats per row (larger)
  const businessRows = Math.ceil(businessCount / 2)
  const economyRows = Math.ceil(economyCount / 6)

  const economyPrice = baseFare + taxes
  const businessPrice = (baseFare * businessMultiplier) + taxes

  return [
    {
      classType: 'BUSINESS',
      className: 'Business',
      totalSeats: businessCount,
      pricePerSeat: businessPrice,
      seats: generateSeatLayout('BUSINESS', businessRows, 2)
    },
    {
      classType: 'ECONOMY',
      className: 'Economy',
      totalSeats: economyCount,
      pricePerSeat: economyPrice,
      seats: generateSeatLayout('ECONOMY', economyRows, 6)
    }
  ]
}
```

**Example:** 100 total seats
- Business: 25 seats at ₹7500 (4 rows × 2 cols)
- Economy: 75 seats at ₹5000 (13 rows × 6 cols)

#### Fetch Flights from Multiple URLs
```javascript
async function requestFlightApi(path = '', options = {}) {
  let lastError = null

  // Try multiple API URLs
  for (const baseUrl of FLIGHTS_API_URLS) {
    try {
      const controller = new AbortController()
      const timeoutId = setTimeout(() => controller.abort(), 10000)

      const response = await fetch(`${baseUrl}${path}`, {
        signal: controller.signal,
        ...options
      })
      
      clearTimeout(timeoutId)
      
      if (response.ok) return response
      lastError = new Error(`HTTP ${response.status}`)
    } catch (error) {
      lastError = error
    }
  }

  throw lastError || new Error('Flight API unavailable')
}
```

**Resilience Pattern:**
```
Try URL 1 → Failed
Try URL 2 → Failed
Try URL 3 → Success! Return response

If all fail → Throw last error
```

#### Merge Server & Local Flights
```javascript
function mergeFlights(serverFlights, localFlights) {
  const map = new Map()

  // Add server flights first (source of truth)
  serverFlights.forEach(flight => {
    map.set(flight.id, flight)
  })

  // Add local flights if not already present
  localFlights.forEach(flight => {
    if (!map.has(flight.id)) {
      map.set(flight.id, flight)
    }
  })

  return Array.from(map.values())
}
```

**Example:**
```
Server:  Flight 1, Flight 2
Local:   Flight 2 (outdated), Flight 3 (offline created)

Result:  Flight 1 (server), Flight 2 (server wins), Flight 3 (local)
```

#### Sanitize Images for Storage
```javascript
function sanitizeFlightImage(flightImage, maxLength) {
  if (!flightImage.startsWith('data:image/')) return flightImage
  if (flightImage.length <= maxLength) return flightImage
  return ''  // Too large, discard
}
```

**Why?**
- Inline images (data URIs) can be very large
- localStorage has ~5MB limit per domain
- Images > 400KB not cached to preserve space
- Network images (URLs) cached normally

#### Fetch Single Flight
```javascript
export async function fetchFlight(flightId) {
  const requestedId = String(flightId)

  try {
    // Try exact ID fetch
    const response = await requestFlightApi(`/${flightId}`)
    return normalizeFlight(await response.json())
  } catch {
    // Fall back to fetch all flights and search
    const allFlights = await fetchFlights()
    const found = allFlights.find(f => f.id === requestedId)
    
    if (found) return found
    throw new Error('Flight not found')
  }
}
```

**Smart Fallback:**
- Try direct API first (fast)
- If fails, fetch all lights and search locally
- User always gets result if flight exists

#### Show on Home Page Filter
```javascript
export function shouldShowOnHome(flight) {
  const departure = new Date(flight.departureTime)
  const now = new Date()
  
  // Check if same day as today
  const isSameDay = departure.toDateString() === now.toDateString()
  
  if (!isSameDay) return true  // Show if different day
  
  // For today's flights, hide if < 2 hours until departure
  const cutoff = new Date(departure.getTime() - 2 * 60 * 60 * 1000)
  return now < cutoff
}
```

**Logic:**
- Show flights for future dates (tomorrow, next week)
- Hide today's flights if departure within 2 hours (too late to book)
- Show today's flights if still > 2 hours away

### WHERE?
Used in pages that display flight data:
- Home page (featured flights)
- SearchFlights page (all available flights)
- FlightDetails page (single flight)
- Admin pages (manage flights)

### WHEN?
```javascript
// Fetch all flights
const flights = await fetchFlights()

// Fetch specific flight
const flight = await fetchFlight(5)

// Create new flight (admin)
const created = await createFlight({
  flightNumber: 'SL-001',
  sourceAirport: 'BOM',
  baseFare: 5000
})

// Delete flight
await deleteFlight(5)

// Generate seat layout
const seats = generateSeatLayout('ECONOMY', 10, 6)
```

---

## How These Files Work Together

```
Component (FlightDetails.jsx)
  ↓
  Calls: flightApi.getFlight(5)
         (from apiService.js)
  ↓
  Internally calls: fetchFlight(5)
                    (from flightData.js)
  ↓
  flightData normalizes raw data:
    - Generates seats if missing
    - Merges with local cache
    - Optimizes images
  ↓
  Returns normalized flight to component
  ↓
Component displays flight data
  ↓
User selects seats → click Book
  ↓
Component calls: bookingApi.createBooking(bookingData)
                 (from bookingApi.js)
  ↓
bookingApi:
  - Validates no duplicate passengers
  - Generates booking reference (SKY-260513-ABC)
  - Gets current user ID from JWT token
  ↓
bookingApi calls: apiRequest('/v1/bookings', {...})
                  (from apiService.js)
  ↓
apiService:
  - Adds JWT token to headers
  - Sends to API gateway
  - Handles errors
  - Returns booking confirmation
  ↓
bookingApi saves to localStorage as backup
  ↓
Returns booking to component
  ↓
Component shows confirmation page
```

---

## Environment Variables Configuration

### In `.env` file:
```
VITE_API_GATEWAY_URL=/api
VITE_AUTH_SERVICE_WALLET_URL=http://localhost:8086/api
VITE_FLIGHTS_API_URL=/api/v1/flights
```

### How they're used:

**apiService.js:**
```javascript
const API_GATEWAY_URL = import.meta.env.VITE_API_GATEWAY_URL || '/api'
```
- Development: Uses `/api` proxy
- Production: Uses actual gateway URL

**bookingApi.js:**
```javascript
const API_BASE_URL = import.meta.env.VITE_API_GATEWAY_BASE_URL || '/api/v1'
```
- Direct access to booking endpoints

**flightData.js:**
```javascript
const FLIGHTS_API_URLS = [
  '/api/v1/flights',
  ...(import.meta.env.VITE_FLIGHTS_API_URL ? [import.meta.env.VITE_FLIGHTS_API_URL] : [])
]
```
- Provides fallback URLs for resilience




