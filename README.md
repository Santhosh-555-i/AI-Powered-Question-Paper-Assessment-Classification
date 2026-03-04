# AI-Powered-Question-Paper-Assessment-Classification
 This document outlines the plan to generate a comprehensive technical report for the "EduMind.AI" project.

## Goal
To provide a professional, step-by-step documentation of the project's architecture, technologies, and implementation details (specifically LLM and RAG) in a format suitable for senior staff.

## Proposed Structure of the Report

1.  **Executive Summary**: Overview of the project goals and high-level architecture.
2.  **Technology Stack**:
    *   Frontend: React, Vite, Vanilla CSS.
    *   Backend: FastAPI, Python.
    *   AI/ML: Ollama (LLM), LangChain (RAG), ChromaDB (Vector Store), HuggingFace (Embeddings).
    *   Parsing: pdfplumber, Pytesseract (OCR).
3.  **Core Features & Implementation**:
    *   **Intelligent PDF/Image Parsing**: How questions and marks are extracted using regex and OCR fallbacks.
    *   **RAG (Retrieval-Augmented Generation)**: The ingestion pipeline (chunking, embedding, storage) and the retrieval mechanism.
    *   **LLM Hybrid Classification**: The use of Bloom's Taxonomy for question categorization using a local LLM (phi3).
4.  **Step-by-Step Build Process**:
    *   Environment setup.
    *   Backend API development.
    *   Frontend UI/UX design (Glassmorphism).
    *   Integration and performance optimization (Batch processing).
5.  **Conclusion & Future Scope**.

## Artifact Generation
I will generate a high-quality Markdown file (`project_report.md`) in the artifacts directory. This file will be formatted for readability and can be easily converted to PDF by the user (e.g., using "Print to PDF" from a browser or a Markdown editor).

## Verification Plan
*   Review the content to ensure all user requirements are met.
*   Check for technical accuracy based on the discovered codebase.

