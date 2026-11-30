# 🍰 Sweet Crumbs Bakery Chatbot – Day 2

## 📌 Project Overview

This project demonstrates the fundamentals of building an AI-powered chatbot using Python, prompt engineering, conversation memory, and the Groq API through the OpenAI-compatible SDK.

The chatbot is designed around a fictional bakery called **Sweet Crumbs** and demonstrates how an AI assistant can understand customer messages, classify requests, extract order details, validate inputs, and maintain conversation history.

The project was developed using **Google Colab**.

---

## 🎯 Learning Objectives

- Understand chat message roles (`system`, `user`, `assistant`).
- Design structured prompts for AI models.
- Use few-shot prompting to improve response consistency.
- Extract structured information using JSON.
- Work with Python dictionaries and `.get()`.
- Create Python functions with type hints.
- Use decorators to wrap functions.
- Implement error handling.
- Maintain conversation history and memory.
- Build an interactive chatbot using an API.

---

## 🛠️ Technologies Used

- Python
- Google Colab
- Groq API
- OpenAI Python SDK
- JSON

---

## 🧠 Concepts Covered

### 1. Chat Message Roles
Understand the roles used in chat-based AI:

- `system` – Defines the chatbot's behavior.
- `user` – Contains the user's message.
- `assistant` – Contains the AI's response.

### 2. Structured Prompting
Create prompts using structured sections:

- Role
- Facts
- Rules
- Response format

### 3. Few-Shot Prompting
Provide example inputs and outputs to guide the model toward consistent responses.

### 4. JSON Extraction
Convert AI-generated structured responses into Python objects using `json.loads()`.

### 5. Python Dictionaries
Store structured data such as bakery menu items and order details.

### 6. Functions and Type Hints
Create reusable functions to process requests and validate inputs.

### 7. Decorators
Use decorators to wrap functions and extend their behavior.

### 8. Error Handling
Handle exceptions to make the chatbot more reliable.

### 9. Conversation Memory
Maintain chat history to provide contextual responses during a conversation.

---

## 🍪 Chatbot Features

- Bakery customer support.
- Menu-related responses.
- Customer message classification.
- Order detail extraction.
- Input validation.
- Conversation history.
- Interactive chat loop.
- API error handling.

---

## ⚙️ Setup Instructions

### Step 1: Open Google Colab

Open [Google Colab](https://colab.research.google.com/).

### Step 2: Upload the Notebook

Upload the project notebook:

`Sweet_Crumbs_Day2_Professional_Colab.ipynb`

### Step 3: Install Dependencies

Run the installation cell in the notebook:

```python
!pip -q install openai
```

### Step 4: Configure API Key

Generate a Groq API key from:

https://console.groq.com/keys

Enter your API key when prompted in the notebook.

### Step 5: Run the Notebook

Execute each cell sequentially using **Shift + Enter**.

---

## 🔐 API Key Security

- Never commit API keys to GitHub.
- Use `getpass()` to enter API keys securely.
- Never share your API key publicly.
- Regenerate your API key if it is accidentally exposed.

---

## 📂 Project Structure

```text
Sweet-Crumbs-Day2/
│
├── Sweet_Crumbs_Day2_Professional_Colab.ipynb
└── README.md
```

---

## 🚀 Future Improvements

- Add a real bakery database.
- Implement product availability checks.
- Add order tracking.
- Improve chatbot memory.
- Build a web-based chatbot interface.
- Integrate real customer ordering functionality.

---

## 📚 Learning Outcome

This project provides hands-on experience with prompt engineering, Python programming, API integration, structured data extraction, memory management, and chatbot development.

It serves as a foundation for building more advanced AI agents and conversational applications.

---

**Project:** Day 2 – Prompts, Memory & Python Agents  
**Application:** Sweet Crumbs Bakery Chatbot  
**Environment:** Google Colab  
