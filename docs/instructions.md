🤖 Copilot Instructions – Cooksy (React.js)
📌 Project Context

Cooksy is a recipe discovery platform built with React.js, styled with simple CSS (or Tailwind if needed), and powered by TheMealDB API.
It should stay minimal, readable, and beginner-friendly, with focus on functionality first and clean reusable components.

🛠️ General Rules

Use React functional components + hooks (useState, useEffect).

Keep code simple and minimal (no over-engineering, no unnecessary abstractions).

Use vanilla CSS modules or a single style.css. Optionally Tailwind if needed for faster styling.

Stick to small, reusable components (e.g., Navbar, RecipeCard, RecipeModal).

No external state managers (Redux/Zustand). Use React Context only if absolutely needed.

Use async/await for API calls, handle loading & error states.

Keep file structure flat and predictable (no deep nesting).

Follow responsive design with simple CSS grid & flexbox.

📂 File & Folder Structure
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
    style.css

🔑 Component Guidelines
1. Navbar.jsx

Frosted glass pill design (CSS backdrop-filter).

Links: Home | Categories | Favorites | About.

Search icon (🔍) → toggles SearchOverlay.

Highlight active route with simple CSS class.

2. SearchOverlay.jsx

Appears over Home Page.

Input field for typing queries.

On input → fetch recipes with searchMeals(query).

Results displayed in responsive grid using RecipeCard.

3. RecipeCard.jsx

Props: idMeal, strMeal, strMealThumb.

Actions: ⭐ Favorite (toggle LocalStorage) + 🔍 View Details.

On click → opens RecipeModal.

4. RecipeModal.jsx

Fetch detailed recipe info from API (lookupMealById).

Display:

Title + Image.

Ingredients (list).

Instructions.

YouTube video if available.

Close button (esc key or ×).

5. Favorites Page

Reads recipes from LocalStorage.

Display grid with RecipeCard.

Allow removal from favorites.

6. About Page

Section 1: About Cooksy.

Section 2: Contact (simple form → mailto: link).

⚙️ Utilities
utils/api.js

Base URL: https://www.themealdb.com/api/json/v1/1/.

Export helper functions:

export async function getRandomMeals(count = 3) {}
export async function searchMeals(query) {}
export async function getCategories() {}
export async function getMealsByCategory(category) {}
export async function lookupMealById(id) {}

utils/favorites.js

Use localStorage with JSON.

export function getFavorites() {}
export function addFavorite(meal) {}
export function removeFavorite(id) {}
export function isFavorite(id) {}

🚦 Best Practices

Code style → readable variable names, no unnecessary comments, use JSX cleanly.

Error handling → show fallback messages like "No recipes found" or "Something went wrong".

Performance → use dependency arrays in useEffect, avoid redundant API calls.

Accessibility → alt text for images, keyboard-friendly modals.

Animations → use CSS transitions (opacity, transform) for modals & hover effects.

🖥️ Example Copilot Prompts

For Navbar

“Generate a frosted glass navbar with links (Home, Categories, Favorites, About) and a search icon that toggles a search overlay.”

For API Utility

“Write a helper function in api.js to fetch 3 random meals from TheMealDB API using async/await.”

For RecipeModal

“Create a modal component in React that displays recipe details (title, image, ingredients, instructions, YouTube video).”

For Favorites

“Write a LocalStorage manager with add, remove, and get functions for recipes by id.”