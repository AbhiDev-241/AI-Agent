# Gemini Research & Calculation Agent 🤖

A Python-based AI agent powered by **Google Gemini API** that can understand user goals, decide when to use tools, perform mathematical calculations, search a local knowledge base, and maintain execution history using SQLite.

This project demonstrates the fundamentals of building an AI agent with **LLM tool calling, multi-step execution, persistent state management, and basic evaluation**.

---

## 🚀 Features

- **Google Gemini Integration:** Uses the Gemini API to understand user requests and decide which tools are needed.
- **Intelligent Tool Calling:** Automatically selects and executes available Python tools.
- **Safe Mathematical Calculator:** Performs arithmetic operations using Python AST parsing without using `eval()`.
- **Local Knowledge Base Search:** Searches locally stored technical notes using keyword matching.
- **Multi-Step Agent Loop:** Supports multiple model and tool interactions to complete a task.
- **Execution Guardrails:** Includes a configurable step limit and duplicate tool-call protection.
- **SQLite State Management:** Stores run IDs, user goals, execution steps, tool inputs, outputs, status, and final answers.
- **Unit Testing:** Includes tests for calculator functionality, knowledge-base search, and SQLite persistence.
- **Evaluation Script:** Provides optional live evaluation cases using the Gemini API.

---

## 🧠 Project Architecture

The agent follows a tool-calling architecture in which Gemini decides whether to respond directly or request a local tool.

```mermaid
flowchart TD
    A["User Goal"] --> B["Google Gemini API"]
    B --> C{"Tool Required?"}
    C -->|Yes| D["Tool Router"]
    C -->|No| H["Final Response"]
    D --> E["Safe Calculator"]
    D --> F["Local Knowledge Base"]
    E --> G["Tool Result"]
    F --> G
    G --> I["Send Result to Gemini"]
    I --> B
    B --> H
    D -.-> J[("SQLite Database")]
    B -.-> J
```

### How the Agent Works

1. The user submits a goal or question.
2. The agent sends the request and available tool declarations to Gemini.
3. Gemini decides whether a tool is required.
4. If a tool is requested, the local tool router identifies and executes it.
5. The tool output is returned to Gemini.
6. Gemini can request another tool or generate the final response.
7. The agent saves execution details and status in SQLite.
8. The process stops when a final response is generated or the maximum step limit is reached.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Gemini API | AI model and tool-calling capabilities |
| Google Gen AI SDK | Communication with Gemini |
| SQLite | Persistent execution-state storage |
| Python AST | Safe mathematical expression parsing |
| python-dotenv | Environment variable management |
| Pytest | Unit testing |
| JSON | Tool arguments and execution results |

---

## 📂 Project Structure

```text
gemini-research-agent/
│
├── agent.py
│   └── Main AI agent, tool definitions, execution loop,
│       calculator, knowledge-base search, and SQLite storage
│
├── evals.py
│   └── Optional live evaluation script
│
├── requirements.txt
│   └── Required Python packages
│
├── .env.example
│   └── Example environment configuration
│
├── .gitignore
│   └── Files excluded from Git
│
├── LICENSE
│   └── MIT License
│
├── README.md
│   └── Project documentation
│
└── tests/
    └── test_tools.py
        └── Unit tests for tools and database operations
```

---

## ⚙️ Requirements

Before running this project, make sure you have:

- Python 3.10 or newer
- A Google AI Studio API key
- Git
- Internet connection for Gemini API requests

---

## 📥 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/gemini-research-agent.git
```

Navigate to the project directory:

```bash
cd gemini-research-agent
```

Replace `YOUR_USERNAME` with your GitHub username.

### Step 2: Create a Virtual Environment

**Windows:**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Step 3: Install Dependencies

```bash
python -m pip install -r requirements.txt
```

The required packages are:

```text
google-genai>=1.0.0
python-dotenv>=1.0.0
pytest>=8.0.0
```

### Step 4: Get Your Google Gemini API Key

1. Visit [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Sign in with your Google account.
3. Create an API key.
4. Copy the generated API key.

### Step 5: Configure Environment Variables

Create a `.env` file from the example configuration.

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

**Linux / macOS:**

```bash
cp .env.example .env
```

Open `.env` and add your API key:

```dotenv
GEMINI_API_KEY=your_real_api_key
GEMINI_MODEL=gemini-2.5-flash
AGENT_DB_PATH=agent_state.db
```

**Important:** Replace `your_real_api_key` with your actual Gemini API key.

Never upload your `.env` file or API key to GitHub.

---

## ▶️ Running the Agent

### Run the Default Demonstration

```bash
python agent.py
```

The default demonstration asks the agent to search its knowledge base for information about agent loops and calculate:

```text
(48 * 12) + 150
```

### Run with a Custom Goal

```bash
python agent.py "Search the knowledge base for evaluation and calculate (19 * 23) + 7."
```

### Set the Maximum Execution Steps

```bash
python agent.py "Explain agent state and calculate 12 ** 3" --max-steps 4
```

The maximum number of steps can be configured between 1 and 20.

### Set a Custom Run ID

```bash
python agent.py "Calculate 100 * 25" --run-id my-first-run
```

Each execution prints a JSON result containing:

- Run ID
- Execution status
- Final answer
- Tool execution history

---

## 🔧 Available Agent Tools

The project currently provides two local tools.

### 1. `calculate_math`

A mathematical calculator that supports basic arithmetic operations.

Supported operations:

- Addition (`+`)
- Subtraction (`-`)
- Multiplication (`*`)
- Division (`/`)
- Exponentiation (`**`)
- Modulo (`%`)
- Unary positive and negative operators

**Example:**

```python
calculate_math("(48 * 12) + 150")
```

Output:

```text
726
```

**Safety:** The calculator parses expressions using Python's Abstract Syntax Tree (AST). It does not use `eval()`, and it rejects unsupported expressions, excessive exponent values, and excessively large results.

### 2. `search_knowledge_base`

Searches a small local knowledge base containing technical notes.

Current knowledge-base topics:

- Agent loops
- Agent evaluation
- State management

**Example:**

```python
search_knowledge_base("agent loops")
```

The tool returns matching local knowledge-base entries.

**Note:** This is a simple keyword-based search, not an internet search engine, vector database, or full Retrieval-Augmented Generation (RAG) system.

---

## 💾 SQLite State Management

The project uses SQLite to maintain a persistent record of agent executions.

The default database file is:

```text
agent_state.db
```

The `runs` table stores:

| Field | Description |
|---|---|
| `run_id` | Unique identifier for an execution |
| `goal` | User's submitted goal |
| `status` | Current or final execution status |
| `steps_json` | Recorded tool execution steps |
| `answer` | Final agent response |
| `updated_at` | Last state update timestamp |

The implementation includes:

- `init_db()` – Creates the database and table.
- `save_state()` – Saves or updates execution information.
- `get_run()` – Retrieves a stored execution by its run ID.

SQLite allows execution history to remain available after the Python process finishes. The current implementation records runs but does not resume interrupted runs.

---

## 🧪 Running Unit Tests

The project includes unit tests using Pytest.

Run:

```bash
pytest -q
```

The tests cover:

- Basic mathematical calculations
- Rejection of unsafe or invalid expressions
- Local knowledge-base search
- Handling of queries with no matching records
- SQLite state storage and retrieval

**Note:** These unit tests do not call the Gemini API and do not require a Gemini API key.

---

## 📊 Live Agent Evaluation

The project includes an optional evaluation script:

```bash
python evals.py
```

The evaluation script sends test prompts to Gemini and checks:

- Whether the expected tools were called
- Whether the execution completed successfully
- Whether the final response contains expected terms

Current evaluation cases include:

1. Mathematical calculation combined with knowledge-base search.
2. Searching for persistent execution-state information.

Example output format:

```text
PASS: math_and_kb
PASS: state_search

Result: 2/2 evaluations passed.
```

The actual results depend on the Gemini API response.

**Important:** Live evaluation makes API requests and may consume API quota. The evaluation script is a basic demonstration, not a statistically rigorous benchmark.

---

## 🔐 Security and Best Practices

- Keep your Gemini API key inside `.env`.
- Never commit credentials or private configuration files.
- Use the provided `.gitignore` file.
- The calculator does not use unrestricted `eval()`.
- Tool execution is restricted to the functions registered in the local tool router.
- The agent has a configurable execution-step limit.
- Duplicate identical tool calls are blocked within a run.

Do not expose this demonstration project as a public production API without adding authentication, rate limiting, monitoring, and stronger execution isolation.

---

## ⚠️ Current Limitations

This project is an educational demonstration of an AI agent architecture.

Current limitations include:

- No public internet browsing or web-search functionality.
- The local knowledge base contains only a few demonstration notes.
- Knowledge retrieval uses keyword matching rather than semantic search.
- SQLite stores execution history but does not resume interrupted runs.
- Duplicate-call protection operates within an individual run.
- Evaluation checks are basic and may be affected by changes in model responses.
- Gemini can generate incorrect information, so important outputs should be verified.

---

## 🔮 Future Improvements

Possible improvements for future versions:

- Integrate a real web-search API.
- Implement document-based Retrieval-Augmented Generation (RAG).
- Add vector database support for semantic knowledge retrieval.
- Introduce Pydantic models for structured tool validation.
- Add more tools for research, data analysis, and automation.
- Implement resumable execution checkpoints.
- Add token usage, latency, and execution-cost tracking.
- Build a FastAPI backend.
- Develop a web-based user interface.
- Add more comprehensive agent evaluation and regression tests.

---

## 🎯 Learning Objectives

This project demonstrates practical concepts involved in building AI agents:

- Understanding LLM-based agents.
- Working with the Google Gemini API.
- Implementing function and tool calling.
- Building multi-step agent execution loops.
- Integrating Python functions with an LLM.
- Implementing safe mathematical expression parsing.
- Managing persistent state with SQLite.
- Writing unit tests and basic evaluation scripts.
- Applying execution limits and duplicate-call protection.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

To contribute:

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Run the unit tests.
5. Submit a pull request.

---

## 📄 License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

GitHub : https://github.com/AbhiDev-241/AI-Agent

⭐ If you find this project useful, consider giving the repository a star!
