# PDF Question Answering Assistant

An AI-powered PDF Question Answering application built using **Python, LangChain, Ollama, ChromaDB, and Gradio**.

The application uses Retrieval-Augmented Generation (RAG) to process uploaded PDF documents, retrieve relevant information, and generate context-aware answers using locally running language models.

Unlike cloud-based AI applications, this implementation uses Ollama to run LLMs and embedding models locally, eliminating the need for paid cloud API access.

## Features

- **PDF Upload:** Upload PDF documents through an interactive Gradio interface.
- **Document Processing:** Extracts PDF content and divides it into smaller, overlapping text chunks.
- **Local Embeddings:** Generates document embeddings using locally running Ollama embedding models.
- **Vector Database:** Stores and indexes document embeddings using ChromaDB.
- **Semantic Retrieval:** Finds relevant document sections using similarity-based search.
- **AI-Powered Answers:** Generates context-aware responses using a locally running language model.
- **Local Execution:** Uses Ollama without requiring a cloud LLM API key.
- **Interactive Interface:** Provides a simple web-based interface for asking questions about uploaded documents.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| LLM Framework | LangChain |
| Local Model Runtime | Ollama |
| Language Model | Llama 3.2 (3B) |
| Embedding Model | nomic-embed-text |
| Vector Database | ChromaDB |
| PDF Processing | PyPDFLoader |
| Text Splitting | RecursiveCharacterTextSplitter |
| User Interface | Gradio |

## Prerequisites

Before running the application, ensure you have:

- Python 3.10 or newer.
- Ollama installed on your computer.
- Sufficient RAM and storage for the selected AI models.
- An internet connection for downloading models and dependencies.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd PDF-QA-Bot
```

### 2. Create a Virtual Environment

```powershell
py -m venv .venv
```

### 3. Activate the Virtual Environment

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

Upgrade pip and install the required packages:

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Ollama Configuration

### 1. Install Ollama

Download and install Ollama from:

https://ollama.com/download

### 2. Download the Required Models

Run the following commands in PowerShell or your terminal:

```bash
ollama pull llama3.2:3b
ollama pull nomic-embed-text
```

### 3. Verify Model Installation

```bash
ollama list
```

Make sure both models appear in the installed models list.

Ollama normally runs its local API service at:

```text
http://localhost:11434
```

No IBM watsonx.ai API key or Hugging Face API token is required for these local models.

## Running the Application

Ensure Ollama is running, activate your Python virtual environment, and execute:

```powershell
python app.py
```

Open the Gradio application in your browser:

**http://127.0.0.1:7860/**

### How to Use

1. Open the application in your browser.
2. Upload a PDF document.
3. Enter a question related to the uploaded document.
4. Submit your query.
5. Receive an AI-generated answer based on the retrieved document content.

## How It Works

The application follows a Retrieval-Augmented Generation (RAG) pipeline:

1. **Document Loading:** PyPDFLoader extracts text and metadata from the uploaded PDF.
2. **Text Splitting:** RecursiveCharacterTextSplitter divides the extracted content into smaller, overlapping chunks.
3. **Embedding Generation:** Ollama's `nomic-embed-text` model converts document chunks into numerical vector representations.
4. **Vector Storage:** ChromaDB stores the embeddings and associated document information.
5. **Information Retrieval:** The retriever searches the vector database to find document chunks relevant to the user's question.
6. **Answer Generation:** The retrieved context is passed to the locally running Llama language model, which generates a response through LangChain.

## Project Architecture

```text
                 User
                   |
                   v
           Gradio Web Interface
                   |
                   v
           PDF Document Loader
                   |
                   v
              Text Splitter
                   |
                   v
            Ollama Embeddings
                   |
                   v
                ChromaDB
                   |
                   v
              Document Retriever
                   |
                   v
             LangChain RAG
                   |
                   v
               Ollama LLM
                   |
                   v
            Generated Answer
```

## Project Structure

```text
PDF-QA-Bot/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
│
└── .venv/
```

## Limitations

- Response generation speed depends on available CPU, GPU, and system memory.
- Larger language models require more RAM and storage.
- Answer quality depends on PDF text extraction, chunking, retrieval accuracy, and model performance.
- The application requires local Ollama services to be running.
- If ChromaDB is configured in memory, its vector data will not persist after the application session ends.

## Future Improvements

- Persistent vector database storage.
- Support for multiple document formats.
- Conversation history and contextual follow-up questions.
- Advanced retrieval strategies such as Multi-Query and Parent Document Retrieval.
- Source document references and citations.
- Support for multiple PDF uploads.
- Improved interface and document management.

## License

This project is intended for educational and learning purposes. Add an appropriate open-source license before distributing it publicly.