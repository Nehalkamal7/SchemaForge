# SchemaForge — Text-to-SQL Synthesizer & Execution Profiler

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Hugging%20Face%20Space-111113?style=flat-square&logo=huggingface)](https://huggingface.co/spaces/nehalkamal7/schemaforge-ai)

SchemaForge translates natural language business inquiries into optimized, ANSI-compliant SQL queries grounded in user-provided DDL schemas, combining deterministic linting with generative index profiling.

## Preview

![SchemaForge Preview](docs/screenshot.png)

## Architecture
1. **Schema Context Injection:** Parses table DDL, foreign keys, and constraints to ensure grounded, hallucination-free join conditions.
2. **Client-Side Anti-Pattern Linter:** Inspects generated SQL for performance bottlenecks:
   - Unbounded scans (missing `LIMIT` or aggregate filters).
   - Wildcard projection risks (`SELECT *` invalidating index covers).
   - Unconstrained joins (Cartesian product detection).
3. **Execution Profiling (Gemini 3.8 Flash):** Computes query complexity, explains execution strategy, and provides concrete compound index recommendations.

## Tech Stack
- Modern Responsive Web Engine (Pure JavaScript / HTML5 / CSS3)
- Gemini 3.8 Flash Structured JSON Outputs
- Deployed on Hugging Face Spaces

## Live Demo
Try it interactively: [SchemaForge Live Space](https://huggingface.co/spaces/nehalkamal7/schemaforge-ai)
