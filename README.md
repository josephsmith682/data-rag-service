# data-rag-service

A full-stack application designed for comprehensive data management, incorporating file storage, voice recording management, and a sophisticated Retrieval-Augmented Generation (RAG) system powered by external services.

This service acts as a central hub for handling multimodal data, allowing users to store files and voice recordings, manage retrieval context, and leverage external tools (such as web search and image filtering) to enhance generated responses.

## Features

*   **File and Voice Storage:** Secure management and storage for uploaded files and voice recordings.
*   **Retrieval-Augmented Generation (RAG):** Core functionality for implementing a RAG system, enabling the generation of context-aware answers based on stored data and external search results.
*   **External Tool Integration:** Seamless integration with external services, including web search tools, Wikipedia image filtering, and other specialized APIs.
*   **User and Data Schema:** Defined schemas for managing user data, file metadata, and query requirements.
*   **Real-time Analytics:** Provides insights and status updates related to service operations and task execution.
*   **API & Routing:** Implements structured routes and service endpoints for managing data and interactions.

## Setup

The setup instructions will depend on the specific deployment environment (e.g., Vercel, local setup).

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/josephsmith682/data-rag-service.git
    cd data-rag-service
    ```

2.  **Install Dependencies:**
    Install necessary dependencies based on the project configuration (e.g., `npm install` or `yarn install`).

3.  **Environment Variables:**
    Set up necessary environment variables (e.g., API keys, service endpoints) as required by the application configuration. Refer to `config_import.ts` for details on configuration loading.

4.  **Run the Application:**
    Start the development or production server. (Specific command details depend on the deployment method, typically involving `wrangler` or a framework-specific start command.)

## Functionality Overview

The service orchestrates the flow between user input, data storage, external tool querying, and the final RAG process. Key components manage:

*   **Data Layer:** Handles persistence for files, voice recordings, and user schemas.
*   **RAG Context Builder:** Processes stored data and external search results to construct the context necessary for generation.
*   **Tool Orchestration:** Manages calls to external tools (e.g., `web_search_tool`, `filter_wikipedia_images`) to enrich the data retrieval process.
*   **Routing and Endpoints:** Manages API access and service communication via `services_routes.ts`.
*   **Real-time Monitoring:** Provides status and analytics for ongoing tasks and endpoint health.