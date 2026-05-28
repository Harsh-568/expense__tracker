# Expense Tracker

A Streamlit-based expense tracking application that allows users to add, view, update, delete, search, and sort expenses.

## Features

- **Add Expenses**: Add new expense entries with name, amount, category, and date
- **View Expenses**: Display all expenses in a table format
- **Update Expenses**: Modify existing expense records
- **Delete Expenses**: Remove expense entries
- **Search Expenses**: Find specific expenses by ID
- **Sort Expenses**: Sort expenses by different columns in ascending or descending order

## Requirements

- Python 3.7+
- Streamlit
- requests
- pandas

## Installation

```bash
pip install -r requirements.txt
```

## Running the Application

Make sure your FastAPI backend is running on `http://127.0.0.1:8000`

```bash
streamlit run main.py
```

## Backend API Endpoints

- `POST /add_exp`: Add a new expense
- `GET /view_exp`: View all expenses
- `PUT /upd_exp/{id}`: Update an expense
- `DELETE /delete_exp/{id}`: Delete an expense
- `GET /srh_exp/{id}`: Search for an expense
- `GET /sort_exp/{sort_by}/{order}`: Sort expenses

## License

MIT
