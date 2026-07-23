# Intent-Driven Product Discovery Using Natural Language Processing

## Overview

Intent-Driven Product Discovery is an AI-powered e-commerce application that enables users to search for products using natural language instead of traditional keyword-based searches. The system analyzes user intent using Natural Language Processing (NLP) and recommends relevant products along with complementary suggestions to enhance the shopping experience.

This project was also published as an IEEE research paper at the **IEEE International Conference on Emerging Computing and Intelligent Technologies (ICECIT), 2026**.

---

## Features

- Intent-based product search using Natural Language Processing
- Voice-enabled search functionality
- AI-powered complementary product recommendations
- Personalized product suggestions
- Search history management
- Responsive and user-friendly interface

---

## Tech Stack

### Frontend
- React.js
- HTML5
- CSS3
- JavaScript

### Backend
- Python

### APIs & AI
- RapidAPI (Product Data)
- Groq API / OpenAI API (AI Recommendations)
- Web Speech API (Voice Search)

---

## Project Architecture

```
User Query (Text/Voice)
        │
        ▼
 React Frontend
        │
        ▼
 Flask Backend
        │
        ▼
 Intent Detection using NLP
        │
        ▼
 RapidAPI Product Search
        │
        ▼
 AI Recommendation Engine
       
---

## Folder Structure

```
intent-driven-product-discovery/
│
├── frontend/
├── backend/
├── prisma/
├── public/
├── src/
├── README.md
├── package.json
├── requirements.txt
└── .gitignore
```

---

## Installation

### Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/intent-driven-product-discovery.git
```

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

### Backend Setup

```bash
cd backend
pip install -r requirements.txt
python server.py
```

---

## Environment Variables

Create a `.env` file inside the backend folder and add:

```
GROQ_API_KEY=your_api_key
RAPIDAPI_KEY=your_api_key
OPENAI_API_KEY=your_api_key
MONGODB_URI=your_connection_string
```

**Do not commit your `.env` file to GitHub.**

---

## How It Works

1. User enters a product requirement through text or voice.
2. The backend processes the query using NLP to identify the user's intent.
3. Relevant products are fetched using RapidAPI.
4. AI generates complementary product recommendations.
5. Results are displayed through the React frontend.
6. User searches are stored in MongoDB for history management.

---

## Future Enhancements

- Multi-language support
- Image-based product search
- Personalized user accounts
- Advanced recommendation algorithms
- Real-time price comparison

---

## Publication

**Intent-Driven Product Discovery Using Natural Language Processing**

Published at the **IEEE International Conference on Emerging Computing and Intelligent Technologies (ICECIT), 2026**.

---

## Author

**Akshitha Gannoju**

GitHub: https://github.com/Akshitha-2112

