# Financial Data Chatbot

This project is a simple Python chatbot that reads financial data from a CSV file and answers questions about Microsoft, Apple, and Tesla. The chatbot detects the company, financial metric, and fiscal year from the user's input and retrieves the correct value dynamically using pandas.

## Features
- Reads data directly from a CSV
- Supports revenue, net income, assets, liabilities, and operating cash flow
- Understands flexible user input (e.g., “Apple revenue 2025”, “What was Tesla’s profit last year”)
- Uses defaults when information is missing (e.g., assumes latest year if none provided)

## How It Works
The chatbot:
1. Loads the CSV into a pandas DataFrame  
2. Extracts keywords from the user’s question  
3. Looks up the matching value in the dataset  
4. Returns the result in a simple text response  

## How to Run
```bash
python chatbot.py
