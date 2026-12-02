# Sports Knowledge Assistant AI

## Overview

Sports Knowledge Assistant AI is an AI-powered question-answering application designed to provide information and insights about sports-related topics using Large Language Models (LLMs) and Retrieval-Augmented Generation (RAG).

The application uses Ollama to run locally hosted language models and Open WebUI to provide an interactive interface for users to ask questions and interact with the AI assistant.

Users can upload sports-related documents, such as PDFs and text files, and ask questions based on their content.

## Key Features

- AI-powered sports question answering.
- Local execution of LLMs using Ollama.
- Interactive chat interface through Open WebUI.
- Document upload and retrieval capabilities.
- Docker-based deployment and service management.
- Persistent storage for models, uploaded documents and application data.

## Technologies Used

- **Ollama:** Runs locally hosted Large Language Models.
- **Open WebUI:** Provides the user interface for interacting with AI models.
- **Docker:** Containerizes the application services.
- **Docker Compose:** Manages and connects the application containers.
- **Llama 3 and Llama 3.1:** Language models used by the application.

## Architecture

The application consists of two main services:

1. **Ollama:** Hosts and runs the selected Llama language models.
2. **Open WebUI:** Provides the chat interface and document-based question-answering functionality.

Docker Compose manages both services and connects Open WebUI to Ollama.

## Setup and Execution

### Prerequisites

- Docker Desktop
- Docker Compose

### Run the Application

1. Clone this repository:

   `git clone <YOUR-GITHUB-REPOSITORY-URL>`

2. Navigate to the project directory:

   `cd Sports-Knowledge-Assistant-AI`

3. Start the application:

   `docker compose up -d`

4. Open your browser and visit:

   `http://localhost:3000`

5. Sign in to Open WebUI and select an available Ollama model.

**Note:** The first-time setup requires downloading the desired language model through Ollama. Uploaded documents and model data are stored in Docker volumes and are not included in this repository.

## Learning Outcomes

- Understanding containerization using Docker.
- Deploying and managing multiple services using Docker Compose.
- Working with locally hosted Large Language Models.
- Exploring Retrieval-Augmented Generation (RAG).
- Integrating an AI model with an interactive web interface.

## Future Improvements

- Expand the sports knowledge base with additional documents.
- Improve document retrieval and response accuracy.
- Explore additional sports-specific datasets and language models.
- Enhance the user interface and application functionality.