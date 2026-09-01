# Edusity — Modern University & Educational Web Platform

[![React](https://img.shields.io/badge/React-18.2-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7.1-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![React Scroll](https://img.shields.io/badge/React_Scroll-1.9-FF69B4?style=flat-square)](https://www.npmjs.com/package/react-scroll)
[![Web3Forms](https://img.shields.io/badge/API-Web3Forms-00D4B2?style=flat-square)](https://web3forms.com/)

A modern, responsive, and interactive educational institution website built using **React 18** and **Vite**. Edusity offers an engaging user experience with smooth section scrolling, custom-built slider carousels, a modal video player, and a serverless contact form integrated with **Web3Forms API**.

---

## ✨ Features & Highlights

- **Hero & Navigation**:
  - Sticky glassmorphic navigation bar with scroll-depth detection (`scrollY > 50`).
  - Mobile-responsive slide-out drawer menu.
  - Smooth in-page navigation powered by `react-scroll` with custom offsets for fixed headers.
- **Academic Program Offerings**:
  - Interactive program cards (Graduation Degree, Master's Degree, Post Graduation) with CSS hover overlay animations.
- **Interactive About Section & Video Modal**:
  - Custom full-screen modal video player with backdrop click-to-dismiss functionality.
- **Campus Life Gallery**:
  - Curated campus photography grid optimized for all screen viewports.
- **Student Testimonials Carousel**:
  - Interactive multi-card review slider built with custom React `useRef` transform animations.
- **Functional Contact Section**:
  - Asynchronous form submission connected to **Web3Forms API** for direct inbox notifications without requiring a custom backend.
- **Mobile-First & Fully Responsive**:
  - Tailored CSS media queries providing fluid layouts across mobile, tablet, and desktop screens.

---

## 🛠️ Tech Stack

| Domain | Technologies / Libraries |
| :--- | :--- |
| **Framework & Core** | React 18.2 (Hooks, Context, Refs), React DOM |
| **Build Tool & Bundler** | Vite 7.1 |
| **Navigation / Smooth Scroll** | `react-scroll` |
| **Typography & Styling** | Custom Modular CSS (`Outfit` Google Font) |
| **Contact Form Handler** | Web3Forms API |
| **Linting & Code Quality** | ESLint 8.x + React Hooks Plugins |

---

## 📂 Project Structure

```text
anuj-hmm-edusity/
├── public/                 # Static public assets
├── src/
│   ├── assets/             # Images, icons, and video files
│   ├── Components/
│   │   ├── About/          # About section & video launcher
│   │   ├── Campus/         # Campus photo gallery
│   │   ├── Contact/        # Contact form with Web3Forms integration
│   │   ├── Footer/         # Footer links & copyright
│   │   ├── Hero/           # Landing banner section
│   │   ├── Navbar/         # Sticky navigation with mobile menu drawer
│   │   ├── Programs/       # Degree & program display cards
│   │   ├── Testimonials/   # Custom sliding testimonials carousel
│   │   ├── Title/          # Reusable section title component
│   │   └── VideoPlayer/    # Modal video player overlay
│   ├── App.jsx             # Main component tree & state orchestrator
│   ├── index.css           # Global typography, theme tokens & reset styles
│   └── main.jsx            # React root mount
├── index.html              # HTML5 template
├── package.json            # Scripts & project dependencies
├── vite.config.js          # Vite build configuration
└── .eslintrc.cjs           # ESLint configuration
```

---

## 🚀 Getting Started Locally

### Prerequisites
- **Node.js** (v18.x or higher)
- **npm** or **yarn**

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/anuj-hmm-edusity.git
cd anuj-hmm-edusity
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Start Development Server
```bash
npm run dev
```
Open your browser and navigate to `http://localhost:5173`.

### 4. Build for Production
```bash
npm run build
```
The optimized production bundle will be generated in the `dist/` directory.

---

## 📜 License & Copyright

© 2026 Anuj Hansda. All Rights Reserved.

This project is built for portfolio and educational demonstration purposes. All rights to the codebase and custom implementation belong to the author.
