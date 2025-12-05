# Property Mini-Listings

A small Vue.js single-page application for **Homes & Beyond**, a Cape Town real-estate startup.  
This app displays property listings dynamically and allows users to **search, sort, filter by price, and bookmark properties**.

---

##  Features

- Dynamic property cards with **image, title, location, type, price, and availability**
- **Search bar**: filter properties by title or location
- **Sort toggle**: price low → high or high → low
- **Price range filter**
- **Bookmarks**: mark favourite properties (persisted in `localStorage`)
- **Not Available** ribbon on unavailable properties
- **Responsive grid layout** for desktop and mobile
- Contact agent button (simulated with alert)
- Smooth card transitions on filtering/sorting

---

##  Screenshot

![App Screenshot](screenshot.png)

---

##  Technical Details

- **Framework**: Vue 3 (Vite)
- **Components**: HeaderBar, PropertyCard
- **State Management**: Local component state (`data`, `computed`, `props`)
- **Interactivity**: `v-model`, `v-for`, `v-if`, event handling, computed properties
- **Persistence**: `localStorage` for bookmarks
- **Styling**: CSS, responsive grid layout

---

##  Installation & Run

1. **Clone the repository**:

```bash
git clone https://github.com/Mafaku05/property-mini-listings.git
cd property-mini-listings
