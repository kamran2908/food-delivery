# 🍕 Food Del - Modern Food Delivery Web Application

A full-featured, responsive, and interactive **Food Delivery Web Application** built with **React**, **Vite**, and **React Router**. 

This application provides users with an intuitive online food ordering experience, complete with menu categorization, dynamic cart management, user authentication UI, and a streamlined checkout flow.

---

## ✨ Features

- 🍲 **Interactive Food Menu**: Browse dishes organized by delicious categories (Salad, Rolls, Deserts, Sandwich, Cake, Pure Veg, Pasta, Noodles).
- 🛒 **Dynamic Shopping Cart**: Real-time quantity adjustment, item removal, subtotal computation, and promo code support.
- 🔐 **User Authentication Modal**: Clean login and registration popups for user sign-in.
- 📦 **Order Checkout & Tracking**: Smooth checkout process with delivery details form and order summary.
- 📱 **Fully Responsive Design**: Optimized layout across mobile, tablet, and desktop screens.
- 🚀 **Fast Performance**: Powered by Vite for quick page loads and seamless updates.

---

## 🛠️ Tech Stack

- **Frontend**: [React 18](https://react.dev/)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Routing**: [React Router DOM v6](https://reactrouter.com/)
- **State Management**: React Context API
- **Styling**: Modern CSS3 / Flexbox & Grid

---

## 📂 Project Structure

```text
food-del/
├── public/              # Static assets
├── src/
│   ├── assets/          # Images, icons, and static data
│   ├── components/      # Reusable UI components
│   │   ├── AppDownload  # Mobile app promotion section
│   │   ├── ExploreMenu  # Category filtering menu
│   │   ├── FoodDisplay  # Food item grid list
│   │   ├── FoodItem     # Individual food item card with counter
│   │   ├── Footer       # Footer navigation & contact info
│   │   ├── Header       # Hero section with banner
│   │   ├── LoginPopup   # Auth modal (Login / Sign up)
│   │   └── Navbar       # Header navigation bar & cart badge
│   ├── Context/         # Global React Context (StoreContext)
│   ├── pages/           # Application pages
│   │   ├── Cart         # Shopping cart page
│   │   ├── Home         # Main homepage
│   │   ├── MyOrders     # Order history page
│   │   └── PlaceOrder   # Checkout form page
│   ├── App.jsx          # Main application component & routes
│   └── main.jsx         # App entry point
├── package.json         # Dependencies & scripts
└── vite.config.js       # Vite configuration
```

---

## 🚀 Getting Started

Follow these steps to set up and run the project locally on your machine.

### Prerequisites

Ensure you have **Node.js** (v16.0 or higher) installed:
```bash
node -v
```

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/food-del.git
   cd food-del
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```

4. **Open in Browser:**
   Navigate to `http://localhost:5173` (or the URL shown in your terminal).

---

## 📜 Available Scripts

In the project directory, you can run:

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the development server at `http://localhost:5173` |
| `npm run build` | Builds the app for production in the `dist` folder |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Runs ESLint to check for code quality and errors |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
