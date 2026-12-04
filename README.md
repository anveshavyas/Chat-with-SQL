# SQL Mind: Chat With Your Database

**A Streamlit app that lets anyone ask plain-English questions about a SQL database (SQLite, MySQL, or an uploaded CSV/Excel file) and get real answers, no SQL knowledge required.**

## Problem

Getting answers out of a database usually means knowing its schema and writing SQL. Many people who need the data are not comfortable doing that, and even experienced users lose time inspecting tables before writing a query. SQL Mind removes that step: you ask a question in plain English and a LangChain SQL agent, running on Groq-hosted models, does the schema inspection, query writing and execution for you.

## What it does

- **Natural language to SQL to answer.** Ask questions like *"Show all students with marks above 80"* and get a real answer, not just generated SQL.
- **Schema-aware agent.** Built on LangChain's `create_sql_agent` with a `SQLDatabaseToolkit`: the agent inspects your schema, writes the query, runs it, and explains the result.
- **Agent reasoning view.** Expand the "Agent reasoning" panel to see the step-by-step thought process behind every answer.
- **Multiple data sources:**
  - **SQLite (demo):** point at any local `.db` file.
  - **Upload CSV/Excel:** drop in a `.csv`, `.xlsx`, or `.xls` file and it is instantly loaded into a fresh SQLite table, with column names auto-cleaned to be SQL-safe.
  - **MySQL:** connect directly to a live MySQL database with host/user/password/database fields.
- **Model selection from the sidebar.** Swap models per session without restarting the app, which is useful for trading off speed vs. accuracy on harder queries:
  ```
  llama-3.1-8b-instant
  llama-3.3-70b-versatile
  openai/gpt-oss-120b
  ```
- **Reliability safeguards:**
  - `handle_parsing_errors=True` keeps the agent from crashing on malformed reasoning steps.
  - A `max_iterations` cap prevents runaway loops while still giving the agent room to reason through multi-step queries.
  - A schema explorer in the sidebar shows table names and structure after every successful connection.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Streamlit |
| AI / LLM | LangChain + Groq API (Llama 3.1 / 3.3, GPT-OSS) |
| Agent framework | LangChain `create_sql_agent` (ReAct-style SQL toolkit) |
| Database | SQLAlchemy (SQLite, MySQL via `mysql-connector-python`) |
| File parsing | Pandas + openpyxl |
| Config | python-dotenv |

Key dependencies (from `requirements.txt`):

```
streamlit
langchain
langchain-community
langchain-groq
sqlalchemy
python-dotenv
mysql-connector-python
pandas
openpyxl
```

## Project structure

```
Chat-with-SQL/
├── main.py             # Streamlit UI: chat interface, sidebar, connection flow
├── agent.py            # Builds the LangChain SQL agent (Groq LLM + toolkit)
├── database.py         # SQLite / MySQL connectors + CSV/Excel-to-SQLite loader
├── sqlite.py           # One-off script to seed a sample student.db
├── requirements.txt    # Python dependencies
├── streamlit/
│   └── secrets.toml    # Streamlit secrets (optional, for deployment)
├── .env.example        # Template for local environment variables
├── .gitignore
├── LICENSE
└── README.md
```

A local `.env` file (not committed) holds your API key.

## Setup

### Prerequisites

- Python 3.9+
- A [Groq API key](https://console.groq.com) (free tier available)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/anveshavyas/Chat-with-SQL.git
   cd Chat-with-SQL
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Configure your API key. Create a `.env` file in the project root (or copy `.env.example`):

   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```

   | Variable | Description | Default |
   |---|---|---|
   | `GROQ_API_KEY` | Groq API authentication key | **Required** |

   The key is pre-filled into the sidebar's API key field; you can also paste it there directly.

5. (Optional) Generate the sample SQLite database:

   ```bash
   python sqlite.py
   ```

6. Run the app:

   ```bash
   streamlit run main.py
   ```

   Open [http://localhost:8501](http://localhost:8501) in your browser (or the port Streamlit assigns).

## Usage

### Option 1: SQLite demo

1. Select **SQLite (demo)** in the sidebar.
2. Enter the path to a `.db` file (defaults to `student.db`; run `python sqlite.py` first to generate sample data).
3. Click **Connect**.

### Option 2: Upload your own data

1. Select **Upload CSV/Excel**.
2. Choose a `.csv`, `.xlsx`, or `.xls` file.
3. (Optional) Rename the destination table.
4. Click **Connect**. Your file is loaded into a local SQLite database and is immediately queryable.

### Option 3: MySQL

1. Select **MySQL**.
2. Enter host, username, password, and database name.
3. Click **Connect**.

### Asking questions

Once connected, type any question into the chat box, or click one of the suggested questions. For example:

```
Show all students with marks above 80
What is the average score by class?
List the top 5 records by [your column]
```

Expand **Agent reasoning** under an answer to see the agent's steps. Use **Clear chat** in the sidebar to reset the conversation.

## How it works

1. **Connect.** `database.py` builds a LangChain `SQLDatabase` from a SQLite file path, a MySQL URI (`mysql+mysqlconnector://...`), or an uploaded file. Uploaded CSV/Excel files are read with Pandas, column names are cleaned to SQL-safe identifiers, and the data is written to a table in a local `uploaded.db` SQLite file.
2. **Explore schema.** After a successful connection, the sidebar lists each table and its structure (`get_db_info`).
3. **Build the agent.** `agent.py` creates a Groq chat model (temperature 0 for deterministic SQL) and a `SQLDatabaseToolkit`, then calls `create_sql_agent` with `ZERO_SHOT_REACT_DESCRIPTION`, `handle_parsing_errors=True` and `max_iterations=10`.
4. **Answer.** The agent lists and describes tables, writes a SQL query, runs it, and turns the result into a natural-language answer. A `StreamlitCallbackHandler` streams its intermediate thoughts into the reasoning panel.

```mermaid
flowchart LR
    U[User question] --> A[LangChain SQL agent<br/>Groq LLM]
    A -->|list / describe tables| DB[(SQLite / MySQL /<br/>uploaded file)]
    A -->|run SQL query| DB
    DB --> A
    A --> R[Answer + reasoning steps<br/>in Streamlit chat]
```

## Notes

- **Local-first:** SQLite and uploaded-file databases live entirely on your machine.
- **Groq API:** only your natural-language questions and schema metadata are sent to Groq for inference; no raw database files are uploaded externally.
- **Re-uploading files** overwrites the previous table of the same name in the local SQLite store, so use distinct table names if you want multiple uploaded datasets to coexist.
- Recommended `.gitignore` entries (already covered by the repo's `.gitignore`):

  ```
  venv/
  __pycache__/
  *.pyc
  .env
  ```

- **Disclaimer:** SQL Mind is a developer tool for exploring databases conversationally. Always review generated queries before running them against production data.

## License

MIT. See [LICENSE](LICENSE).
