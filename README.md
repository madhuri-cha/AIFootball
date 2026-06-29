# ⚽ AI Football Match Explainer
### Explain the Moments. Build Trust. Understand the Game.

## 📌 Problem Statement

Football is the world's most popular sport, yet millions of fans struggle to understand the tactical decisions, momentum shifts, referee rulings (VAR), and key events that determine the outcome of a match. Existing platforms mainly provide scores, statistics, and highlights but fail to explain *why* these moments happened.

This project aims to bridge that gap by using Artificial Intelligence to provide human-friendly explanations of match events, tactical changes, player performances, and referee decisions, making football easier to understand for both new and experienced fans.

---

# 🎯 Objective

Develop an AI-powered football analysis platform that helps users understand soccer before, during, and after a match through explainable AI.

Instead of simply showing statistics, the platform answers questions such as:

- Why did Team A dominate the second half?
- Why was the goal disallowed?
- What tactical change shifted momentum?
- Which player had the biggest impact?
- What does the match data actually mean?

---

# 🚀 Features

### 🤖 AI Match Explainer
- AI-generated match summaries
- Tactical analysis
- Player performance insights
- Match momentum explanation

### 📊 Match Statistics Dashboard
- Possession
- Shots on Target
- Pass Accuracy
- Expected Goals (xG)
- Fouls
- Cards
- Corners

### ⚡ Momentum Analysis
Visual representation of momentum shifts during the match with AI-generated explanations.

### 🟥 AI VAR Explainer
Explains referee decisions such as:
- Offside
- Handball
- Penalties
- Red Cards

### 🌍 Multilingual Support
Explain football concepts in multiple languages to make the sport more accessible worldwide.

### 💬 AI Chat Assistant
Users can ask:

> Why did Argentina win?

> Explain this formation.

> Why was the penalty awarded?

The AI responds with simple, understandable explanations.

---

# 🛠 Tech Stack

## Frontend
- React.js
- HTML5
- CSS3
- JavaScript

## Backend
- Node.js
- Express.js

## Database
- MongoDB

## AI Technologies
- IBM Granite LLM
- LangChain
- IBM Bob
- Docling (Optional)

---

# 🏗 System Architecture

```
                Football Match Data
                         │
                         ▼
                 Data Processing Layer
                         │
                         ▼
               AI Analysis (IBM Granite)
                         │
        ┌────────────────┼─────────────────┐
        ▼                ▼                 ▼
  Match Summary     Tactical Analysis    VAR Explanation
        │                │                 │
        └────────────────┼─────────────────┘
                         ▼
                 React Web Application
                         │
                         ▼
                       End User
```

---

# 📂 Project Structure

```
AI-Football-Match-Explainer/

│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── services/
│   ├── server.js
│   └── package.json
│
├── data/
│   └── sample_match_data.json
│
├── screenshots/
│
├── README.md
│
└── LICENSE
```

---

# ⚙ Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/AI-Football-Match-Explainer.git
```

Move into the project directory

```bash
cd AI-Football-Match-Explainer
```

---

## Install Backend

```bash
cd backend
npm install
```

Start backend

```bash
npm start
```

---

## Install Frontend

```bash
cd frontend
npm install
npm start
```

---

# 💡 How It Works

1. User uploads match statistics or selects a completed match.
2. Backend processes the data.
3. IBM Granite analyzes:
   - Match events
   - Player statistics
   - Tactical changes
   - Momentum shifts
4. AI generates easy-to-understand explanations.
5. Results are displayed in an interactive dashboard.

---

# 📷 Screenshots

Add screenshots of:

- Home Page
- Dashboard
- Match Analysis
- AI Chat
- Momentum Graph

---

# 🎥 Demo Video

Project Demo:

```
https://your-demo-video-link.com
```

---

# 🌟 Future Enhancements

- Live Match Analysis
- Voice Assistant
- AI Commentary
- Player Comparison
- Team Strategy Simulation
- Mobile Application
- Fantasy Football Insights

---

# 📈 Expected Impact

This project improves football accessibility by:

- Helping beginners understand the game.
- Increasing trust through explainable AI.
- Making tactical analysis easier.
- Supporting multilingual audiences.
- Enhancing fan engagement during global tournaments like the FIFA World Cup.

---

# 👥 Team Members

| Name | Role |
|------|------|
| Your Name | Full Stack Developer |
| Member 2 | AI Engineer |
| Member 3 | UI/UX Designer |

---

# 📜 License

This project is developed for the **IBM June Innovation Challenge**.

Licensed under the MIT License.

---

# 🙏 Acknowledgements

- IBM Granite
- IBM Bob
- LangChain
- Docling
- FIFA Match Data
- Open Source Community
