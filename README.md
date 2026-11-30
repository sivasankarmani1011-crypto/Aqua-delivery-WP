# Aqua Delivery

**Aqua Delivery** is a self-contained, single-file HTML5 web application for **24/7 water can ordering, subscription management, hospitality hydration, and live delivery tracking**.

---

## Key Features

- **3D Scallop Seashell Opening Reveal:** Launches with an animated iridescent scallop seashell and glowing pearl reveal as the main storefront emerges. Replayable anytime via the **Replay Shell** button.
- **3D Spinning Earth-in-Water-Droplet Logo:** Displays a crystal-clear 3D-animated water droplet enclosing a natural-color Planet Earth across the Hero section and the Sign In / Create Account portal.
- **3D Glowing Water-Droplet Cursor & Spill Physics (Desktop):** Replaces the default pointer on fine-pointer desktop devices with a glowing deep-aqua water droplet that emits gravity-driven falling droplets when moved (automatically disabled on touchscreens).
- **Liquid Hover & Water-Ripple Interactions:** Buttons and option tabs feature a left-to-right liquid water-fill hover effect paired with expanding water-ripple click bursts.
- **Polygonal Media Framing & Scroll-Synced Waves:** Product and gallery visuals are framed in hexagons, pentagons, octagons, and diamonds, separated by scroll-reactive SVG wave dividers and rising 3D-shaded background bubbles.
- **7 Interactive Categories & Drill-Down Sub-Sections:**
  1. **Water Cans & Packs** (20L Mineral Cans, 10L & 5L Packs, Alkaline & Copper, Dispensers & Pumps)
  2. **Hospitality Excellence** (Hotels & Resorts, Fine Dining & Cafes, Spa & Wellness)
  3. **24/7 & Subscriptions** (24/7 Round-the-Clock Express, Daily / Weekly Plans, Corporate & Events)
  4. **Live Delivery Tracking** (Live Route & Timeline, Driver & Fleet Details, Empty-Can Return Counter)
  5. **Purification & Lab** (7-Stage RO+UV+UF, Lab Reports & TDS, BPA-Free Sanitization)
  6. **Corporate & Events** (Office Rack Plans, Banquets & Weddings)
  7. **24/7 Support & Zones** (PIN-Code Coverage Checker, Empty Can Policy, 24/7 Support)
- **Split Sign In & Create Account Pages + Account Dashboard:** Separate **Sign In** (with Password/OTP toggle and Instant Demo Login) and **Create Account** views, transitioning into a member dashboard with empty-can deposit tracking, wallet balance, subscription controls, saved addresses, and one-click order history reorder.
- **Smart Cart Drawer with 24-Hour Delivery Slots:** Slide-over cart with quantity controls, empty-can return deposit discount toggle, 24-hour delivery window selector (Morning through Midnight Express), and instant checkout routed directly into the Live Delivery Tracker.
- **Mobile-First Navigation & Zero-Lag Performance:** Persistent mobile bottom navigation bar (`Home`, `Menu`, `Track`, `Cart`, `Sign In`) with a quick-jump category drawer, pre-rendered canvas sprite blitting, `requestAnimationFrame`-synced scroll waves, and reduced-motion support.

---

## Tech Stack

- **Structure & Styling:** Semantic HTML5, CSS3 (`clip-path`, 3D transforms, glassmorphism), and Tailwind CSS (`3.4.17` via CDN)
- **Icons & Typography:** Lucide Icons (`0.460.0` via CDN) and Google Fonts (`Outfit` & `Inter`)
- **Interactivity & Physics:** Vanilla ES6+ JavaScript with HTML5 `<canvas>` pre-rendered sprite rendering and `IntersectionObserver`

---

## How to Run

1. Download or save **`aqua-delivery.html`**.
2. Double-click **`aqua-delivery.html`** (or open it in any modern desktop or mobile browser such as Chrome, Safari, Edge, or Firefox)—no build tools, server, or installation required.
3. **Quick Testing Tips:**
   - Move your cursor across the screen on desktop to see the 3D water-droplet spill trail.
   - Add any water can to the cart and click **Place 24/7 Express Order & Track** to jump straight into the live milestone tracker.
   - Open **Sign In** and click **Instant Demo Login** (or switch to **Create Account Page**) to explore the member dashboard.
