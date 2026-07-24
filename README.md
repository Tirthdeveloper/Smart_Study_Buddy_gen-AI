# 📚 Smart Study Buddy

An AI-powered Study Assistant built with **Streamlit**, **LangChain**, **Groq LLM**, and **Google Serper Search**. The application generates structured study material for any topic based on the selected difficulty level, helping students learn concepts faster and prepare for exams and interviews.

---

## 🚀 Features

- 📖 Detailed Topic Explanation
- ✏️ Beginner-Friendly Example
- 🌍 Real-Life Example
- ❓ 5 Multiple Choice Questions (MCQs)
- 💼 5 Interview Questions
- 📝 Short Summary
- 🎯 Difficulty Levels (Easy, Medium, Hard)
- 🔍 Web Search Support for Updated Information
- 🎨 Clean and Responsive Streamlit Interface

---

## 🛠️ Tech Stack

- **Python 3.11+**
- **Streamlit**
- **LangChain**
- **Groq LLM**
- **Google Serper API**
- **LangGraph**
- **python-dotenv**

---

## 📂 Project Structure

```
Smart_Study_Buddy/
│
├── app.py
├── .env
├── requirements.txt
├── README.md
└── assets/ (optional)
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/Smart-Study-Buddy.git

cd Smart-Study-Buddy
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate it:

Windows

```bash
venv\Scripts\activate
```

Linux / macOS

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Create `.env` File

```env
GROQ_API_KEY=your_groq_api_key
SERPER_API_KEY=your_serper_api_key
```

### 5. Run the Application

```bash
streamlit run app.py
```

---

## 📖 How It Works

1. Enter any study topic.
2. Select the difficulty level:
   - Easy
   - Medium
   - Hard
3. Click **Generate Study Material**.
4. The AI generates:
   - Explanation
   - Simple Example
   - Real-Life Example
   - 5 MCQs
   - 5 Interview Questions
   - Summary

---

## 🎯 Difficulty Levels

### 🟢 Easy
- Beginner-friendly explanations
- Simple language
- Basic concepts

### 🟡 Medium
- Moderate technical depth
- Important concepts with examples

### 🔴 Hard
- Advanced explanation
- Interview-level concepts
- Technical details and edge cases

---

## 💡 AI Workflow

```
User Input
      │
      ▼
Streamlit UI
      │
      ▼
LangChain Agent
      │
      ▼
Groq LLM
      │
      ▼
Google Serper Search (if required)
      │
      ▼
Structured Study Material
```

---

## 📸 Application Output

The application generates:

- Topic Explanation
- Simple Example
- Real-Life Example
- 5 MCQs
- 5 Interview Questions
- Summary

---

## ✨ Future Enhancements

- 📄 PDF Export
- 🎤 Voice Input
- 📥 Quiz Download
- 💬 Chat History
- 🌙 Dark Mode
- 📊 Progress Tracking
- 🔖 Bookmark Topics

---

## 👨‍💻 Author

**Tirth Patel**

AI & Machine Learning Enthusiast

If you found this project useful, consider giving it a ⭐ on GitHub.
