# Design Guidelines: Car Wash El Profe CRM

## Design Approach

**Selected Approach:** Design System with SaaS Product References

**References:** Linear (clean productivity UI), Notion (information organization), modern dashboard patterns

**Justification:** This is a utility-focused, data-intensive CRM requiring excellent usability, quick information scanning, and efficient workflows for administrators and operational staff. The design prioritizes clarity, speed, and professional polish over visual experimentation.

---

## Core Design Elements

### A. Color Palette

**Primary Colors:**
- Primary Brand: `205 85% 50%` - Professional blue reflecting trust and cleanliness
- Primary Hover: `205 85% 45%`
- Secondary: `200 20% 25%` - Deep slate for sidebar and headers

**Dark Mode:**
- Background: `220 15% 10%` - Deep charcoal
- Surface: `220 15% 15%` - Elevated panels
- Border: `220 10% 25%` - Subtle borders
- Text Primary: `0 0% 95%`
- Text Secondary: `0 0% 70%`

**Light Mode:**
- Background: `0 0% 98%`
- Surface: `0 0% 100%`
- Border: `220 15% 90%`
- Text Primary: `220 20% 15%`
- Text Secondary: `220 15% 45%`

**Accent Colors:**
- Success (completed services): `145 65% 45%`
- Warning (pending/low stock): `35 90% 55%`
- Danger (overdue/critical): `0 75% 55%`
- Info (notifications): `205 85% 55%`

**Status Colors:**
- Pending: `35 90% 55%`
- Confirmed: `205 85% 50%`
- In Progress: `265 75% 60%`
- Completed: `145 65% 45%`
- Cancelled: `0 0% 50%`

### B. Typography

**Font Families:**
- Primary: Inter (via Google Fonts) - UI, body text, data tables
- Headings: Inter SemiBold/Bold
- Monospace: JetBrains Mono - invoice numbers, IDs, technical data

**Type Scale:**
- Hero/Dashboard Title: `text-3xl font-bold` (30px)
- Section Headers: `text-xl font-semibold` (20px)
- Card Titles: `text-lg font-semibold` (18px)
- Body/Table: `text-sm` (14px)
- Labels/Meta: `text-xs font-medium` (12px)
- Data Points: `text-2xl font-bold` (24px) for metrics

### C. Layout System

**Spacing Primitives:** Tailwind units of 2, 4, 6, 8, 12, 16
- Tight spacing (cards, forms): p-4, gap-2
- Standard spacing (sections): p-6, gap-4
- Generous spacing (page layout): p-8, gap-6
- Large spacing (dashboard grid): gap-8

**Grid System:**
- Dashboard: 3-column grid on desktop (grid-cols-3), 1-column mobile
- Data tables: Full-width with horizontal scroll on mobile
- Forms: 2-column grid (grid-cols-2) for efficiency, single column mobile
- Sidebar: Fixed 256px width (w-64) on desktop, collapsible on tablet/mobile

### D. Component Library

**Navigation:**
- Fixed left sidebar (256px) with collapsible icon menu
- Top header bar with user profile, notifications, search
- Breadcrumb navigation for deep hierarchies
- Tab navigation within modules (Clientes, Reservas, Inventario, etc.)

**Data Display:**
- Modern data tables with sorting, filtering, pagination
- Metric cards with large numbers, trend indicators (↑↓), sparklines
- Status badges with rounded corners, appropriate colors
- Timeline view for service history
- Calendar component for booking management

**Forms:**
- Floating labels for inputs
- Multi-step forms for new client/vehicle registration
- Inline validation with immediate feedback
- Grouped form sections with clear visual separation
- Date/time pickers for appointments
- Dropdown selects for vehicle types, services

**Cards:**
- Elevated cards (shadow-sm) on light mode
- Bordered cards with subtle shadow on dark mode
- Customer profile cards with avatar, key metrics
- Service cards showing type, duration, price by vehicle category
- Inventory item cards with stock levels, images

**Modals & Overlays:**
- Confirmation dialogs for critical actions
- Detail drawers sliding from right (384px width)
- Full-screen modal for invoice generation
- Toast notifications for success/error states (top-right position)

**Buttons:**
- Primary: Filled with brand color
- Secondary: Outline style
- Danger: Red filled for deletions
- Icon buttons: Ghost style in toolbars
- Sizes: sm (forms), md (standard), lg (CTAs)

**Dashboard Components:**
- Revenue chart (line/area chart)
- Service distribution (donut chart)
- Recent bookings list
- Top customers table
- Low stock alerts panel
- Quick action buttons (Nueva Reserva, Nuevo Cliente)

### E. Animations

**Minimal, Purposeful Motion:**
- Page transitions: Fade in (150ms)
- Modal entry: Scale from 95% to 100% (200ms)
- Dropdown menus: Slide down 10px (150ms)
- Data loading: Skeleton screens (no spinners)
- Hover states: Subtle brightness change (100ms)
- **No decorative animations**

---

## Special Considerations

**Multi-Language:** All UI text in Spanish, consistent with business locale

**Vehicle Type Differentiation:** Visual indicators (icons, colors) for Auto, Camioneta, SUV in tables and cards

**Service Tiers:** Clear visual hierarchy distinguishing Básico, Premium, Detailing services

**Payment Integration:** Prominent CTAs for Yape/Plin with recognizable brand colors when available

**Membership Badges:** Visual indicators for active memberships on client profiles

**Stock Alerts:** Color-coded inventory levels with threshold-based warnings

**Responsive Behavior:**
- Desktop (1280px+): Full sidebar, 3-column dashboards
- Tablet (768px-1279px): Collapsible sidebar, 2-column grids
- Mobile (<768px): Bottom navigation, single column, card-based layout

**Performance:** Lazy load tables with virtual scrolling for 100+ records, optimistic UI updates for instant feedback

---

## Images

**No hero images required** - This is an internal business tool, not marketing

**Necessary Images:**
- Customer avatars: Placeholder initials or uploaded photos
- Vehicle photos: Optional uploads in customer profiles
- Product images: Inventory items (waxes, cleaners, accessories)
- Logo: Car Wash El Profe branding in top-left corner of sidebar

All images should be optimized, with fallback states for missing uploads.