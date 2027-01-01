
# AI Document Analyst — Architecture

## 1. Project Goal

Build a modular application that accepts PDF documents, extracts their contents, stores document metadata, and progressively introduces AI-powered analysis.

The initial implementation will run locally.

## 2. High-Level Architecture

The application follows a layered architecture.

```text
                 User / Client
                      |
                      v
                 API Layer
                  (FastAPI)
                      |
                      v
               Document Service
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
     PDF Processor  Storage   Repository
      (Extraction)  Adapter   (Data Access)
          |           |           |
          v           v           v
       PDF Text    Local Files  SQLite
       Extraction   Storage    Database
```

## 3. Component Responsibilities

### API Layer
- Exposes HTTP endpoints.
- Accepts document upload requests.
- Returns document information and processing results.
- Handles request validation and HTTP responses.

### Document Service
- Coordinates document processing.
- Connects the API layer with the underlying components.
- Enforces document-processing rules.
- Handles application-level workflows.

### PDF Processor
- Validates PDF input.
- Extracts text and relevant document metadata.
- Reports extraction errors.

### Storage Adapter
- Saves uploaded PDF files locally.
- Retrieves stored documents when required.
- Keeps file-storage operations separate from business logic.

### Document Repository
- Handles database operations.
- Saves and retrieves document metadata.
- Keeps database access separate from application logic.

### SQLite Database
- Stores document records and metadata.
- Provides persistent local data storage.

## 4. Initial Document Processing Workflow

1. A user uploads a PDF through the API.
2. The API validates the incoming request.
3. The Document Service coordinates processing.
4. The PDF Processor extracts text and metadata.
5. The Storage Adapter saves the original PDF.
6. The Document Repository saves document information in SQLite.
7. The API returns a processing result to the user.

## 5. Future Extensions

The architecture should allow future additions without requiring a complete redesign:

- LLM-based document analysis.
- Embeddings and vector search.
- Retrieval-Augmented Generation (RAG).
- Document question answering.
- Background processing.
- Authentication and user management.

These are future extensions, not part of the initial implementation.

## 6. Architectural Principles

- Separation of concerns.
- Modular components.
- Clear interfaces between layers.
- Testable business logic.
- Local-first development.
- Secure handling of uploaded documents.
