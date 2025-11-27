# 🏥 Medical Chatbot with RAG

An AI chatbot that answers medical questions by searching through medical documents. Built this to learn about deploying ML applications to production with proper CI/CD practices.

## What This Does

Ask the chatbot a medical question, and it searches through uploaded PDF documents to find relevant information, then uses that context to generate a helpful answer. Think of it as a smart search that can also explain things.

## Why I Built This

Wanted to get hands-on experience with:
- Building a complete RAG (Retrieval-Augmented Generation) system from scratch
- Setting up proper MLOps workflows with Jenkins and AWS
- Working with vector databases and embeddings
- Deploying ML apps to production environments

## What's Inside

- Simple Flask web interface where you can chat with the bot
- PDF processing that breaks documents into searchable chunks
- Vector search using FAISS to find relevant information quickly
- Mistral-7B language model for generating responses
- Automated deployment pipeline with security scanning
- Docker containerization for consistent deployments

## Tech Stack

**Core:**
- Python 3.10
- Flask for the web interface
- LangChain for orchestrating the RAG pipeline

**AI/ML:**
- Mistral-7B (via HuggingFace API) for text generation
- sentence-transformers for converting text to embeddings
- FAISS for vector similarity search

**Deployment:**
- Docker for packaging everything up
- Jenkins for automated builds and deployments
- AWS ECR for storing container images
- AWS App Runner for hosting the application
- Trivy for scanning Docker images for vulnerabilities

## Project Structure

```
├── app/
│   ├── application.py          # Main Flask app
│   ├── components/
│   │   ├── pdf_loader.py       # Loads and chunks PDFs
│   │   ├── embeddings.py       # Handles embedding model
│   │   ├── vector_store.py     # FAISS database operations
│   │   ├── llm.py              # Language model setup
│   │   └── retriever.py        # Ties everything together
│   ├── common/
│   │   ├── logger.py           # Logging setup
│   │   └── custom_exception.py # Error handling
│   └── config/
│       └── config.py           # All configuration in one place
├── data/                        # Put your PDFs here
├── Dockerfile                   # Container definition
├── Jenkinsfile                  # CI/CD pipeline
└── requirements.txt             # Python dependencies
```

## Running Locally

**Quick Start:**

```bash
# Clone it
git clone https://github.com/sanjay-suthraye/RAG-MEDICAL-CHATBOT.git
cd RAG-MEDICAL-CHATBOT

# Set up your HuggingFace token
echo "HF_TOKEN=your_huggingface_token" > .env

# Install everything
pip install -e .

# Put some PDFs in the data/ folder, then build the vector database
python app/components/data_loader.py

# Fire it up
python app/application.py
```

Now open `http://localhost:5000` and start chatting.

**Using Docker:**

```bash
docker build -t medical-chatbot .
docker run -p 5000:5000 -e HF_TOKEN=your_token medical-chatbot
```

## The Deployment Pipeline

Set up Jenkins to automatically handle deployments whenever I push to main:

1. Grabs the latest code from GitHub
2. Builds a Docker image
3. Runs Trivy to scan for security issues
4. Pushes the image to AWS ECR
5. Triggers a deployment on AWS App Runner

Everything's automated - just push and it goes live.

## ⚙️ Configuration

Key parameters in `app/config/config.py`:
- `HUGGINGFACE_REPO_ID`: LLM model identifier
- `CHUNK_SIZE`: Text chunk size (default: 500)
- `CHUNK_OVERLAP`: Chunk overlap (default: 50)
- `DB_FAISS_PATH`: Vector store location

## How It Works

1. **Preparation**: Drop medical PDFs into the data folder, run the loader script to chunk them up and create embeddings
2. **Storage**: All those embeddings get stored in a FAISS vector database for quick searching
3. **Chat Time**: When you ask a question, it gets converted to an embedding too
4. **Search**: The system finds the most relevant document chunks based on similarity
5. **Generate**: Those chunks plus your question get sent to the language model
6. **Answer**: The model reads the context and generates a concise answer (kept to 2-3 lines)

## 🔒 Security

- Trivy scanning integrated in CI/CD
- Environment-based credential management
- Docker security best practices
- No sensitive data in codebase

## 👤 Author

**Sanjay**  
Data Scientist | AI/ML Enthusiast

## 📝 License

This project is open source and available for educational purposes.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

---

⭐ **Star this repo** if you find it helpful!
