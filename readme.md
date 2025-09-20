## **RAG(Retrieval-augmented generation (RAG))**
- Retrieval-Augmented Generation (RAG) is a technique that enhances the capabilities of large language models (LLMs) by integrating external knowledge retrieval. It works by retrieving relevant information from databases or documents and then using it to generate better responses

### Kenya Constitution RAG Assistant
- This project is an AI-powered Retrieval-Augmented Generation (RAG) assistant for answering questions about the Constitution of Kenya (2010). It uses Gradio for the user interface, Mistral AI for embeddings and chat completion, FAISS for similarity search, and PyPDF2 for PDF parsing.

### Features
- Loads and chunks the Constitution PDF for efficient retrieval.
- Builds a FAISS index of text embeddings for fast similarity search.
- Uses Mistral AI to generate answers based on retrieved context.
- Provides a simple Gradio web interface for user interaction.

### How It Works
#### PDF Loading & Chunking
- The PDF is read and split into large text chunks (10,000 characters each) for efficient processing.

#### Embedding & Indexing
- Each chunk is converted into an embedding using Mistral’s API.
-All embeddings are stored in a FAISS index for similarity search.

#### Query Handling
- User questions are embedded and compared to the indexed chunks.
- The most relevant chunks are retrieved and used as context for Mistral’s chat model.

#### Gradio Interface
- Users interact via a web UI, entering questions and receiving answers.

### Main Dependencies
- **gradio**: For building the web interface.
- **numpy**: For numerical operations.
- **faiss**: For similarity search.
- **dotenv**: For loading API keys.
- **mistralai**: For embeddings and chat completion.
- **PyPDF2**: For PDF parsing.