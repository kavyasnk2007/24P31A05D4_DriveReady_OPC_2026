# Sweet Crumbs | AI-Powered Bakery Assistant

An intelligent conversational bakery assistant built with **LangChain** and **Groq** that automates customer interactions, provides product information, checks business hours, and manages customer orders through AI-powered tool calling.

## Overview

Sweet Crumbs AI Bakery Assistant is a conversational AI application designed to simplify bakery order management. It interacts with customers in natural language, retrieves menu pricing, provides business-hour information, and records orders after customer confirmation.

## Key Features

- **Interactive AI Chat** – Handles customer queries through natural language.
- **Menu & Pricing** – Retrieves bakery item prices using custom tools.
- **Business Hours** – Provides bakery operating-hour information.
- **Order Management** – Collects customer details and validates order information.
- **Order Confirmation** – Confirms order details before saving.
- **CSV Data Storage** – Stores confirmed orders in a CSV file.
- **Order Export** – Allows order records to be downloaded.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | AI agent and tool orchestration |
| Groq | LLM inference |
| CSV | Order data storage |
| Google Colab | Development and execution environment |

## Bakery Menu

| Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

## Architecture

Customer → AI Agent → Tools → Order
