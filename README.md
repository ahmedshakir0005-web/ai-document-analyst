
# AI Document Analyst

An AI-powered document analysis application developed as part of a 13-week AI Engineering and Software Business Programme.

## Project Overview

The goal is to build an application that allows users to upload PDF documents, extract and manage their contents, and progressively introduce AI-powered document analysis capabilities.

The initial version focuses on reliable PDF ingestion, text extraction, metadata management, local storage, and database persistence.

## Current Development Status

**Week 1 — Foundation and Document Processing**

- [x] Development environment setup
- [x] Python project scaffolding
- [x] Dependency management with uv
- [ ] PDF ingestion and text extraction
- [ ] Document metadata and persistence
- [ ] API endpoints and automated tests

## Technology Stack

- Python 3.13
- uv — Python package and project management
- pytest — Automated testing
- Ruff — Linting and formatting
- SQLite — Planned local database
- FastAPI — Planned API layer

## Project Structure

```text
src/ai_document_analyst/   Application source code
tests/                     Automated tests
docs/                      Project documentation
```

## Prerequisites

- Python 3.13
- uv
- Git

## Setup

Clone the repository:

```bash
git clone <repository-url>
cd ai-document-analyst
```

Install dependencies:

```bash
uv sync
```

## Run the Application

```bash
uv run ai-document-analyst
```

## Run Tests

```bash
uv run pytest
```

## Code Quality

Check code with Ruff:

```bash
uv run ruff check .
```

Check formatting:

```bash
uv run ruff format --check .
```

## Development Approach

This project is being developed incrementally, with an emphasis on:

- Clean architecture
- Modular and maintainable code
- Automated testing
- Secure document handling
- Practical AI engineering
