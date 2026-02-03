# Quiz Application - FastAPI with PostgreSQL

A RESTful API built with FastAPI for managing quiz questions and multiple-choice answers, integrated with PostgreSQL database.

## 📁 Project Structure

```
Fast API/
├── main.py          # FastAPI application with API endpoints
├── models.py        # SQLAlchemy database models
├── database.py      # Database configuration and connection
└── README.md        # Project documentation
```

## 🔧 Dependencies

### Required Python Packages

```bash
pip install fastapi
pip install uvicorn[standard]
pip install sqlalchemy
pip install psycopg2-binary
pip install pydantic
```

### Create requirements.txt

```txt
fastapi==0.104.1
uvicorn[standard]==0.24.0
sqlalchemy==2.0.23
psycopg2-binary==2.9.9
pydantic==2.5.0
```

Install all dependencies:
```bash
pip install -r requirements.txt
```

## 🗄️ Database Setup

### PostgreSQL Configuration

1. **Install PostgreSQL** on your system
2. **Create Database**: `QuizApplication`
3. **Database Connection**: The app connects to PostgreSQL using:
   - Host: `localhost`
   - Port: `5432`
   - Database: `QuizApplication`
   - Username: `postgres`
<<<<<<< HEAD
   - Password: `***********`
=======
   - Password: `*********`
>>>>>>> 0db358eda9ef86486c1cfdd6206bafb427ca4578

### Database Schema

The application uses two main tables:

#### Questions Table
- `id` (Primary Key, Integer)
- `question_text` (String, Indexed)

#### Choices Table
- `id` (Primary Key, Integer)
- `question_id` (Foreign Key → questions.id)
- `choice_text` (String, Indexed)
- `is_correct` (Boolean, Default: False)

## 🔗 FastAPI & PostgreSQL Integration

### Connection Flow

1. **Database Configuration** (`database.py`):
   - Creates SQLAlchemy engine with PostgreSQL connection string
   - Sets up session factory for database operations
   - Defines declarative base for ORM models

2. **Models Definition** (`models.py`):
   - Defines `Question` and `Choice` SQLAlchemy models
   - Establishes foreign key relationship between tables

3. **API Layer** (`main.py`):
   - Creates FastAPI application instance
   - Auto-generates database tables on startup
   - Implements dependency injection for database sessions
   - Provides REST endpoints for CRUD operations

### Database Session Management

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

Each API request gets a fresh database session that's automatically closed after the request completes.

## 🚀 Running the Application

1. **Start the server**:
   ```bash
   uvicorn main:app --reload
   ```

2. **Access the application**:
   - API Server: http://localhost:8000
   - Interactive API Docs: http://localhost:8000/docs
   - Alternative Docs: http://localhost:8000/redoc

## 📚 API Endpoints

### Available Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/questions/?question_id={id}` | Retrieve a specific question |
| GET | `/choices/{question_id}` | Get all choices for a question |
| POST | `/questions/` | Create a new question with choices |

### Request/Response Examples

#### Create Question (POST /questions/)
```json
{
  "question_text": "What is the capital of France?",
  "choices": [
    {
      "choice_text": "London",
      "is_correct": false
    },
    {
      "choice_text": "Paris",
      "is_correct": true
    },
    {
      "choice_text": "Berlin",
      "is_correct": false
    }
  ]
}
```

## 🧪 Testing with FastAPI Docs

### Using Interactive API Documentation

1. **Navigate to**: http://localhost:8000/docs

2. **Test POST /questions/**:
   - Click on "POST /questions/" endpoint
   - Click "Try it out"
   - Paste the example JSON payload
   - Click "Execute"
   - Verify 200 response

3. **Test GET /questions/**:
   - Click on "GET /questions/" endpoint
   - Enter a question_id (e.g., 1)
   - Click "Execute"
   - View the question details

4. **Test GET /choices/{question_id}**:
   - Click on "GET /choices/{question_id}" endpoint
   - Enter the question_id
   - Click "Execute"
   - View all choices for that question

### Testing Workflow

1. **Create a question** using POST endpoint
2. **Note the question ID** from the response
3. **Retrieve the question** using GET /questions/
4. **Get question choices** using GET /choices/{question_id}

## 🔍 Features

- **RESTful API** design with FastAPI
- **PostgreSQL integration** with SQLAlchemy ORM
- **Automatic API documentation** with Swagger UI
- **Data validation** using Pydantic models
- **Database session management** with dependency injection
- **Foreign key relationships** between questions and choices

## 🛠️ Development Notes

- Tables are automatically created on application startup
- Database sessions are managed per request
- All endpoints include proper error handling
- API follows REST conventions
- Interactive documentation available for easy testing

## 📝 Next Steps

Consider adding:
- User authentication
- Question categories
- Quiz sessions
- Score tracking
- Input validation enhancements
- Unit tests
- Docker containerization
