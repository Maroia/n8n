# n8n
An automated test plan generation workflow using n8n, RAG, LLMs, and Qdrant vector database to analyze software requirements and generate comprehensive test plans for QA engineers.


## Project Overview

This project aims to automate software test plan generation using  **Retrieval-Augmented Generation (RAG)**, and **workflow automation**.

The solution is designed to help Quality Assurance (QA) engineers generate structured test plans based on software requirements and relevant project documentation.

By combining Large Language Models (LLMs) with contextual information retrieved from a vector database, the system aims to improve test planning efficiency, consistency, and requirements coverage.

## Objectives

The main objectives of this project are to:

- Automate test plan generation from software requirements.
- Reduce repetitive manual test planning activities.
- Improve consistency and traceability between requirements and test scenarios.
- Leverage RAG to generate context-aware testing recommendations.
- Explore the integration of AI models into automated QA workflows.

## Technologies

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| RAG | Retrieval of relevant project information |
| Qdrant | Vector database for document embeddings |
| LLMs | AI-powered test plan generation |
| Embedding Models | Conversion of text into vector representations |
| REST APIs | Integration between cloud services |
| GitHub | Version control and project documentation |

## Proposed Architecture

The solution follows a RAG-based architecture consisting of two main workflows.

### 1. Document Processing and Indexing

1. Receive software requirements and project documentation.
2. Extract textual information from documents.
3. Split the extracted content into smaller chunks.
4. Generate vector embeddings using an embedding model.
5. Store the embeddings in Qdrant.

### 2. AI-Powered Test Plan Generation

1. Receive a test planning request from a QA engineer.
2. Convert the request into an embedding.
3. Retrieve relevant documentation from Qdrant.
4. Combine the retrieved context with the user's request.
5. Send the enriched prompt to an LLM.
6. Generate a structured software test plan.

## Expected Output

The generated test plan is intended to include:

- Test objectives
- Testing scope
- Test scenarios
- Test cases
- Preconditions
- Test execution steps
- Expected results
- Requirements traceability

The exact output depends on the available requirements, workflow configuration, and selected AI model.

## Example Use Case: STM32CubeMX

One potential application is generating test plans for embedded software tools such as STM32CubeMX.

For example, a QA engineer could provide requirements related to peripheral configuration, code generation, or connectivity features.

The system would retrieve relevant project information and use an LLM to propose test scenarios covering the specified functionality.

## Getting Started

### Prerequisites

To reproduce the workflow, the following components may be required:

- An n8n instance, either cloud-hosted or self-hosted
- A Qdrant database
- Access to a compatible embedding model
- Access to an LLM through an API
- The exported n8n workflow JSON file

### Installation

1. Clone or download this GitHub repository.
2. Open your n8n instance.
3. Create a new workflow.
4. Select **Import from File**.
5. Import the workflow JSON file.
6. Configure the required API credentials.
7. Update the Qdrant collection and model configurations.
8. Execute the workflow with sample software requirements.

**Note:** API credentials and external services must be configured separately. They are not included in the exported workflow.

## Project Status

**Work in Progress**

The project focuses on experimenting with AI-based test generation, cloud-hosted model integration, document retrieval, and workflow automation.

The architecture and integrations may evolve during development.

## Future Improvements

Potential enhancements include:

- Automatic test case generation from requirements
- Requirement-to-test traceability
- Exporting generated test plans to PDF or Excel
- Improved prompt engineering
- Evaluation of generated test cases
- Integration with software testing and test management tools
- Support for additional requirement document formats

## Author

**Marwa DAY**

Embedded Software and Validation Engineer

Interested in AI Engineering, Agentic AI, workflow automation, and AI-assisted software testing.
