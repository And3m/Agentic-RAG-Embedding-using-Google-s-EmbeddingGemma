# Agentic RAG with Google's EmbeddingGemma

This project demonstrates a Retrieval-Augmented Generation (RAG) system using local models via Ollama. It combines Google's EmbeddingGemma for creating vector embeddings with Llama 3.2 for question answering, all running locally on your machine.

## 🌟 Features

- **100% Local**: No cloud dependencies or API keys required
- **Agentic Architecture**: Uses the Agno framework for intelligent agent behavior
- **Real-time PDF Processing**: Add PDF URLs directly through the web interface
- **Semantic Search**: EmbeddingGemma creates high-quality embeddings for accurate document retrieval
- **Streaming Responses**: Real-time answer generation with streaming output
- **Persistent Knowledge Base**: LanceDB stores embeddings for fast retrieval

## 🏗️ Architecture

The application follows a streamlined architecture:

1. **Document Ingestion**: PDF URLs are processed and converted to text
2. **Embedding Generation**: EmbeddingGemma creates vector representations of document chunks
3. **Vector Storage**: LanceDB stores embeddings for efficient similarity search
4. **Question Processing**: User queries are embedded using the same model
5. **Retrieval**: Relevant document chunks are retrieved based on embedding similarity
6. **Answer Generation**: Llama 3.2 generates answers based on retrieved context

## 🧰 Technology Stack

- **Frontend**: [Streamlit](https://streamlit.io/) - For the web interface
- **AI Framework**: [Agno](https://github.com/agno-agi/agno) - For building agentic applications
- **Embedding Model**: Google's EmbeddingGemma via [Ollama](https://ollama.com/)
- **Language Model**: Llama 3.2 via [Ollama](https://ollama.com/)
- **Vector Database**: [LanceDB](https://lancedb.com/) - For efficient vector storage and retrieval
- **Document Processing**: PyPDF - For PDF text extraction

## 📋 Prerequisites

Before running this project, ensure you have:

1. **Python 3.8+** installed on your system
2. **Ollama** installed and running ([Download Ollama](https://ollama.com/download))
3. Required Ollama models:
   - `embeddinggemma:latest`
   - `llama3.2:latest` (or `llama3.2:1b` or `llama3.2:3b`)

## 🚀 Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd agentic_rag_embedding_gemma
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\Activate.ps1
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Pull required Ollama models**:
   ```bash
   ollama pull embeddinggemma:latest
   ollama pull llama3.2:latest
   ```

## ▶️ Usage

1. **Start the application**:
   ```bash
   streamlit run agentic_rag_embeddinggemma.py
   ```

2. **Access the web interface**:
   Open your browser and navigate to `http://localhost:8501`

3. **Add PDF documents**:
   - Enter a PDF URL in the sidebar input field
   - Click "Add URL" to process and index the document
   - The system will show a success message when processing is complete

4. **Ask questions**:
   - Type your question in the main input field
   - Click "Get Answer" to generate a response based on the indexed documents
   - The answer will appear in the main content area with streaming output

## 📖 How It Works

### Document Processing
1. When you add a PDF URL, the system downloads and processes the document
2. The text is split into chunks for embedding
3. Each chunk is embedded using EmbeddingGemma
4. Embeddings are stored in LanceDB with metadata

### Question Answering
1. Your question is embedded using the same EmbeddingGemma model
2. Similarity search finds the most relevant document chunks
3. Llama 3.2 receives the question and relevant context
4. The model generates an answer based on the context

### Key Components
- **EmbeddingGemma**: Creates embeddings for semantic search
- **LanceDB**: Stores and retrieves vector embeddings efficiently
- **PDFUrlKnowledgeBase**: Manages document loading and processing
- **Agno Agent**: Orchestrates the RAG pipeline and generates answers

## ⚙️ Configuration

### Models
- **Embedding Model**: `embeddinggemma:latest` (768 dimensions)
- **Language Model**: `llama3.2:latest` (can be changed to `llama3.2:1b` or `llama3.2:3b`)

### Vector Database
- **Database**: LanceDB
- **Table Name**: `recipes`
- **Storage Location**: `tmp/lancedb`

## 🧪 Example Workflow

1. Add a PDF about cooking recipes:
   ```
   https://example.com/cooking-recipes.pdf
   ```

2. Ask questions like:
   - "What are the ingredients for chocolate chip cookies?"
   - "How long should I bake the cookies?"
   - "Can I substitute butter with oil in this recipe?"

## 📁 Project Structure

```
agentic_rag_embedding_gemma/
├── agentic_rag_embeddinggemma.py  # Main application
├── requirements.txt               # Python dependencies
├── google.png                     # Google logo
├── ollama.png                     # Ollama logo
├── agno.png                       # Agno logo
├── tmp/
│   └── lancedb/                  # Vector database storage
└── README.md                     # This file
```

## 🔧 Troubleshooting

### Common Issues

1. **Model not found errors**:
   - Ensure Ollama is running: `ollama serve`
   - Pull required models: `ollama pull embeddinggemma:latest` and `ollama pull llama3.2:latest`

2. **Slow response times**:
   - First-time embedding generation takes longer
   - Consider using smaller models like `llama3.2:1b` for faster responses

3. **PDF processing errors**:
   - Ensure the URL points to a valid PDF file
   - Check network connectivity

### Performance Tips

1. **For faster responses**:
   - Use `llama3.2:1b` instead of `llama3.2:latest` (3b)
   - Limit the number of documents in your knowledge base

2. **For better accuracy**:
   - Use high-quality, well-structured PDF documents
   - Ensure documents are in English for best model performance

## 🛡️ Limitations

1. **Local Processing**: All computation happens on your machine, requiring sufficient RAM and CPU
2. **Language Support**: Optimized for English documents
3. **Document Types**: Currently supports only PDF URLs
4. **No Authentication**: Not suitable for production without additional security measures

## 📚 Resources

- [Ollama Documentation](https://github.com/ollama/ollama)
- [Agno Framework](https://github.com/agno-agi/agno)
- [LanceDB Documentation](https://lancedb.com/)
- [Google EmbeddingGemma](https://ai.google.dev/gemma/docs/embeddinggemma)
- [Llama 3.2 Documentation](https://ai.meta.com/research/publications/the-llama-3-herd-of-models/)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Google for the EmbeddingGemma model
- Meta for the Llama 3.2 model
- The Ollama team for making local LLMs accessible
- The Agno team for the agent framework
- The LanceDB team for the vector database