# FastAPI Application

This is a FastAPI application that serves as a template for building RESTful APIs. 

## Project Structure

```
fastapi-app
├── app
│   ├── main.py          # Entry point of the FastAPI application
│   ├── api
│   │   └── routes.py    # API routes definition
│   └── models
│       └── __init__.py  # Data models
├── requirements.txt      # Project dependencies
├── Dockerfile            # Docker configuration
├── .dockerignore         # Files to ignore in Docker build
└── README.md             # Project documentation
```

## Setup Instructions

1. **Clone the repository:**
   ```
   git clone <repository-url>
   cd fastapi-app
   ```

2. **Install dependencies:**
   You can install the required dependencies using pip:
   ```
   pip install -r requirements.txt
   ```

3. **Run the application:**
   You can run the application locally using:
   ```
   uvicorn app.main:app --reload
   ```

## Docker Setup

To run the application in a Docker container, follow these steps:

1. **Build the Docker image:**
   ```
   docker build -t fastapi-app .
   ```

2. **Run the Docker container:**
   ```
   docker run -d -p 8000:8000 fastapi-app
   ```

The application will be accessible at `http://localhost:8000`.

## Usage

You can access the API documentation at `http://localhost:8000/docs` after running the application.

## License

This project is licensed under the MIT License.