# Recipe Generator

A React-based application that generates AI-powered recipes from the ingredients you provide. Simply enter your available ingredients, and the app instantly creates a unique recipe using an AI model.

# Overview

The AI Recipe Generator is built using React + Vite and integrates with the Hugging Face Inference API.
It helps users save time, reduce food waste, and get creative with what they already have at home.

# Features

🔍 Ingredient-based recipe generation

🤖 AI-powered responses using Hugging Face

⚡ Instant, real-time output

🖥️ Modern and responsive UI

🔐 Secure API key management using .env

# Tech Stack

Frontend	React.js (Vite)
AI Model	Hugging Face Inference API
Networking	Axios / Fetch

# Project Structure
src/
├── components/
├── images/
├── ai.js        # AI API integration logic
├── App.jsx
├── Main.jsx
└── index.jsx

# Environment Variables

Create a .env file in the project root:

VITE_HUGGINGFACE_TOKEN=your_huggingface_api_key
VITE_MODEL_ID=your_model

# Getting Started
1️⃣ Clone the Repository

2️⃣ Install Dependencies
npm install

3️⃣ Run Development Server
npm run dev


Open app at:
http://localhost:5173