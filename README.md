# HealthBot - AI-Powered Patient Education System

HealthBot is an interactive, stateful AI workflow built with **LangGraph**, **Google Gemini**, and **Tavily Search** to help patients learn about health conditions in plain, accessible language and verify their understanding through a guided comprehension check.

> **Disclaimer:** This project is an educational prototype and is not a substitute for professional medical advice, diagnosis, or treatment.

---

## Key Engineering Highlights

- **10-Node Stateful LangGraph Workflow:** Orchestrates topic intake, domain-filtered medical search, plain-language summarization, comprehension quiz generation, rubric-based grading, and cyclic session resets.
- **Trusted Medical Source Grounding:** Configures `TavilySearchResults` (`search_depth="advanced"`, `max_results=5`) restricted to 9 curated medical domains (`mayoclinic.org`, `webmd.com`, `nih.gov`, `medlineplus.gov`, `healthline.com`, `cdc.gov`, `who.int`, `hopkinsmedicine.org`, `clevelandclinic.org`).
- **5-Tier LLM Fallback Chain:** `invoke_with_fallback` automatically handles rate-limit (`429`), quota, and model-deprecation (`404`) errors by stepping through primary and fallback Gemini models.
- **Comprehension Check & Citation-Backed Grading:** Generates an open-ended comprehension question grounded solely in the summary, evaluates the user's answer with a letter grade (`A`–`F`), and cites 1–2 passages from the summary.
- **Clean Multi-Topic State Reset:** Conditional routing (`route_after_continue`) loops through `reset_state` to wipe prior topic context before starting a new topic.

---

## Project Structure

```text
HealthBot/
├── healthbot.ipynb       # Main LangGraph workflow notebook (with rendered graph diagram)
├── requirements.txt      # Python dependencies
├── config.env.example    # Template for required environment variables
├── .gitignore            # Excludes config.env, virtualenvs, and local artifacts
└── README.md             # Project documentation
```

---

## Architecture & Workflow

```text
START
  |
  v
ask_topic
  |
  v
search_tavily
  |
  v
summarize_results
  |
  v
present_summary
  |
  v
generate_quiz
  |
  v
present_quiz
  |
  v
grade_answer
  |
  v
present_grade
  |
  v
ask_continue
  |
  +---- yes ----> reset_state ----> ask_topic
  |
  +---- no -----------------------> END
```

### Workflow Stages

1. **Topic Selection (`ask_topic`):** Prompts the user for a health topic or medical condition.
2. **Medical Search (`search_tavily`):** Queries Tavily across trusted medical domains for symptoms, causes, and treatment information.
3. **Patient-Friendly Summary (`summarize_results` / `present_summary`):** Synthesizes search results into a supportive, jargon-free 3–4 paragraph explanation covering what the condition is, symptoms/causes, treatment options, and when to consult a doctor.
4. **Comprehension Question (`generate_quiz` / `present_quiz`):** Creates one open-ended question answerable strictly from the summary and collects the user's response.
5. **Answer Evaluation (`grade_answer` / `present_grade`):** Assigns a grade (`A`–`F`) with supportive feedback and direct citations from the summary.
6. **Session Loop (`ask_continue` / `reset_state`):** Lets the user either explore another topic (clearing previous `HealthBotState` fields) or exit cleanly.

---

## Model Fallback Chain

`invoke_with_fallback` iterates through the following models in priority order if rate limits or deprecations occur:

| Priority | Model | Role |
|---|---|---|
| 1 | `gemini-3.5-flash` | Primary |
| 2 | `gemini-3.1-flash-lite` | Fallback 1 |
| 3 | `gemini-3.5-flash-lite` | Fallback 2 |
| 4 | `gemini-3.6-flash` | Fallback 3 |
| 5 | `gemini-3.7-flash` | Fallback 4 |

---

## State Management

`HealthBotState` (`TypedDict`) tracks the full conversation and workflow lifecycle:

- `topic`: Health topic chosen by the user
- `search_results`: Raw results returned by Tavily
- `summary`: 3–4 paragraph patient-friendly summary
- `quiz_question`: Open-ended comprehension question
- `patient_answer`: User's submitted answer
- `grade`: Letter grade (`A`–`F`)
- `feedback`: Grading explanation with summary citations
- `messages`: Message history passed across model invocations
- `continue_session`: Boolean controlling the loop vs. termination branch

---

## Setup & Local Execution

### 1. Clone the repository

```powershell
git clone https://github.com/priyanshuparewa-cmky/HealthBot.git
cd HealthBot
```

### 2. Create a virtual environment & install dependencies

Using `uv` (recommended, Python 3.11+):

```powershell
pip install uv
uv venv --python 3.11
.\.venv\Scripts\Activate.ps1
uv pip install -r requirements.txt
```

Or using standard `venv` and `pip`:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 3. Configure API Keys

Copy `config.env.example` to `config.env` and add your own keys:

```powershell
Copy-Item config.env.example config.env
```

```env
GOOGLE_API_KEY="your-gemini-api-key"
TAVILY_API_KEY="your-tavily-api-key"
```

> `config.env` is listed in `.gitignore` and must never be committed to version control.

### 4. Run the Notebook

```powershell
jupyter notebook healthbot.ipynb
```

Open `healthbot.ipynb` in Jupyter and select **Kernel -> Restart & Run All** to execute the full pipeline from dependency verification through the interactive HealthBot session.

---

## Dependencies

| Package | Purpose |
|---|---|
| `langgraph` | Stateful graph orchestration and conditional routing |
| `langchain` | Core LLM abstractions and message types |
| `langchain-google-genai` | Gemini chat model integration |
| `langchain-community` | Tavily search tool integration |
| `tavily-python` | Tavily web search client |
| `python-dotenv` | Loads environment variables from `config.env` |
| `google-genai` | Google GenAI SDK |
| `ipykernel` | Jupyter Python kernel |
| `notebook` | Jupyter Notebook runtime |

---

**MediTech Solutions — Capstone Project**
