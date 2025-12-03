# Self-Healing Code Execution System (LangGraph + ChromaDB)

This project implements an automated **self-healing system for Python functions**.
The system detects errors during code execution, generates bug reports, fixes the code using an LLM, stores the bug history in a vector database, and retries execution with the patched version.

### What the System Does
1. **Executes any Python function** with given arguments.
2. **Catches errors automatically** and generates a structured bug report.
3. **Uses an LLM to generate a corrected version of the function.**
4. **Patches the function at runtime** and re-runs it.
5. **Stores bug reports in ChromaDB** for future reference.
6. **Updates past bug reports** if similar issues appear again.

### Main Technologies
- **LangGraph** (state machine for error-handling pipeline)
- **LangChain + ChatOpenAI**
- **ChromaDB** (vector memory for bug history)
- **Pydantic** (state modeling)

### Why This Project Matters
It shows the ability to build:
- Automated debugging workflows  
- Dynamic code patching  
- Vector-based memory for error history  
- Multi-step pipelines using LangGraph  

### Note
Running this project requires OpenAI API credits.  
The code is fully implemented but cannot run without valid API keys.
