# multi-rag-backend

**Status: design phase — nothing built yet.**

An auxiliary GenAI backend project exploring RAG over vector, graph, and SQL
retrieval (FastAPI, Chroma/Weaviate, Neo4j, Postgres, MongoDB,
LangChain/LangGraph, LlamaIndex), including a home-grown correctness-eval
harness comparing single-retriever vs. fused multi-RAG answers over the same
underlying facts.

Full architecture, the three planned iterations, and the current list of
open decisions (dataset, LLM provider, and others) live in
`notes/multi-rag-backend_ideas.md` in the parent workspace — this
README will grow into a real project overview once Iteration 1 exists.
