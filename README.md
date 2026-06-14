# 🛰️ Space Quiz — Backend API

REST API for the Space Quiz platform. Handles score submission and global leaderboard retrieval. Built with Node.js, Express.js, and PostgreSQL (Supabase).

🔗 **Frontend:** https://quiz-app-58ck.vercel.app
🔗 **Frontend Repo:** https://github.com/ritikmishra25419-del/quiz-app

---

## 🛠️ Tech Stack

- Node.js
- Express.js
- PostgreSQL (Supabase)
- pg (node-postgres)
- dotenv, cors, nodemon

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/scores` | Save a player's score |
| GET | `/leaderboard` | Get top 10 global scores |

### POST /scores — Request body
```json
{
  "name": "Ritik",
  "character_name": "Astronaut",
  "character_emoji": "👨‍🚀",
  "category": "JavaScript",
  "score": 9,
  "total": 11
}
```

### GET /leaderboard — Response
```json
[
  {
    "name": "Ritik",
    "character_name": "Astronaut",
    "character_emoji": "👨‍🚀",
    "category": "JavaScript",
    "score": 9,
    "total": 11
  }
]
```

---

## 🚀 Run Locally

```bash
git clone https://github.com/ritikmishra25419-del/quiz-backend.git
cd quiz-backend
npm install
```

Create a `.env` file:
```
DATABASE_URL=your_supabase_connection_string
PORT=5000
```

```bash
npm run dev
```

---

## 👨‍💻 Author
*Ritik Mishra**
- GitHub: [@ritikmishra25419-del](https://github.com/ritikmishra25419-del)
- LinkedIn: [linkedin.com/in/ritik-mishra-827162374](https://linkedin.com/in/ritik-mishra-827162374)
**Ritik Mishra**
- GitHub: [@ritikmishra25419-del](https://github.com/ritikmishra25419-del)
- LinkedIn: [linkedin.com/in/ritik-mishra-827162374](https://linkedin.com/in/ritik-mishra-827162374)
