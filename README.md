# 🍕 Fast React Pizza

[![React](https://img.shields.io/badge/Frontend-React-blue)](https://reactjs.org/)  
[![Vite](https://img.shields.io/badge/Vite-Build%20Tool-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)  
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-Styling-38B2AC?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

**Fast React Pizza** is a fast & minimal pizza ordering frontend app built with React + Vite + Tailwind. It’s made to demonstrate clean UI, responsive design, and modern frontend tooling with efficient performance.

---

## 🎯 Key Features

- Responsive user interface, optimized for mobile & desktop  
- Pizza menu display (images, names, prices)  
- Fast loading via Vite + optimized bundling  
- Clean, modern styling with Tailwind CSS  
- ESLint & Prettier setup to enforce code quality & consistency  
- Build configuration for production ready output  

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend Framework | React.js |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| Code quality tools | ESLint, Prettier |
| Configs / util | PostCSS, etc. |

---

## 📂 Project Structure

```bash
├── .gitignore
├── README.md
├── eslint.config.js
├── index.html
├── package-lock.json
├── package.json
├── postcss.config.js
├── prettier.config.cjs
├── public
    └── vite.svg
├── src
    ├── App.jsx
    ├── features
    │   ├── cart
    │   │   ├── Cart.jsx
    │   │   ├── CartItem.jsx
    │   │   ├── CartOverview.jsx
    │   │   ├── DeleteItem.jsx
    │   │   ├── EmptyCart.jsx
    │   │   ├── UpdateItemQuantity.jsx
    │   │   └── cartSlice.js
    │   ├── menu
    │   │   ├── Menu.jsx
    │   │   └── MenuItem.jsx
    │   ├── order
    │   │   ├── CreateOrder.jsx
    │   │   ├── Order.jsx
    │   │   ├── OrderItem.jsx
    │   │   ├── SearchOrder.jsx
    │   │   └── UpdateOrder.jsx
    │   └── user
    │   │   ├── CreateUser.jsx
    │   │   ├── Username.jsx
    │   │   └── userSlice.js
    ├── index.css
    ├── main.jsx
    ├── services
    │   ├── apiGeocoding.js
    │   └── apiRestaurant.js
    ├── store.js
    ├── ui
    │   ├── AppLayout.jsx
    │   ├── Button.jsx
    │   ├── Error.jsx
    │   ├── Header.jsx
    │   ├── Home.jsx
    │   ├── LinkButton.jsx
    │   └── Loader.jsx
    └── utils
    │   └── helpers.js
├── tailwind.config.js
└── vite.config.js

```



---

## 🚀 Setup & Usage

To get a local copy up and running:

1. Clone the repository  
   ```bash
   git clone https://github.com/sandeepchandeliya/fast-react-pizza.git
   cd fast-react-pizza
   ```

2. Install dependencies
    ```bash
    npm install
    ```

3. Start development server
  ```bash
    npm run dev
  ```


    
  
