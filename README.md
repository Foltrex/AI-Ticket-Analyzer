# AI Ticket Analyzer
Async FastAPI service that turns unstructured tickets into validated JSON using local LLM inference (Ollama + grammar-constrained decoding). Zero API cost, privacy-first.

request → FastAPI → pydantic-ai Agent → Ollama → NativeOutput validation → response