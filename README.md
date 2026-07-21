# 🌾 Smart Traders AI Platform
### 🤖 AI-Powered Farmer • Trader • Vendor Marketplace

<div align="center">

![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-brightgreen?style=for-the-badge&logo=springboot)
![React](https://img.shields.io/badge/React-19-blue?style=for-the-badge&logo=react)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue?style=for-the-badge&logo=postgresql)
![AI](https://img.shields.io/badge/AI-LangChain4j-purple?style=for-the-badge)
![Gemini](https://img.shields.io/badge/LLM-Gemini-red?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

### 🚀 Empowering Farmers with Artificial Intelligence

*"Helping Farmers Sell Smarter, Earn Better, and Connect Faster."*

</div>

---

# 📖 Overview

Smart Traders AI Platform is an intelligent agricultural marketplace designed to bridge the gap between **Farmers**, **Traders**, and **Vendors** using Artificial Intelligence.

The platform enables farmers to simply type or speak their crop details in natural language, while an AI assistant automatically extracts crop information, checks real-time government mandi prices, compares nearby markets, estimates transportation costs, and recommends the most profitable selling location.

Instead of spending hours searching for buyers and prices, farmers receive smart recommendations within seconds.

---

# 🎯 Problem Statement

Many farmers sell their crops without knowing current market prices.

As a result,

- ❌ They receive lower prices.
- ❌ They depend on middlemen.
- ❌ They have no information about nearby markets.
- ❌ Transportation costs are difficult to estimate.
- ❌ Finding genuine traders is challenging.

Smart Traders AI solves these problems through AI-driven decision making.

---

# 💡 Key Features

## 👨‍🌾 Farmer Module

- OTP Authentication
- AI Chat Assistant
- Voice Input Support
- Crop Recognition
- Quantity Detection
- Location Detection
- Smart Market Recommendation
- Nearby Mandi Search
- Transportation Cost Analysis
- Profit Comparison
- Chat History

---

## 🏪 Trader Module

- Secure Login
- Search Farmers
- Search Products
- View Listings
- Contact Farmers
- Deal Management

---

## 📦 Vendor Module

- Product Listing
- Inventory Management
- Product Search
- Order Updates

---

## 🤖 AI Module

- Natural Language Understanding
- JSON Extraction
- Intelligent Recommendations
- Context-aware Conversations
- Price Analysis
- Decision Support

---

## 👨‍💼 Admin Module

- User Management
- Market Data Management
- Crop Management
- Transaction Monitoring
- Analytics Dashboard

---

# 🧠 AI Workflow

```
Farmer

     │

     ▼

"I have 500kg Wheat in Satara"

     │

     ▼

🤖 AI (Gemini)

     │

Extract Crop
Extract Quantity
Extract Location

     │

     ▼

Spring Boot Backend

     │

     ▼

Government Agmarknet API

     │

     ▼

Current Market Prices

     │

     ▼

Nearby Market Comparison

     │

     ▼

Transportation Cost

     │

     ▼

Best Selling Recommendation

     │

     ▼

Farmer earns maximum profit
```

---

# 🏗️ System Architecture

```
                 React Frontend
                       │
                       ▼
                Spring Boot REST API
                       │
      ┌────────────────┼────────────────┐
      │                │                │
      ▼                ▼                ▼
 Authentication     AI Engine      Market API
      │                │                │
      └────────────────┼────────────────┘
                       │
                 PostgreSQL Database
                       │
                       ▼
              Response to Farmer
```

---

# 🛠 Technology Stack

| Layer | Technology |
|--------|------------|
| Frontend | React.js |
| Backend | Java 21 |
| Framework | Spring Boot |
| Security | Spring Security + JWT |
| Database | PostgreSQL |
| ORM | Spring Data JPA |
| AI | LangChain4j |
| LLM | Google Gemini |
| Maps | Google Maps API |
| Market Data | Agmarknet API |
| Build Tool | Maven |
| Version Control | Git + GitHub |
| API Testing | Postman |

---

# 📂 Project Structure

```
smart-traders-ai-platform/

│
├── backend/
│   ├── Authentication
│   ├── AI Services
│   ├── Controllers
│   ├── Services
│   ├── Repositories
│   └── Security
│
├── frontend/
│   ├── Components
│   ├── Pages
│   ├── Hooks
│   ├── Services
│   └── Assets
│
├── database/
│   ├── ER Diagram
│   ├── SQL Scripts
│   └── Seed Data
│
├── docs/
│   ├── DFD
│   ├── API Docs
│   ├── PPT
│   └── Screenshots
│
├── postman/
│
├── README.md
│
└── LICENSE
```

---

# 🗄 Database Design

- Farmers
- Traders
- Vendors
- Products
- Mandi Prices
- Transactions
- Chat History
- Crop Master
- Farmer Listings

---

# 🔄 Project Workflow

```
Login

↓

AI Chat

↓

Extract Crop Details

↓

Market Price Fetch

↓

Compare Markets

↓

Calculate Profit

↓

Recommend Best Market

↓

Find Nearby Traders

↓

Complete Transaction
```

---

# 🚀 Future Scope

- 📱 Android Application
- 🌍 Multi-language Support
- 🎤 Voice Assistant
- 📈 AI Price Prediction
- 🌦 Weather Forecast
- 🚚 Truck Booking
- 📍 Live GPS Tracking
- 💳 Online Payments
- 📦 Logistics Integration
- 📊 Business Analytics

---

# 👥 Team

| Role | Responsibility |
|------|----------------|
| Team Lead | Backend Architecture, AI Integration, Project Management |
| Member 1 | Authentication & Security |
| Member 2 | React Frontend |
| Member 3 | Database Design |
| Member 4 | Government API Integration |
| Member 5 | Testing & Documentation |

---

# 🎯 Project Goals

✔ Increase Farmer Profit

✔ Eliminate Middlemen

✔ Smart Market Recommendations

✔ AI-based Decision Making

✔ Digital Agriculture

✔ Transparent Trading

✔ Easy Buyer-Seller Communication

---

# 📸 Screenshots

> Screenshots will be added after implementation.

---

# 📈 Current Status

🟢 Planning Completed

🟢 Database Design Completed

🟡 Backend Development

🟡 Frontend Development

🟡 AI Integration

⚪ Testing

⚪ Deployment

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create your feature branch.
3. Commit your changes.
4. Push to your branch.
5. Open a Pull Request.

---

# ⭐ Support

If you like this project,

⭐ Star this repository

🍴 Fork it

🤝 Contribute

---

<div align="center">

## 🌾 Building the Future of Smart Agriculture with AI

**Made with ❤️ using Java, Spring Boot, React & Artificial Intelligence**

</div>
