# AI Agents Workshop – Day 4
## Tools, Structured Output and Google Sheets

**Workshop:** AI Agents Workshop  
**Level:** Level 2 – Single Agent  
**Day:** 4 (Session 2 of 3)  
**Platform:** Google Colab  
**Primary Case Study:** Sweet Crumbs Home Bakery  
**Additional Example:** Spice Garden Restaurant

## Project Overview

This project demonstrates how to extend a basic AI assistant into a tool-enabled AI agent using LangChain.

Instead of only generating text, the agent can call Python functions to retrieve business information, calculate prices, validate customer details and save records to Google Sheets.

The notebook contains two practical business examples: a home bakery order assistant and a restaurant reservation assistant.

## Concepts Implemented

### 1. AI Agent Tools
Implemented Python functions using LangChain's `@tool` decorator.

- `get_price` – calculates the total price of bakery items.
- `is_open` – retrieves bakery opening hours.
- `log_order` – validates and saves customer orders.
- `restaurant_get_price` – calculates restaurant menu totals.
- `restaurant_is_open` – retrieves restaurant opening hours.
- `record_reservation_request` – validates and saves restaurant reservation requests.

### 2. Structured Output with Pydantic

Used Pydantic models to define and validate structured business records.

**Bakery order fields:**
- Customer name
- Menu item
- Quantity
- Pickup date
- Eggless preference

**Restaurant reservation fields:**
- Customer name
- Reservation date
- Reservation time
- Number of guests
- Optional special request

### 3. Google Sheets Integration

Integrated Google Sheets using `gspread` and Google Colab authentication.

- Bakery orders are stored in a Sweet Crumbs Orders spreadsheet.
- Restaurant reservation requests are stored in a separate spreadsheet.
- Each saved record is appended as a new row.

### 4. Single-Agent Implementation

Used LangChain's `create_agent` to connect the language model with Python tools.

The agent selects the appropriate tool based on the customer's request and uses the returned result to prepare its response.

### 5. Conversation History

Maintained conversation history so the assistant can use information from earlier messages during a conversation.

## Technology Stack

- Python
- Google Colab
- LangChain
- LangChain Groq
- Groq LLM
- Pydantic
- Google Sheets
- gspread

## Project Structure

```text
AI-Agents-Workshop/
│
├── AI_Agent_Bakery_and_Restaurant.ipynb
└── README.md
```

## How to Run

1. Open the notebook in Google Colab.
2. Add your `GROQ_API_KEY` to Colab Secrets.
3. Enable notebook access to the secret.
4. Run the setup and authentication cells.
5. Authorize Google Sheets access when prompted.
6. Execute the remaining cells in order.
7. Test the bakery assistant and restaurant assistant with sample customer queries.
8. Open the generated Google Sheets to inspect saved records.

## Sample Interactions

**Bakery assistant**
- Ask for the price of two chocolate cakes.
- Check whether the bakery is open on Sunday.
- Submit a complete cake order.

**Restaurant assistant**
- Ask for the price of two masala dosas.
- Check Sunday opening hours.
- Submit a table reservation request.

## Important Notes

- Restaurant details are illustrative sample data and should be replaced with verified business information before real-world use.
- Recording a restaurant reservation request does not confirm table availability. Restaurant staff must confirm it.
- Google Sheets integration requires Google authentication.
- API access requires a valid Groq API key.

## Learning Outcome

By completing this project, I learned how to build a single AI agent that uses tools, validates structured information with Pydantic, handles customer requests and stores business records in Google Sheets.
