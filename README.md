# NLQ Bot (Natural Language Query Bot)

NLQ Bot is a Django-based application that leverages OpenAI's GPT-4o-mini and LangChain (specifically LangGraph) to translate natural language questions into SQL queries. These queries are executed against a configured PostgreSQL database, and the results are returned to the user in plain English.

## Features

- **Natural Language to SQL:** Converts user questions (e.g., "How many users are there?") into syntactically valid SQL queries.
- **SQL Execution:** Safely executes generated queries against a PostgreSQL database.
- **Natural Language Response:** interprets the SQL results and generates a human-readable answer.
- **Web Interface:** Simple and intuitive Django-based web interface for inputting queries.

## Tech Stack

- **Backend Framework:** Django 5.1
- **LLM Integration:** LangChain, LangGraph, OpenAI (GPT-4o-mini)
- **Database:** PostgreSQL
- **Language:** Python 3.10+

## Prerequisites

Before running the application, ensure you have the following:

- **Python 3.10+** installed.
- A **PostgreSQL** database running and accessible.
- An **OpenAI API Key**.

## Configuration

### 1. Database Configuration (`lcconfig.json`)

The application uses a JSON file named `lcconfig.json` to store database connection details. This file should be located in the root directory (where `manage.py` is located) and inside the `nlq_bot` app directory if running locally without the Django project structure, but for this project, place it in the root.

**Note:** The codebase expects `lcconfig.json` to be present.

Example `lcconfig.json`:

```json
{
    "username": "your_db_user",
    "password": "your_db_password",
    "host": "localhost",
    "port": "5432",
    "uri": "postgresql+psycopg2",
    "DB": "your_database_name"
}
```

### 2. Environment Variables

Create a `.env` file in the project root or export the following environment variable:

```bash
OPENAI_API_KEY=your_openai_api_key_here
```

## Installation & Running

### Option 1: Running Locally

1. **Clone the repository:**
   ```bash
   git clone <repository_url>
   cd <repository_folder>
   ```

2. **Install Dependencies:**
   Navigate to the `nlq_bot1` directory (where `requirements.txt` is located) and install the requirements.
   ```bash
   pip install -r nlq_bot1/requirements.txt
   ```

3. **Configure Database & API Key:**
   - Ensure `lcconfig.json` exists in the `nlq_bot1` directory with valid database credentials.
   - Set the `OPENAI_API_KEY` environment variable.

4. **Run Migrations:**
   ```bash
   python nlq_bot1/manage.py migrate
   ```

5. **Start the Development Server:**
   ```bash
   python nlq_bot1/manage.py runserver
   ```

   Access the application at `http://127.0.0.1:8000/`.

### Option 2: Running with Docker

1. **Build the Docker Image:**
   Navigate to the `nlq_bot1` directory where the `Dockerfile` is located.
   ```bash
   cd nlq_bot1
   docker build -t nlq_bot .
   ```

   **Note:** You might need to adjust the Docker context or copy the `nlq_bot` app folder into `nlq_bot1` if it's not picked up, as the `Dockerfile` assumes the project structure is self-contained or the build context includes necessary files.

2. **Run the Container:**
   ```bash
   docker run -p 8000:8000 -e OPENAI_API_KEY=your_key nlq_bot
   ```

## Project Structure

```
.
├── nlq_bot/            # The Django App containing views, models, and logic
│   ├── views.py        # Main logic for LangGraph pipeline
│   ├── forms.py        # Form definition
│   ├── lcconfig.py     # Config loader
│   └── ...
├── nlq_bot1/           # The Django Project root
│   ├── nlq_bot1/       # Project settings
│   ├── manage.py       # Django CLI entry point
│   ├── requirements.txt # Python dependencies
│   ├── Dockerfile      # Docker build instructions
│   └── lcconfig.json   # Database configuration
└── README.md           # This file
```

## How it Works

1. **Input:** User asks a question via the web interface.
2. **Translation:** The question is sent to an OpenAI model (via LangGraph) which generates a SQL query based on the database schema.
3. **Execution:** The SQL query is executed against the configured PostgreSQL database.
4. **Synthesis:** The query result is fed back to the LLM to generate a natural language answer.
5. **Output:** The answer is displayed to the user.
