# MCP Chat (course exercise)

This is my completed exercise project from Anthropic's "Introduction to Model Context Protocol" course on Claude Academy. The starter code (CLI chat app, `core/`, `main.py`) comes from the course. My part was implementing the MCP server and client pieces.

It is a learning repo, not a product. The follow-on project, where I apply "MCP: Advanced Topics" to a real integration domain, is [integration-hub-mcp](https://github.com/netanel152/integration-hub-mcp): a C#/.NET MCP server for Dynamics 365 Business Central. Completion badge: https://academy.claude.com/verify/1d8565d433bd823416063a1375757a19

## What I implemented

In `mcp_server.py` (Python MCP SDK, FastMCP, stdio transport):

- Tools: `read_doc_contents` and `edit_document` over an in-memory document store
- Resources: `docs://documents` (list, JSON) and `docs://documents/{doc_id}` (templated, plain text)
- Prompt: `format`, which asks the model to rewrite a document in Markdown using the edit tool

In `mcp_client.py`:

- Session setup over stdio, `list_tools` and `call_tool`
- `list_prompts` and `get_prompt`
- `read_resource` with JSON parsing based on MIME type

The CLI then uses these: `@doc` mentions pull a resource into the query, and `/format` runs the server prompt.

## Prerequisites

- Python 3.10 to 3.13
- Anthropic API Key

## Setup

### Step 1: Configure the environment variables

1. Create or edit the `.env` file in the project root and verify that the following variables are set correctly:

```
ANTHROPIC_API_KEY=""  # Enter your Anthropic API secret key
```

### Step 2: Install dependencies

#### Option 1: Setup with uv (Recommended)

[uv](https://github.com/astral-sh/uv) is a fast Python package installer and resolver.

1. Install uv, if not already installed:

```bash
pip install uv
```

2. Create and activate a virtual environment:

```bash
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:

```bash
uv pip install -e .
```

4. Run the project

```bash
uv run main.py
```

#### Option 2: Setup without uv

1. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

2. Install dependencies, and set `USE_UV=0` in the `.env` file:

```bash
pip install "anthropic<1" python-dotenv prompt-toolkit "mcp[cli]>=1.8.0,<2" "certifi==2026.10.18"
```

3. Run the project

```bash
python main.py
```

## Usage

### Basic Interaction

Simply type your message and press Enter to chat with the model.

### Document Retrieval

Use the @ symbol followed by a document ID to include document content in your query:

```
> Tell me about @deposition.md
```

### Commands

Use the / prefix to execute commands defined in the MCP server:

```
> /format deposition.md
```

Commands will auto-complete when you press Tab.

## Development

### Adding New Documents

Edit the `mcp_server.py` file to add new documents to the `docs` dictionary.

### Linting and Typing Check

There are no lint or type checks implemented.
