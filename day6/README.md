# 🍰 Sweet Crumbs Home Bakery – Workflow & Planning with LangGraph

## 📌 Overview
This project demonstrates how to build an AI-powered bakery assistant using **LangChain, LangGraph, and Groq**. It uses intent classification and conditional routing to direct customer messages to specialized FAQ and order-handling agents.

## 🚀 Features
- **Intent Classification:** Classifies customer messages into order, FAQ, or other categories.
- **Conditional Routing:** Routes messages to the appropriate workflow node.
- **FAQ Agent:** Answers questions about prices, delivery, bakery timings and policies.
- **Order Agent:** Collects customer order details and records orders.
- **Tool Integration:** Uses custom Python tools for pricing, FAQs, bakery timings and order logging.
- **Workflow Visualization:** Displays the LangGraph workflow.
- **Execution Tracking:** Demonstrates workflow execution and testing.

## 🛠️ Tech Stack
- Python
- Google Colab
- LangChain
- LangGraph
- Groq API
- Pydantic

## ⚙️ Setup
1. Open the notebook in Google Colab.
2. Install the required libraries.
3. Configure your Groq API key.
4. Initialize the Groq model.
5. Run the notebook cells sequentially.

## 🔄 Workflow
Customer Message → Intent
