📄 PRD – Cooksy (React.js Version, Updated)

Project Name: Cooksy 🍳
Author: Itesh
Tech Stack: React.js , CSS, TheMealDB API, LocalStorage

1. 🎯 Project Overview

Cooksy is a recipe discovery platform built with React.
Users can:

Explore random daily recipes

Search meals dynamically via navbar overlay

Filter recipes by category/area

Save recipes to favorites (LocalStorage)

Learn about the project + contact author

Design: Gradient + Modern, clean, responsive, with smooth animations.

2. 🗂️ Pages (React Routes)
1️⃣ Home Page (/)

Navbar (shared)

Pill-shaped, frosted glass, fixed top.

Links: Home | Categories | Favorites | About

Search icon → triggers full-page overlay search modal.

Hero Section

catchy tagline, central CTA button (“Discover Recipes”).

Today’s Recipes Section

Fetch 3–6 random recipes.

Different set every reload.

Recipe cards → open RecipeModal (details).

Footer

Credits.

2️⃣ Categories Page (/categories)

Category Grid

Fetch categories .

Display cards (Seafood, Dessert, etc.).

On category click

Fetch recipes CategoryName.

Show recipe cards.

Recipe cards → open RecipeModal.

3️⃣ Favorites Page (/favorites)

Heading: “Your Saved Recipes ❤️”.

Recipes Grid: pulled from LocalStorage.

Features:

Add/remove recipes from favorites.

Persist across reloads.

Cards + modal same as Home/Categories.

4️⃣ About Page (/about)


About Section

Purpose of Cooksy, tech stack.

Contact Section (at bottom)

Simple form: link to contact us .


3. 🔑 Core Components

Navbar

Frosted glass pill design.

Active link highlighted.

Search icon → toggles overlay search.

SearchOverlay

Appears over Home page when search icon clicked.

Search bar + results grid.

RecipeCard

Image, title, action buttons (favorite/view).

RecipeModal

Detailed recipe info:

Image, ingredients, instructions, YouTube video.

FavoritesManager

Utility for LocalStorage.

Footer

Credits

4. ⚙️ Core Functionalities

✅ Fetch random recipes (Home).
✅ Dynamic Search overlay (global via navbar).
✅ Fetch categories & filter recipes (Categories).
✅ Favorites saved in LocalStorage.
✅ Recipe details modal (all pages).
✅ Responsive grid layouts.
✅ Smooth animations (modals, hover glow, fade-in).

5. 🌟 Stretch Functionalities


Share Recipe (copy link).

6. 🎨 Design Guidelines

Background: Modern-visible food aligend).

Navbar: frosted glass pill, blur effect, fixed top.

Buttons: modern simple elegent.


Responsive grid:

3 cols desktop, 2 tablet, 1 mobile.

7. 🛠️ Project Setup & Deliverables
File/Folder Structure
/cooksy
  /src
    /components
      Navbar.jsx
      Footer.jsx
      RecipeCard.jsx
      RecipeModal.jsx
      SearchOverlay.jsx
    /pages
      Home.jsx
      Categories.jsx
      Favorites.jsx
      About.jsx
    /utils
      api.js
      favorites.js
    App.jsx
    index.jsx
    style.css (or Tailwind)

Deliverables

React app with routes: Home, Categories, Favorites, About.

Navbar search overlay (instead of Search page).

Shared UI components.

API integration with TheMealDB.

Favorites persistence with LocalStorage.

Responsive + animated design.
