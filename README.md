# ΟnΒoard-ΑΙ
An AI-powered onboarding assistant for new AI team members, combining Retrieval-Augmented Generation (RAG) and agentic workflows.

## Overview

ΟnΒoard-ΑΙ aims to simplify technical onboarding by centralizing scattered documentation, clarifying responsibilities, and helping team members manage onboarding tasks.

## Planned Features

- Answer onboarding questions using RAG, with references to source documents.
- Identify relevant contacts and responsible roles.
- Generate and save onboarding checklists for new AI team members.
- Retrieve outstanding tasks and update their status upon explicit request.
- Return Pydantic-validated JSON responses through a FastAPI API.

## Tech Stack

- Python
- FastAPI
- LiteLLM
- Pydantic
- PostgreSQL
- RAG / vector store (TBD)
- Docker

## Architecture

TODO: Add an architecture diagram showing the API, LLM, document retrieval, agent tools and PostgreSQL database.

## Data

The project will use synthetic, non-confidential onboarding documents, fictional member IDs and sample onboarding checklists. No production credentials or real personal data will be used.

## Getting Started

TODO: Add prerequisites, installation instructions, environment variables, database setup and commands to run the application locally or with Docker.

## API Usage

TODO: Document the endpoints, request and response schemas, and example requests.

## Evaluation

TODO: Add at least 10 test cases covering RAG accuracy, contact retrieval, checklist operations, missing information and prompt injection. Report the evaluation score.

## Cost and Performance

- Target cost: below $0.05 per request.
- Target response time: below 15 seconds.
- Actual measurements: TBD.

## Limitations

- Focused on AI team onboarding.
- No actual account provisioning, permission changes or invitation sending.
- Responses depend on available documentation and database records.
- Missing information must not be invented.

## Project Status

Early development / project scoping.
