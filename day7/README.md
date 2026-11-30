## Human Approval Workflow with LangGraph

## Overview
This project implements an AI-powered bakery order workflow using **LangGraph** and **Groq**. It extracts customer order details, pauses for owner approval, and processes or declines orders based on the decision.

## Features
- **Structured Extraction:** Extracts customer order details using Pydantic.
- **Human-in-the-Loop:** Pauses the workflow for owner approval using `interrupt()`.
- **Conditional Routing:** Routes approved orders to operations and rejected orders to a decline node.
- **Order Management:** Saves approved orders to a CSV file.
- **Checkpointing:** Uses `InMemorySaver` to resume paused workflows.

## Tech Stack
- Python
- LangGraph
- LangChain Groq
- Pydantic
- Google Colab

## Workflow

Customer Request → Sales Agent → Owner Approval

- **Approved:** Order saved to CSV → Confirmation
- **Rejected:** Decline response → No order saved

## How to Run
1. Open the notebook in Google Colab.
2. Install the required dependencies.
3. Enter your Groq API key.
4. Execute the cells sequentially.
5. Submit an order and review the approval request.
6. Approve or reject the order.

## Learning Outcomes
- Building graph-based AI workflows.
- Implementing human-in-the-loop systems.
- Using LangGraph interrupts and resume commands.
- Managing workflow state and conditional routing.

## Note
This is a learning project demonstrating human approval in AI workflows. Checkpoint data is stored in memory, and approved orders are saved locally in CSV format.

