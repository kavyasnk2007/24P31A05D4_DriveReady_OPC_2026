# Sweet Crumbs Home Bakery – AI Workforce

## Project Overview
Sweet Crumbs Home Bakery AI Workforce is an AI-powered bakery management system built using Python, LangChain, LangGraph, and Groq LLM. It uses multiple AI agents to handle customer queries, provide bakery information, generate promotional content, and process customer orders.

## Technologies Used
- Python
- Google Colab
- LangChain
- LangGraph
- Groq LLM
- CSV
- Logging

## Features
- **Supervisor Agent:** Understands customer requests and directs them to the appropriate agent.
- **Sales Agent:** Answers questions about cake prices, delivery, payments, and bakery services.
- **Marketing Agent:** Generates promotional content for bakery products.
- **Owner Approval:** Requests owner approval before confirming customer orders.
- **Operations Agent:** Saves approved orders into a CSV file.
- **Logging:** Records requests and errors for monitoring.

## Bakery Menu
- Plum Cake – ₹500
- Chocolate Cake – ₹600
- Cupcake – ₹100
- Festival Cake – ₹750
- Custom Cake – ₹900

## Project Structure
```text
day8_ai_workforce/
│
├── tools.py
├── agents.py
├── team.py
├── app.py
├── orders.csv
└── team.log
```

## How to Run
1. Install the required Python packages.
2. Configure your Groq API key in Google Colab Secrets.
3. Select an available Groq model.
4. Execute the project cells in the correct order.
5. Import the application and test customer queries.

## Sample Queries
- What is the price of chocolate cake?
- Do you provide home delivery?
- What are your business hours on Saturday?
- My name is Ravi. I want 2 chocolate cakes for 10 December. Eggless please.
- Owner: Create a promotional post for our festival cake.

## Expected Output
The system responds to customer queries, generates marketing content, requests owner approval for orders, and stores approved orders in a CSV file.

## Conclusion
This project demonstrates how multiple AI agents can work together using LangGraph to automate bakery operations, improve customer support, and simplify order management.
