# ⚡ QuizMaster – AI-Powered Quiz Generator

A web-based quiz application that uses **Claude AI** to generate multiple choice questions on any topic instantly.

---


---

## 📌 Features

- 🤖 AI-generated MCQ questions on any topic
- 🎯 Three difficulty levels – Easy, Medium, Hard
- ⏱️ Timer per question (auto-skip on timeout)
- ✅ Instant answer feedback with explanations
- 📊 Detailed score breakdown at the end
- 📱 Fully responsive – works on mobile & desktop

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| HTML5 | Structure |
| CSS3 | Styling & Animations |
| JavaScript (Vanilla) | Quiz Logic |
| Claude AI API | Question Generation |

---

## 📂 Project Structure

```
quizmaster/
└── index.html    # Complete app (HTML + CSS + JS in one file)
```

---

## ⚙️ How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/quizmaster.git
   ```

2. Open `index.html` in your browser — no server needed!

---

## 🔑 API Key Setup

This app uses the Anthropic Claude API.

1. Get your free API key from [console.anthropic.com](https://console.anthropic.com)
2. In `index.html`, find the fetch request and add your key:

```javascript
headers: {
  "Content-Type": "application/json",
  "x-api-key": "YOUR_API_KEY_HERE",
  "anthropic-version": "2023-06-01"
}
```

---

## 🎮 How to Use

1. Enter any topic (e.g. *Python, Networking, DBMS*)
2. Select difficulty and number of questions
3. Click **Generate Quiz**
4. Answer each question before the timer runs out
5. View your score and explanations at the end

---

## 📸 Screenshots

> Add screenshots of your app here after running it

---

## 🙋 Author

**Your Name**  
B.Tech – [Your Branch]  
[Your College Name]  

- GitHub: [@your-username](https://github.com/your-username)
- LinkedIn: [your-linkedin](https://linkedin.com/in/your-profile)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
