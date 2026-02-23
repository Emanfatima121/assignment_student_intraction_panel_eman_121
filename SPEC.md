# Student Interaction Panel - Specification

## Project Overview
- **Project Name**: Student Interaction Panel
- **Type**: Single-page React Web Application
- **Core Functionality**: Interactive React demo showcasing useState and useEffect hooks with multiple user interaction features
- **Target Users**: Students learning React fundamentals

## UI/UX Specification

### Layout Structure
- Single page layout with centered content
- Card-based sections for each feature
- Maximum width: 720px, centered
- Vertical stack layout with spacing between sections

### Visual Design

#### Color Palette
**Light Theme:**
- Background: Linear gradient from #f8fafc to #e2e8f0
- Card Background: rgba(255, 255, 255, 0.95) with blur
- Primary Text: #1e293b
- Secondary Text: #64748b
- Accent: #6366f1 (indigo)
- Accent Hover: #4f46e5
- Success: #10b981
- Danger: #ef4444

**Dark Theme:**
- Background: Linear gradient from #0f172a to #1e293b
- Card Background: rgba(30, 41, 59, 0.8) with blur
- Primary Text: #f1f5f9
- Secondary Text: #94a3b8
- Accent: #818cf8 (lighter indigo)
- Accent Hover: #6366f1

#### Typography
- Font Family: Inter, 'Segoe UI', sans-serif
- Heading (h1): 36px, font-weight 700
- Section Titles: 18px, font-weight 600
- Body Text: 16px, font-weight 400
- Button Text: 14px, font-weight 600

#### Spacing System
- Card Padding: 24px
- Section Gap: 24px
- Element Gap: 12px
- Border Radius: 16px

#### Visual Effects
- Card Shadow: 0 10px 40px rgba(0, 0, 0, 0.1)
- Glassmorphism: backdrop-filter blur(10px)
- Button transitions: 0.2s ease for background and transform
- Button hover: translateY(-2px) and enhanced shadow
- Pulse animation on status indicator

### Components

#### 1. Login Status Section
- Numbered header (1)
- Animated status dot (green/red) with pulse
- Status text showing "Logged In" or "Logged Out"
- Login/Logout button (red gradient when logged in)
- Button toggles state

#### 2. Click Counter Section
- Numbered header (2)
- Label "Total Clicks"
- Large gradient counter display (64px)
- "Click Me" button to increment
- Smooth counter update

#### 3. Theme Switcher Section
- Numbered header (3)
- Theme icon (☀️/🌙)
- Current theme display
- Toggle button: "Switch to Dark" / "Switch to Light"
- Background color transitions smoothly

#### 4. Component Load Message
- Numbered header (4)
- Visual badge showing "✓ Component mounted"
- Console hint text

#### 5. Feedback Input Section
- Numbered header (5)
- Text input with placeholder "Type your feedback here..."
- Live display of entered text below input
- Label: "Your Feedback:"

## Functionality Specification

### Core Features
1. **useState for Login**: `isLoggedIn` boolean state
2. **useState for Counter**: `clickCount` number state
3. **useState for Theme**: `isDarkTheme` boolean state
4. **useEffect**: Console log on mount (empty dependency array)
5. **useState for Feedback**: `feedback` string state with onChange handler

### User Interactions
- Click login button → toggle isLoggedIn
- Click "Click Me" → increment clickCount by 1
- Click theme toggle → toggle isDarkTheme
- Type in feedback input → update feedback state in real-time

### Edge Cases
- Counter starts at 0
- Feedback starts empty
- Default theme is light
- Default login state is logged out

## Acceptance Criteria
1. ✅ Page loads with "User Logged Out" displayed
2. ✅ Clicking login button toggles between "Logged In" and "Logged Out"
3. ✅ Clicking "Click Me" increments counter by 1 each time
4. ✅ Theme switcher changes background color smoothly
5. ✅ "Component Loaded" appears in browser console on first render
6. ✅ Typing in feedback field shows live text preview
7. ✅ All state managed using useState hook
8. ✅ useEffect runs only once on mount

## How to Run
Simply open `index.html` in any web browser - no server or build step required!
