# AI Agent & RAG Automation Workflows using n8n

## Project Overview

This repository contains a collection of AI-powered automation workflows developed using **n8n**. The project demonstrates the integration of AI Agents, Model Context Protocol (MCP), Retrieval-Augmented Generation (RAG), vector databases, and Large Language Models (LLMs).

These workflows are designed to automate tasks, connect AI agents with external tools, process documents, and retrieve relevant information through intelligent conversations.

## Technologies Used

- **n8n** – Workflow automation platform
- **Google Gemini** – Large Language Model
- **MCP (Model Context Protocol)** – AI tool integration
- **GitHub MCP** – GitHub-related tool integration
- **RAG (Retrieval-Augmented Generation)** – Document-based information retrieval
- **Simple Vector Store** – Vector storage and similarity search
- **Embeddings** – Text vector representation
- **PDF Extractor** – Extracting content from PDF documents
- **Simple Memory** – Maintaining conversational context

## Workflows Developed

### 1. N8N MCP Demo

**Description:**

Created an AI Agent workflow using Model Context Protocol (MCP) to connect AI agents with external tools.

**Workflow Components:**
- MCP Chat – Receives user messages.
- AI Agent – Processes user queries and manages responses.
- Google Gemini – Provides language model capabilities.
- Simple Memory – Maintains conversation history.
- MCP Client – Connects the agent with MCP-based tools.

**Working Process:**

1. User enters a query through MCP Chat.
2. The AI Agent receives and processes the request.
3. Google Gemini generates an intelligent response.
4. Simple Memory maintains conversational context.
5. MCP Client provides access to connected tools.

### 2. N8N GitHub MCP

**Description:**

Developed an AI-powered GitHub MCP assistant workflow that integrates MCP capabilities with an AI Agent.

**Workflow Components:**
- MCP Chat
- AI Agent
- Google Gemini
- Simple Memory
- MCP Client

**Working Process:**

1. User submits a request through MCP Chat.
2. AI Agent understands the request.
3. Google Gemini processes the query.
4. MCP Client connects the agent with available GitHub MCP tools.
5. The agent uses connected tools to handle supported requests.

### 3. Agentic RAG Workflow

**Description:**

Developed an Agentic RAG workflow to process PDF documents, generate embeddings, and store document information in a vector store for retrieval.

**Workflow Components:**
- On Form Submission
- Extract from File (PDF)
- Simple Vector Store
- Google Gemini Embeddings
- Default Data Loader

**Working Process:**

1. User submits a PDF document through the form.
2. Extract from File extracts the text content from the PDF.
3. Default Data Loader prepares the document data.
4. Google Gemini Embeddings converts the document content into vector representations.
5. Simple Vector Store stores the document embeddings for future retrieval.

**Execution Result:** Successfully executed the document processing workflow and stored 630 items in the vector store during the recorded execution.

### 4. RAG Retrieve Workflow

**Description:**

Created a conversational RAG workflow that allows users to retrieve relevant information from stored documents using an AI Agent.

**Workflow Components:**
- Chat Trigger
- AI Agent
- Google Gemini
- College Handbook Vector Store
- Simple Memory
- Google Gemini Embeddings

**Working Process:**

1. User submits a question through the chat interface.
2. Chat Trigger initiates the workflow.
3. AI Agent receives and understands the question.
4. The College Handbook vector store retrieves relevant document information.
5. Google Gemini processes the retrieved context.
6. Simple Memory maintains conversation history.
7. The AI Agent generates a relevant response based on the available document information.

## Overall Architecture

The project consists of two major workflow categories:

**1. MCP-Based AI Workflows**
- N8N MCP Demo
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2b6df374-f134-42ab-8381-146a34d1807f" />

- N8N GitHub MCP
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/30e22050-f7fc-45a3-953c-d89f27bb6365" />


**2. RAG-Based AI Workflows**
- Agentic RAG Workflow
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/08fca34a-23d6-44e8-8416-8ced7ca69db1" />

- RAG Retrieve Workflow
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7026ed5a-9ed9-49a1-9c01-5c8318403328" />

The RAG workflows follow a document-processing and retrieval approach, while the MCP workflows focus on connecting AI agents with external tools.

## How to Run

1. Create an account or access an n8n instance.
2. Open the n8n workflow editor.
3. Import the respective workflow JSON files.
4. Configure the required Google Gemini credentials.
5. Configure MCP connections wherever required.
6. Configure the vector store and embedding settings.
7. Execute the workflows and test their functionality.

**Note:** Required credentials and external MCP server configurations must be added before execution.

## Learning Outcomes

Through these workflows, the following concepts were explored:

- Understanding AI Agent architecture.
- Working with Model Context Protocol (MCP).
- Integrating Google Gemini with n8n.
- Building document-processing workflows.
- Understanding Retrieval-Augmented Generation (RAG).
- Generating and storing document embeddings.
- Working with vector databases.
- Implementing conversational memory.
- Connecting AI agents with external tools.
- Designing automated AI workflows.

## Conclusion

This project provided practical experience in developing AI-powered automation workflows using n8n. It helped explore MCP integration, AI Agents, document processing, vector storage, embeddings, and Retrieval-Augmented Generation.

The workflows demonstrate how different AI components can be integrated to build intelligent automation and document-based question-answering systems.

---

**Project Category:** Artificial Intelligence | AI Agents | Workflow Automation | RAG | MCP

**Platform:** n8n

**Status:** Workflows Developed and Tested
