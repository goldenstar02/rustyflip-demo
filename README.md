# 🎲 RustyFlip

RustyFlip is a web-based gaming platform featuring **coinflip** and **jackpot** modes, inspired by the Rust community.  
Built with **Next.js**, it delivers a fast, responsive, and modern experience.

---

## 🚀 Features
- ⚡ Built with [Next.js](https://nextjs.org/) 14
- 🎨 Styled with Tailwind CSS
- 🔐 Wallet / Web3 integration (if applicable)
- 🎰 Coinflip & Jackpot game modes
- 📱 Responsive UI for desktop and mobile
- 🔄 Real-time updates via WebSockets (if used)

---

## 📸 Screenshots

### Homepage
![Homepage Screenshot](./public/screenshots/homepage.png)

### Coinflip Game
![Coinflip Screenshot](./public/screenshots/coinflip.png)

### Jackpot Game
![Jackpot Screenshot](./public/screenshots/jackpot.png)

---

## 📂 Project Structure
.
├── components/ # Reusable UI components
├── app/ # Next.js pages
├── public/ # Static assets
├── lib/ # Utilities (API, DB, etc.)
└── README.md

---

## 🛠️ Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (recommend **v20 LTS** for sqlite3 support)
- npm or yarn
- (Optional) [nvm](https://github.com/nvm-sh/nvm) to manage Node versions

### Installation
```bash

# Navigate into project folder
cd rustyflip-demo

# Install dependencies
npm install

# Run in dev mode
npm run dev
# App runs on http://localhost:3000

# Build production bundle
npm run build

# Start production server
npm start