# LangChain Implementation Project

## Overview

This repository contains two comprehensive implementations of LangChain applications, demonstrating fundamental concepts and advanced patterns in building AI-powered systems.

### Project Structure
```
.
├── LangChain/                      # LangChain Quickstart Implementation
│   ├── langchaintutorial.ipynb    # Agents with Tools notebook
│   └── .env                        # Environment variables (API keys)
│
├── RAG/                            # RAG Implementation
│   ├── buildARAG.ipynb            # Retrieval Augmented Generation notebook
│   └── .env                        # Environment variables (API keys)
│
└── README.md                       # This file
```

---

## Notebooks Description

### 1. `langchaintutorial.ipynb` - LangChain Quickstart

**Based on**: [LangChain Quickstart Documentation](https://docs.langchain.com/oss/python/langchain/quickstart)

**Purpose**: Introduction to LangChain fundamentals including agents, tools, and structured outputs.

**Key Concepts Covered**:
- **Agent Creation**: Building intelligent agents that can use tools
- **Custom Tools**: Implementing custom functions as LangChain tools
- **Tool Runtime Context**: Passing runtime context to tools (e.g., user information)
- **Structured Outputs**: Enforcing response schemas using dataclasses
- **Memory/Checkpointing**: Maintaining conversation state across interactions
- **Multi-turn Conversations**: Building stateful chatbots

**Implementation Highlights**:
- Weather forecasting agent with pun-based responses
- Two custom tools: `get_weather_for_location` and `get_user_location`
- Context-aware tool execution using `ToolRuntime`
- Response format validation with structured outputs
- Persistent conversation memory with thread management

---

### 2. `buildARAG.ipynb` - Retrieval Augmented Generation (RAG)

**Based on**: [LangChain RAG Tutorial](https://docs.langchain.com/oss/python/langchain/rag)

**Purpose**: Building a complete RAG system for question-answering over external documents.

**Key Concepts Covered**:
- **Document Loading**: Fetching and parsing web content
- **Text Splitting**: Chunking documents for optimal retrieval
- **Vector Embeddings**: Converting text to semantic vectors
- **Vector Stores**: Storing and searching document embeddings
- **Retrieval Tools**: Creating semantic search capabilities
- **Agent-based RAG**: Combining retrieval with LLM reasoning

**Implementation Highlights**:
- Web scraping from LangChain blog posts
- Recursive character text splitter for document chunking
- HuggingFace embeddings (free, local model)
- In-memory vector store for fast retrieval
- LangGraph ReAct agent with retrieval capabilities
- Multi-step reasoning with tool integration

---

## Architecture

### LangChain Quickstart Architecture

```
User Query
    ↓
Agent (Claude)
    ↓
Tool Selection
    ├─→ get_user_location (retrieves user context)
    └─→ get_weather_for_location (fetches weather data)
    ↓
Structured Response
    └─→ ResponseFormat (punny_response + weather_conditions)
    ↓
Checkpointer (saves conversation state)
```

**Components**:
- **LLM**: Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929`)
- **Tools**: Custom Python functions decorated with `@tool`
- **Memory**: `InMemorySaver` for conversation persistence
- **Output Schema**: Dataclass-based response validation

---

### RAG Implementation Architecture

```
Blog Post URL
    ↓
WebBaseLoader (scrapes content)
    ↓
Text Splitter (chunk_size=1000, overlap=200)
    ↓
HuggingFace Embeddings (all-MiniLM-L6-v2)
    ↓
Vector Store (FAISS-like in-memory)
    ↓
Retriever Tool
    ↓
LangGraph Agent (Claude Haiku)
    ↓
Final Answer
```

**Components**:
- **Document Loader**: `WebBaseLoader` for web scraping
- **Text Splitter**: `RecursiveCharacterTextSplitter`
- **Embeddings**: HuggingFace `sentence-transformers/all-MiniLM-L6-v2` (FREE)
- **Vector Store**: `InMemoryVectorStore`
- **LLM**: Claude 3 Haiku (`claude-3-haiku-20240307`)
- **Agent Framework**: LangGraph with ReAct pattern

---

## Installation & Setup

### Prerequisites

- Python 3.10 or higher
- Virtual environment tool (recommended)
- API Keys:
  - Anthropic API key (for Claude models)
  - Optional: OpenAI API key (if using OpenAI embeddings)

### Step 1: Clone the Repository

```bash
git clone <your-repo-url>
cd <repo-directory>
```

### Step 2: Create Virtual Environment

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# Linux/Mac
python3 -m venv .venv
source .venv/bin/activate
```

### Step 3: Install Dependencies

#### For `langchaintutorial.ipynb`:

```bash
pip install langchain langchain-anthropic langgraph python-dotenv
```

#### For `buildARAG.ipynb`:

```bash
pip install langchain langchain-anthropic langchain-community \
            langchain-text-splitters langchain-huggingface \
            bs4 sentence-transformers python-dotenv
```

#### Complete Installation (both notebooks):

```bash
pip install langchain langchain-anthropic langchain-community \
            langchain-text-splitters langchain-huggingface \
            langgraph bs4 sentence-transformers python-dotenv
```

### Step 4: Configure API Keys

Create a `.env` file in the project root:

```plaintext
# Required for both notebooks
ANTHROPIC_API_KEY=sk-ant-api03-your-anthropic-key-here

# Optional (if using OpenAI embeddings instead of HuggingFace)
OPENAI_API_KEY=sk-proj-your-openai-key-here
```

**How to get API keys**:

1. **Anthropic API Key**:
   - Go to: https://console.anthropic.com/
   - Sign up and add billing information
   - Navigate to "API Keys" and create a new key

2. **OpenAI API Key** (optional):
   - Go to: https://platform.openai.com/
   - Sign up and add billing
   - Navigate to API keys and create one

---

## Running the Code

### Option 1: Jupyter Notebook / VS Code

1. **Open the notebook**:
   ```bash
   jupyter notebook langchaintutorial.ipynb
   # or
   code langchaintutorial.ipynb  # if using VS Code
   ```

2. **Execute cells in order**:
   - Click "Run All" or execute cells sequentially
   - First execution may be slow (downloads models)

### Option 2: Command Line Execution

Convert notebook to Python script:

```bash
# Install nbconvert if needed
pip install nbconvert

# Convert notebook to Python
jupyter nbconvert --to python langchaintutorial.ipynb

# Run the script
python langchaintutorial.py
```

---

## Examples & Screenshots

### LangChain Quickstart - Agent Execution

**Input Query**:
```python
agent.invoke(
    {"messages": [{"role": "user", "content": "what is the weather outside?"}]},
    config={"configurable": {"thread_id": "1"}},
    context=Context(user_id="1")
)
```

![alt_text](img/langchain/langchain1.png)

**Expected Output**:
```python
ResponseFormat(
    punny_response="Well, well, well! Looks like you're basking in the Sunshine State's glory! 
                   It's always sunny in Florida - I guess you could say the weather there is 
                   absolutely *ray*-diant! No need to be *cloud*-y about your day when you've 
                   got such *bright* prospects outside.",
    weather_conditions="It's always sunny in Florida!"
)
```
![alt_text](img/langchain/langchain2.png)


**Agent Reasoning Flow**:
1. Agent receives user query
2. Determines it needs user location → calls `get_user_location` tool
3. Gets location (Florida for user_id="1")
4. Calls `get_weather_for_location` with "Florida"
5. Formats response with puns according to schema

---

### RAG Implementation - Query Execution

![alt_text](img/rag/rag1.png)

![alt_text](img/rag/rag2.png)

![alt_text](img/rag/rag3.png)

**Input Query**:
```python
query = """What is the standard method for Task Decomposition?

Once you get the answer, look up common extensions of that method."""

for event in agent.stream(
    {"messages": [{"role": "user", "content": query}]},
    stream_mode="values",
):
    event["messages"][-1].pretty_print()
```

![alt_text](img/rag/rag4.png)

**Expected Output**:
```
================================ Human Message =================================
What is the standard method for Task Decomposition?
Once you get the answer, look up common extensions of that method.

================================== Ai Message ==================================
Tool Calls:
  blog_post_retriever (call_xyz123)
 Call ID: call_xyz123
  Args:
    query: task decomposition methods

================================= Tool Message =================================
Name: blog_post_retriever

[Retrieved content about Chain of Thought and task decomposition methods...]

================================== Ai Message ==================================
The standard method for Task Decomposition is **Chain of Thought (CoT)** prompting...

Common extensions include:
1. Tree of Thoughts - extends CoT to explore multiple reasoning paths
2. Self-Consistency - samples multiple reasoning paths and aggregates
3. ...
```

![alt_text](img/rag/rag5.png)

**RAG Workflow**:
1. User asks about task decomposition
2. Agent creates search query for retriever tool
3. Vector store retrieves relevant chunks from blog post
4. LLM synthesizes answer from retrieved context
5. Agent performs second search for "extensions"
6. Final answer combines both retrieval results

---

## Code Walkthrough

### LangChain Quickstart - Key Code Sections

#### 1. Tool Definition with Runtime Context

```python
from dataclasses import dataclass
from langchain.tools import tool, ToolRuntime

@dataclass
class Context:
    """Custom runtime context schema."""
    user_id: str

@tool
def get_user_location(runtime: ToolRuntime[Context]) -> str:
    """Retrieve user location based on user ID."""
    user_id = runtime.context.user_id
    return "Florida" if user_id == "1" else "SF"
```

**Why this matters**: Tools can access runtime context (user info, session data) without hardcoding, enabling personalized responses.

---

#### 2. Structured Output Format

```python
from dataclasses import dataclass

@dataclass
class ResponseFormat:
    """Response schema for the agent."""
    punny_response: str  # Always required
    weather_conditions: str | None = None  # Optional
```

**Why this matters**: Ensures LLM responses conform to a specific structure, making downstream processing reliable.

---

#### 3. Agent with Memory

```python
from langgraph.checkpoint.memory import InMemorySaver

checkpointer = InMemorySaver()

agent = create_agent(
    model=model,
    tools=[get_user_location, get_weather_for_location],
    context_schema=Context,
    response_format=ToolStrategy(ResponseFormat),
    checkpointer=checkpointer  # Enables memory
)

# Use thread_id to maintain conversation
config = {"configurable": {"thread_id": "1"}}
```

**Why this matters**: The agent remembers previous turns in the conversation, enabling natural multi-turn dialogue.

---

### RAG Implementation - Key Code Sections

#### 1. Document Loading & Parsing

```python
import bs4
from langchain_community.document_loaders import WebBaseLoader

loader = WebBaseLoader(
    web_paths=("https://lilianweng.github.io/posts/2023-06-23-agent/",),
    bs_kwargs=dict(
        parse_only=bs4.SoupStrainer(
            class_=("post-content", "post-title", "post-header")
        )
    ),
)
docs = loader.load()
```

**Why this matters**: `SoupStrainer` filters HTML to extract only relevant content, reducing noise in the vector store.

---

#### 2. Text Splitting Strategy

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,      # Each chunk max 1000 chars
    chunk_overlap=200,    # 200 char overlap between chunks
    add_start_index=True  # Track original position
)
all_splits = text_splitter.split_documents(docs)
```

**Why this matters**: 
- **chunk_size**: Controls granularity of retrieval
- **chunk_overlap**: Ensures context isn't lost at boundaries
- **Smaller chunks** = more precise retrieval but more storage
- **Larger chunks** = more context but less precision

---

#### 3. Embeddings Selection

```python
from langchain_huggingface import HuggingFaceEmbeddings

# FREE option - runs locally
embeddings = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)
```

**Alternative (paid but higher quality)**:
```python
from langchain_openai import OpenAIEmbeddings

embeddings = OpenAIEmbeddings(
    model="text-embedding-3-small"  # $0.02 per 1M tokens
)
```

**Why this matters**: HuggingFace embeddings are free and run locally, while OpenAI embeddings have better quality but cost money.

---

#### 4. Vector Store & Retriever

```python
from langchain_core.vectorstores import InMemoryVectorStore

vector_store = InMemoryVectorStore(embeddings)
document_ids = vector_store.add_documents(documents=all_splits)

# Convert to retriever
retriever = vector_store.as_retriever()
```

**Why this matters**: The retriever provides semantic search - finding documents by meaning, not just keywords.

---

#### 5. Retriever Tool Creation

```python
from langchain.tools.retriever import create_retriever_tool

retriever_tool = create_retriever_tool(
    retriever,
    name="blog_post_retriever",
    description="Searches and returns excerpts from the Autonomous Agents blog post.",
)
```

**Why this matters**: Wrapping the retriever as a tool allows the agent to decide *when* to search based on the query.

---

#### 6. Agent with RAG

```python
from langgraph.prebuilt import create_react_agent

agent = create_react_agent(
    model,           # Claude Haiku
    tools=[retriever_tool]  # Retrieval capability
)

# Agent can now reason about when to retrieve
agent.stream({"messages": [{"role": "user", "content": query}]})
```

**Why this matters**: The ReAct pattern enables the agent to:
1. Reason about what information it needs
2. Act by calling retrieval tools
3. Observe the results
4. Reason again to synthesize the final answer

---

## Troubleshooting

### Common Issues

#### 1. `NotFoundError: model: claude-3-5-sonnet-20241022`

**Problem**: Model name doesn't exist or your account lacks access.

**Solution**: Use an available model:
```python
# Try these in order:
"claude-3-haiku-20240307"      # Most likely to work
"claude-3-sonnet-20240229"     # Also common
"claude-sonnet-4-5-20250929"   # Latest (may need tier upgrade)
```

---

#### 2. `RateLimitError: insufficient_quota` (OpenAI)

**Problem**: No credits in OpenAI account.

**Solution**: 
- Option A: Add $5 to OpenAI billing
- Option B: Switch to HuggingFace embeddings (FREE):

```python
from langchain_huggingface import HuggingFaceEmbeddings

embeddings = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)
```

---

#### 3. `ImportError: cannot import name 'find_pruneable_heads_and_indices'`

**Problem**: Version incompatibility between `transformers` and `sentence-transformers`.

**Solution**:
```bash
pip install --upgrade transformers sentence-transformers
# Then restart your kernel
```

---

#### 4. `.env` file not loading

**Problem**: API keys not found.

**Solution**:
```python
import os
from dotenv import load_dotenv

# Verify .env is in the right place
load_dotenv()

# Check if keys loaded
print("Anthropic:", "✅" if os.getenv("ANTHROPIC_API_KEY") else "❌")
print("OpenAI:", "✅" if os.getenv("OPENAI_API_KEY") else "❌")
```

Ensure `.env` is in the same directory as your notebook.

---

#### 5. First HuggingFace embedding is slow

**Problem**: Downloads model on first run (~80MB).

**Expected behavior**: 
- First run: 1-2 minutes (downloads model)
- Subsequent runs: Fast (model cached locally)

**Location of cached models**: `~/.cache/huggingface/`

---

## Performance Metrics

### LangChain Quickstart

| Metric | Value |
|--------|-------|
| Average Response Time | ~2-3 seconds |
| Model | Claude Sonnet 4.5 |
| Cost per 1K requests | ~$0.15 (input) + $0.75 (output) |
| Memory Overhead | Minimal (in-memory checkpointer) |

---

### RAG Implementation

| Metric | Value |
|--------|-------|
| Document Chunks | 66 (from blog post) |
| Embedding Model | HuggingFace MiniLM (FREE) |
| Vector Dimensions | 384 |
| Retrieval Time | ~0.1-0.5 seconds |
| LLM Response Time | ~2-4 seconds |
| First-time Setup | 1-2 min (model download) |
| Subsequent Queries | ~3-5 seconds total |

**Cost Analysis**:
- **HuggingFace embeddings**: $0 (runs locally)
- **Claude Haiku**: ~$0.25 per 1M input tokens, ~$1.25 per 1M output tokens
- **Typical query cost**: < $0.01

---

## Learning Outcomes

After completing these notebooks, you will understand:

1. **Agent Architecture**: How LLMs can reason about and use tools
2. **Tool Design**: Creating reusable, context-aware functions
3. **Structured Outputs**: Enforcing response schemas for reliability
4. **Conversation Memory**: Maintaining state across interactions
5. **RAG Fundamentals**: Combining retrieval with generation
6. **Vector Embeddings**: Semantic search vs keyword search
7. **Document Processing**: Chunking strategies and their trade-offs
8. **Agent Workflows**: ReAct pattern for multi-step reasoning
9. **Production Considerations**: Model selection, cost optimization

---

## Additional Resources

### Official Documentation
- [LangChain Documentation](https://python.langchain.com/)
- [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)
- [Anthropic API Docs](https://docs.anthropic.com/)
- [HuggingFace Sentence Transformers](https://www.sbert.net/)

### Related Concepts
- [Retrieval Augmented Generation (RAG)](https://arxiv.org/abs/2005.11401)
- [ReAct: Reasoning and Acting](https://arxiv.org/abs/2210.03629)
- [Chain of Thought Prompting](https://arxiv.org/abs/2201.11903)

### Advanced Topics
- [LangSmith](https://smith.langchain.com/) - Debugging and monitoring
- [Vector Databases](https://www.pinecone.io/learn/vector-database/) - Production-scale storage
- [Prompt Engineering](https://www.promptingguide.ai/) - Optimizing LLM interactions

---
