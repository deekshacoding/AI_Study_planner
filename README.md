# 📚 AI Study Planner

An intelligent study planning application built with **Python**, **Streamlit**, and **Groq LLM API** that helps students manage study schedules, track subject-wise study hours, visualize progress through charts, and interact with an AI-powered study assistant.

---

## 🚀 Features

### 📖 Study Hour Tracking

* Add and manage multiple subjects.
* Record daily study hours.
* Monitor time spent on each subject.
* Track overall study consistency.

### 📊 Progress Visualization

* Interactive charts and graphs.
* Subject-wise study hour analysis.
* Daily and weekly study trends.
* Easy-to-understand visual insights.

### 🤖 AI Study Assistant

* Chat with an AI tutor powered by Groq.
* Ask academic questions.
* Get study tips and productivity advice.
* Receive personalized learning guidance.

### 🎯 Smart Study Management

* Organize subjects efficiently.
* Maintain study records.
* Monitor learning progress over time.
* Improve productivity through data-driven insights.

---

## 🛠️ Tech Stack

| Technology          | Purpose               |
| ------------------- | --------------------- |
| Python              | Backend Logic         |
| Streamlit           | Web Application UI    |
| Groq API            | AI Chat Functionality |
| Pandas              | Data Processing       |
| Matplotlib / Plotly | Data Visualization    |
| JSON / CSV          | Data Storage          |

---

## 📂 Project Structure

```bash
AI-Study-Planner/
│
├── app.py                 # Main Streamlit application
├── requirements.txt       # Project dependencies
├── data/
│   ├── study_records.csv
│   └── subjects.json
│
├── charts/
│   └── generated_charts/
│
├── utils/
│   ├── tracker.py
│   ├── analytics.py
│   └── ai_chat.py
│
└── README.md
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/AI-Study-Planner.git
cd AI-Study-Planner
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Configure Groq API Key

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_api_key_here
```

Or add it directly in Streamlit Secrets:

```toml
GROQ_API_KEY="your_api_key_here"
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The application will open in your browser at:

```bash
http://localhost:8501
```

---

## 💡 Example Use Cases

* Track study hours for school or college subjects.
* Prepare for competitive exams.
* Monitor productivity and learning habits.
* Get instant AI assistance while studying.
* Analyze study patterns using visual reports.

---

## 📈 Future Improvements

* Study goal recommendations.
* Pomodoro timer integration.
* Exam countdown tracker.
* AI-generated study schedules.
* Subject performance prediction.
* Cloud database support.
* User authentication system.
* Export reports as PDF.

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push to your branch.
5. Open a Pull Request.

---

## 📝 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

Developed with ❤️ using Python, Streamlit, and Groq AI.

If you found this project useful, consider giving it a ⭐ on GitHub.
