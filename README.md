# HR Policy Assistant – Dual-Mode RAG System

An AI-powered HR Policy Assistant that answers employee queries using information from an HR handbook. It supports **LLM-based Retrieval-Augmented Generation (RAG)** and **Offline Extractive Mode**, providing flexibility with or without an external LLM service.

## Overview

Employee handbooks contain important information about leave policies, work-from-home guidelines, allowances, benefits, and company rules. Finding specific information manually can be time-consuming.

This project simplifies that process by allowing employees to ask questions in natural language and receive relevant answers grounded in the HR handbook.

## Key Features

- **Dual Operating Modes:** Supports LLM RAG and Offline Extractive modes.
- **Document Processing:** Parses the HR handbook into individual policy sections.
- **Intelligent Retrieval:** Uses keyword-based matching and IDF-style scoring to identify relevant sections.
- **Context-Grounded Answers:** Uses retrieved handbook content to generate answers in LLM mode.
- **Section References:** Provides references to relevant handbook sections.
- **Unsupported Query Handling:** Includes refusal mechanisms when sufficient information is unavailable.
- **Flexible LLM Integration:** Supports OpenAI-compatible LLM APIs.

## Operating Modes

### 1. LLM RAG Mode

- Retrieves relevant sections from the HR handbook.
- Passes the retrieved content as context to a Large Language Model.
- Generates context-grounded answers.
- Validates responses and section references.

### 2. Offline Extractive Mode

- Works without an external LLM API.
- Uses keyword-based retrieval with IDF-style scoring.
- Extracts relevant information directly from handbook content.
- Avoids unsupported answers through retrieval and confidence checks.

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Python |
| AI Architecture | Retrieval-Augmented Generation (RAG) |
| LLM Integration | OpenAI-Compatible API |
| Retrieval | Keyword Matching, IDF-Style Scoring |
| Document Processing | Python, Markdown Parsing |
| Testing | Pytest |

## Project Structure

```text
hr-policy-assistant/
│
├── assistant/
│   ├── __init__.py
│   ├── config.py
│   ├── main.py
│   ├── qa.py
│   └── llm.py
│
├── data/
│   ├── generate.py
│   ├── handbook.md
│   └── sample_qa.json
│
├── tests/
│   ├── test_cli.py
│   ├── test_llm.py
│   ├── test_qa.py
│   ├── test_research_set.py
│   └── test_sample.py
│
├── .env.example
├── README.md
└── requirements.txt
```

## Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/hr-policy-assistant.git
cd hr-policy-assistant
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Generate the handbook data**

```bash
python data/generate.py --me your.email@example.com
```

Replace the email with your own email address.

**5. Configure environment variables**

Create a `.env` file and configure your LLM provider if you want to use LLM RAG Mode.

Example:

```env
RAG_MODE=llm
LLM_BASE_URL=your_api_base_url
LLM_MODEL=your_model_name
LLM_API_KEY=your_api_key
```

For Offline Extractive Mode:

```env
RAG_MODE=rules
```

Keep API keys private. Never commit your `.env` file.

## Running the Application

Start the interactive assistant:

```bash
python -m assistant
```

You can now enter HR-related questions through the terminal.

## Example Queries

- How many earned leaves are available?
- What is the work-from-home policy?
- Is there an internet allowance?
- What are the eligibility requirements for employee benefits?

The assistant retrieves relevant handbook information and provides an answer with section references.

## Running Tests

Execute the test suite using:

```bash
python -m pytest -v
```

## Future Improvements

- Semantic search using vector embeddings.
- Hybrid retrieval combining keyword and semantic search.
- Web-based chat interface.
- Support for PDF and DOCX handbooks.
- Advanced retrieval and answer evaluation.

## Author

**Darshan Chavan**

B.E. Artificial Intelligence and Data Science

GitHub: [YOUR_GITHUB_PROFILE](https://github.com/YOUR_USERNAME)

---

*Built as part of the AZ4C Campus Challenge – Level 4.*
