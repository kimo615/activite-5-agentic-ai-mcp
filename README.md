# Activité Pratique N°5 — Agentic AI et MCP (LangChain, LangGraph & MCP)

**Module** : IA Générative Multi-Modale (5 IADADA — EMSI)  
**Encadrant** : Pr. Mohamed YOUSSFI

## Structure complète du dépôt (Parties A, B, C et D)
- **`partie-a-langchain/`** : Agent simple, mémoire (`InMemorySaver`), tools (DuckDuckGo, Tavily, PythonREPL), middlewares (`dynamic_model`, `dynamic_prompt`, `tool_error_handling`, Guardrails, Human-in-the-loop) et Agentic RAG.
- **`partie-b-langgraph/`** : Concepts de base LangGraph, chatbot Agentic RAG (`agentic_rag_graph.py`), configuration **LangGraph Studio** (`langgraph.json`) et interface **Streamlit** (`app_streamlit.py`).
- **`partie-c-mcp/`** : Serveur MCP (`mcp_server.py`, 2 tools, `streamable-http`), client agent LangChain/LangGraph (`mcp_client_agent.py`), test via `npx @modelcontextprotocol/inspector` et workflow **n8n** (`n8n_mcp_workflow.json`).
- **`partie-d-synthese-sav/`** : Travail de synthèse SAV multi-agents (*Imprimante PX-200*) avec orchestrateur **LangGraph**, `agent_documentaire` connecté via MCP à `RAG_multimodal` (`mcp_rag_server.py`), `agent_garantie` (outil local `consulter_garantie`) et interface Streamlit.

## Exécution rapide
```bash
# Installer les dépendances (avec uv ou pip)
pip install langchain langchain-openai langchain-mcp-adapters langgraph "mcp[cli]" streamlit python-dotenv

# Partie C — Serveur + Client MCP
python partie-c-mcp/mcp_server.py
npx @modelcontextprotocol/inspector
python partie-c-mcp/mcp_client_agent.py

# Partie D — Travail de synthèse SAV
python partie-d-synthese-sav/mcp_rag_server.py
python partie-d-synthese-sav/sav_orchestrator_langgraph.py
streamlit run partie-d-synthese-sav/app_streamlit.py
```
