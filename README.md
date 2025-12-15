## AI DOCUMENT ASSISTANT (OCR + QUESTION ANSWERING)
This project is an OCR-enabled document assistant built with Streamlit, Tesseract OCR, FAISS vector search, and local LLMs via Ollama.
It extracts text from both digital and scanned PDFs, converts the text into embeddings, stores them in a vector database, and allows users to ask natural-language questions based on the document content.
---
## FEATURES
- Extracts text from digital PDFs using PyPDF2
- Performs OCR on scanned PDFs using Tesseract
- Preprocesses images for better OCR accuracy
- Chunking and embedding using HuggingFace (all-MiniLM-L6-v2)
- Builds a FAISS vector store for similarity search
- Answers questions using local LLMs (Ollama — Mistral)
- Simple Streamlit UI with editable answers
---
## INSTALLATION
### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```
### 2. Create a virtual environment
```bash
python -m venv venv
venv\Scripts\activate # Windows
# or
source venv/bin/activate # Linux / macOS
```
### 3. Install dependencies
```bash
pip install -r requirements.txt
```
---
## SYSTEM REQUIREMENTS
### 1. Install Tesseract OCR
Download and install from:
```text
https://github.com/tesseract-ocr/tesseract
```
Ensure the following path exists (modify in code if different):
```text
C:\Program Files\Tesseract-OCR\tesseract.exe
```
### 2. Install Ollama
Download from:
https://ollama.com
Pull the required model:
```bash
ollama pull mistral
```
Make sure Ollama is running:
```bash
ollama run mistral
```
Run the Streamlit app:
```bash
streamlit run StreamlitApp.py
```
---
## HOW IT WORKS (OVERVIEW)
### 1. PDF Upload
The user uploads one or multiple PDF files through the Streamlit interface.
### 2. Text Extraction
The system attempts:
- Digital text extraction using PyPDF2
- If that fails, OCR extraction using Tesseract
Image preprocessing (grayscale conversion and thresholding) is applied before OCR to improve accuracy.
### 3. Chunking & Embeddings
Extracted text is:
- Split into overlapping chunks
- Converted into embeddings using HuggingFace all-MiniLM-L6-v2
- Stored in a FAISS vector index
### 4. Question Answering
When a query is entered:
- A similarity search retrieves the most relevant chunks
- These chunks are passed to Ollama (Mistral)
- The model generates an answer
The user can optionally edit the generated answer manually.## AI DOCUMENT ASSISTANT (OCR + QUESTION ANSWERING)
This project is an OCR-enabled document assistant built with Streamlit, Tesseract OCR, FAISS vector search, and local LLMs via Ollama.
It extracts text from both digital and scanned PDFs, converts the text into embeddings, stores them in a vector database, and allows users to ask natural-language questions based on the document content.
---
## FEATURES
- Extracts text from digital PDFs using PyPDF2
- Performs OCR on scanned PDFs using Tesseract
- Preprocesses images for better OCR accuracy
- Chunking and embedding using HuggingFace (all-MiniLM-L6-v2)
- Builds a FAISS vector store for similarity search
- Answers questions using local LLMs (Ollama — Mistral)
- Simple Streamlit UI with editable answers
---
## INSTALLATION
### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```
### 2. Create a virtual environment
```bash
python -m venv venv
venv\Scripts\activate # Windows
# or
source venv/bin/activate # Linux / macOS
```
### 3. Install dependencies
```bash
pip install -r requirements.txt
```
---
## SYSTEM REQUIREMENTS
### 1. Install Tesseract OCR
Download and install from:
```text
https://github.com/tesseract-ocr/tesseract
```
Ensure the following path exists (modify in code if different):
```text
C:\Program Files\Tesseract-OCR\tesseract.exe
```
### 2. Install Ollama
Download from:
https://ollama.com
Pull the required model:
```bash
ollama pull mistral
```
Make sure Ollama is running:
```bash
ollama run mistral
```
Run the Streamlit app:
```bash
streamlit run StreamlitApp.py
```
---
## HOW IT WORKS (OVERVIEW)
### 1. PDF Upload
The user uploads one or multiple PDF files through the Streamlit interface.
### 2. Text Extraction
The system attempts:
- Digital text extraction using PyPDF2
- If that fails, OCR extraction using Tesseract
Image preprocessing (grayscale conversion and thresholding) is applied before OCR to improve accuracy.
### 3. Chunking & Embeddings
Extracted text is:
- Split into overlapping chunks
- Converted into embeddings using HuggingFace all-MiniLM-L6-v2
- Stored in a FAISS vector index
### 4. Question Answering
When a query is entered:
- A similarity search retrieves the most relevant chunks
- These chunks are passed to Ollama (Mistral)
- The model generates an answer
The user can optionally edit the generated answer manually.
