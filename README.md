# FastAPI Books

A small FastAPI application that provides CRUD operations for an in-memory collection of books.

## Requirements

- Python 3
- FastAPI
- Uvicorn

## Setup

```powershell
python -m venv fastapienv
.\fastapienv\Scripts\Activate.ps1
pip install fastapi uvicorn
```

## Run the application

```powershell
uvicorn books:app --reload
```

Open the interactive API documentation at:

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

## API endpoints

- `GET /books` - Return all books
- `GET /books/{book_title}` - Return a book by title
- `GET /books/?category={category}` - Filter books by category
- `POST /books/create_book` - Create a book
- `PUT /books/update_book` - Update a book
- `DELETE /books/delete_book/?title={title}` - Delete a book by title
