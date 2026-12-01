
# Institute360

### AI-Powered Intelligent Question-Answering System

Institute360 is an AI-powered educational assistance platform designed to provide intelligent responses to user questions through a simple, interactive chat interface.

The platform integrates a web-based frontend with a Python FastAPI backend and locally running AI models through Ollama. It supports general conversations, document-based question answering, image understanding, and CSV data analysis.

## Key Features

- **AI Chat Assistant:** Ask questions and receive AI-generated responses.
- **Document Question Answering:** Upload PDF and text-based documents and ask questions about their content.
- **CSV Data Analysis:** Upload CSV files and ask questions about the data, including highest, lowest, and average values.
- **Image Understanding:** Upload images and ask questions about their contents.
- **Conversation Sessions:** Maintain conversation context using session IDs.
- **Markdown Responses:** Display structured answers with formatted text and lists.
- **Responsive Interface:** Access the application through a user-friendly web interface.
- **Local AI Integration:** Use Ollama to run AI models locally.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| Text Generation | Ollama – Llama 3.2 |
| Image Understanding | Ollama – Moondream |
| Data Analysis | Pandas |
| PDF Processing | PyPDF |
| Markdown Rendering | Marked.js |
| HTML Sanitization | DOMPurify |
| API Documentation | FastAPI / Swagger UI |

## Project Structure

```text
Institute360/
│
├── institute360.html
│
└── Backend/
    ├── requirements.txt
    │
    └── app/
        ├── __init__.py
        ├── main.py
        │
        ├── models/
        │   ├── __init__.py
        │   └── chat.py
        │
        ├── routers/
        │   ├── __init__.py
        │   └── chat_router.py
        │
        └── services/
            ├── __init__.py
            └── ai_service.py
```

## Prerequisites

Install the following before running the application:

- Python 3.10 or later
- Ollama
- Git
- A modern web browser

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd institute360
```

### 2. Install Backend Dependencies

```bash
cd Backend
pip install -r requirements.txt
```

### 3. Download AI Models

Install the required models through Ollama:

```bash
ollama pull llama3.2
ollama pull moondream
```

### 4. Start the Backend

From the Backend directory, execute:

```bash
python -m uvicorn app.main:app --reload
```

The backend will run at:

http://127.0.0.1:8000

### 5. Access API Documentation

FastAPI provides interactive API documentation at:

http://127.0.0.1:8000/docs

### 6. Open the Frontend

Open `institute360.html` in your browser or serve it through a local development server.

Make sure the FastAPI backend and Ollama are running.

## API Endpoint

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend welcome message |
| GET | `/api/health` | Health check |
| POST | `/api/chat` | Process chat messages and supported uploads |

## Supported Uploads

- PDF documents
- CSV files
- Text files
- JSON and supported source-code files
- PNG, JPEG, and WebP images

File size and processing limits are enforced by the backend.

## How It Works

1. The user interacts with the Institute360 web interface.
2. The frontend sends the message and any supported upload to the FastAPI backend.
3. The backend processes the request.
4. The appropriate Ollama model generates a response.
5. The backend returns the response to the frontend.
6. The frontend displays the answer to the user.

## Future Enhancements

- Retrieval-Augmented Generation (RAG) improvements.
- Enhanced document understanding.
- Persistent conversation history.
- Improved image and document context management.
- Additional educational analytics.
- More advanced question-answering capabilities.

## Project Status

Institute360 is an actively developed prototype. Features and functionality may evolve as development and testing continue.

## License

Add your chosen open-source license here if you intend to distribute the project under one.
