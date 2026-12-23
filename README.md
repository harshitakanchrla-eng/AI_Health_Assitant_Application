# 🩺 Health Assistant Chatbot

An AI-powered Health Assistant Chatbot developed using **Python, Streamlit, and Groq API**. This application allows users to ask general health-related questions and receive simple, easy-to-understand responses.

The chatbot is designed to provide basic health information, wellness guidance, and general medical awareness while restricting conversations to health-related topics.

## 🌐 Live Demo

**Try the chatbot here:** [Add Your Chatbot URL Here]

## ✨ Features

- **AI-Powered Responses:** Generates responses using the Groq API.
- **Health-Related Queries:** Answers questions related to health, symptoms, wellness, and medical information.
- **Topic Restriction:** Politely rejects unrelated questions.
- **Chat History:** Maintains conversation history during the session.
- **Clear Chat:** Allows users to clear previous conversations.
- **Simple Interface:** Interactive and user-friendly interface developed with Streamlit.
- **Medical Disclaimer:** Provides general information and encourages users to consult healthcare professionals when necessary.

## 🛠️ Technologies Used

- Python
- Streamlit
- Groq API
- OpenAI-compatible Groq SDK
- Python-dotenv
- Large Language Model (LLM)

## 📂 Project Structure

```text
Health-Assistant-Chatbot/
│
├── app.py
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Folder

```bash
cd Health-Assistant-Chatbot
```

### 3. Install Required Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Groq API Key

Create a `.env` file in the project directory and add:

```env
GROQ_API_KEY=your_groq_api_key
```

Replace `your_groq_api_key` with your actual Groq API key.

### 5. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## 📦 Requirements

Add the following dependencies to `requirements.txt`:

```text
streamlit
python-dotenv
groq
```

## 🔐 API Key Security

- Store your Groq API key in the `.env` file.
- Never upload your API key to GitHub.
- Add `.env` to your `.gitignore` file.

## 🩺 Medical Disclaimer

This chatbot is designed for general health information and educational purposes only. It does not provide medical diagnoses, prescriptions, or professional medical advice. Always consult a qualified healthcare professional for medical concerns.

## 👩‍💻 Developer

Developed as a Python-based AI chatbot project to explore Generative AI, API integration, and interactive web application development.

---

**If you find this project useful, consider giving it a ⭐ on GitHub!**
