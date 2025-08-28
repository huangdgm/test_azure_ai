# Azure AI RAG Application

This is a Retrieval-Augmented Generation (RAG) application that uses Azure OpenAI and Azure AI Search to provide intelligent responses based on your data.

## Features

- Interactive chat interface for security incident response queries
- RAG integration with Azure AI Search for document retrieval
- Vector search capabilities using Azure OpenAI embeddings
- Conversation history maintenance

## Setup

### Prerequisites

1. Azure OpenAI service with chat and embedding models deployed
2. Azure AI Search service with a search index
3. Python 3.12 or higher

### Environment Variables

Create a `~/.env` file in your home directory with the following variables:

```bash
# Azure OpenAI Configuration
OPEN_AI_ENDPOINT=https://your-resource.openai.azure.com/
OPEN_AI_KEY=your-azure-openai-api-key

# Model Names
CHAT_MODEL=your-chat-model-deployment-name
EMBEDDING_MODEL=your-embedding-model-deployment-name

# Azure AI Search Configuration
SEARCH_ENDPOINT=https://your-search-service.search.windows.net
SEARCH_KEY=your-search-service-api-key
INDEX_NAME=your-search-index-name
```

### Installation

1. Install dependencies:
   ```bash
   uv sync
   ```

2. Run the application:
   ```bash
   python rag-app.py
   ```

## Usage

1. Start the application
2. Enter your questions about security incident response
3. The application will search your indexed documents and provide relevant answers
4. Type 'quit' to exit

## Troubleshooting

### Common Issues

1. **400 Error**: Usually indicates incorrect API parameters or missing environment variables
2. **Authentication Errors**: Check your API keys and endpoints
3. **Model Not Found**: Verify your model deployment names
4. **Azure Search Configuration Errors**: The application will automatically fall back to basic chat if RAG fails

### Azure Search Configuration Issues

If you see errors like "Please assign" or "Azure Search" errors:

1. **Check Role Assignments**: Ensure your Azure OpenAI service has the necessary permissions to access Azure Search
2. **Verify Search Service**: Make sure your Azure AI Search service is running and accessible
3. **Check Index**: Verify that the search index exists and contains data
4. **API Keys**: Ensure the search API key has the correct permissions

### Error Handling

The application now includes:
- Environment variable validation
- Better error messages for API calls
- Graceful handling of conversation errors
- **Automatic fallback**: If RAG functionality fails, the app will use basic chat mode

### RAG Implementation Notes

The current implementation uses:
- `extra_body` parameter for Azure OpenAI extensions
- Automatic fallback to basic chat if RAG is not available
- This ensures the application works even if RAG configuration has issues

## Architecture

The application uses:
- Azure OpenAI for chat completions and embeddings
- Azure AI Search for document retrieval
- Vector search for semantic similarity
- RAG pattern for enhanced responses
