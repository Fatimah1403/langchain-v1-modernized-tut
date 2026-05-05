# LangChain v1 Modernized Tutorial

Working notebooks from DeepLearning.AI's "LangChain for LLM Application Development"
course, fully rebuilt for **LangChain v1.x** (2026).

The original course materials use deprecated v0.x APIs (`LLMChain`, 
`ConversationChain`, `RetrievalQA`, `MultiPromptChain`, etc.). This repo 
contains the same lessons rewritten with current primitives:

- Modern LCEL (`prompt | llm | parser`)
- `JsonOutputParser` instead of `StructuredOutputParser`
- `RunnableWithMessageHistory` instead of `ConversationBufferMemory`
- `RunnablePassthrough.assign()` instead of `SequentialChain`
- `langgraph.create_react_agent` instead of `AgentExecutor` + `initialize_agent`

## Notebooks

| File | Topic | What it teaches |
|---|---|---|
| `01-models-prompts.ipynb` | Models & Prompts | Direct LLM calls, prompt templates, output parsers |
| `02-memory.ipynb` | Memory | Buffer, Window, Token, Summary memory (v1 versions) |
| `03-chains.ipynb` | Chains | LLM, Sequential, Router chains using pipe syntax |
| `04-qna-rag.ipynb` | RAG | Embeddings, vector stores, retrieval, all 4 chain types |
| `05-evaluation.ipynb` | Evaluation | Hardcoded + LLM-generated tests, LLM-assisted grading |
| `06-agents.ipynb` | Agents | Tool-calling agent with calculator, Wikipedia, custom date tool |

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Add your OpenAI API key to a `.env` file:

Then open any notebook in VS Code with the venv kernel selected.

## Why this exists

The original course was recorded against LangChain v0.x. After v1.x landed, 
nearly every import in the course breaks. This repo is the v1 translation, 
plus version-aware comments where the syntax differs significantly.

## Author

[Fatimah Hassan](https://github.com/Fatimah1403) — Full-stack developer 
exploring AI integration.