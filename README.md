###### **## AI DOCUMENT ASSISTANT (OCR + Question Answering)**

###### 

###### **This project is an OCR-enabled document assistant built with Streamlit, Tesseract OCR, FAISS vector search, and local LLMs via Ollama.**  

###### **It extracts text from both digital and scanned PDFs, converts them into embeddings, stores them in a vector database, and allows you to ask natural-language questions based on the document content.**

###### 

###### **---**

###### 

###### **## FEATURES**

###### 

###### **- Extracts text from digital PDFs using PyPDF2**  

###### **- Performs OCR on scanned PDFs using Tesseract**  

###### **- Preprocesses images for better OCR accuracy**  

###### **- Chunking and embedding using HuggingFace (MiniLM-L6-v2)**  

###### **- Builds a FAISS vector store for similarity search**  

###### **- Answers questions using local LLMs (Ollama — Mistral)**  

###### **- Simple Streamlit UI with editable answers**  

###### 

###### **---**

###### 

###### **## INSTALLATION**

###### 

**### 1. Clone the repository**



**```bash**

**git clone https://github.com/YOUR\_USERNAME/YOUR\_REPO\_NAME.git**



**cd YOUR\_REPO\_NAME**

**```**



**### 2. Create a virtual environment**

**```bash**

**python -m venv venv**

**venv/Scripts/activate # Windows**

**#or**

**source venv/bin/activate # Linux / macOS**

**```**



**### 3. Install dependencies**

**```bash**

**pip install -r requirements.txt**

**```**



**---**



**## SYSTEM REQUIREMENTS**



**### 1. Install Tesseract OCR**  

**Download and install from:**  

**```bash**

**https://github.com/tesseract-ocr/tesseract**  

**```**

**Ensure this path exists (modify in code if different):**  

**```makefile**

**C:\\Program Files\\Tesseract-OCR\\tesseract.exe**

**```**



**### 2. Install Ollama**  

**Download: https://ollama.com**  



**Then pull the model:**  

**```bash**

**ollama pull mistral**

**```**



**Make sure Ollama is running:**  

**```bash**

**ollama run mistral**

**```**



**Run the Streamlit app:**  

**```bash**

**streamlit run StreamlitApp.py**

**```**



**---**



**## HOW IT WORKS (Overview)**



**### 1. PDF Upload**  

**The user uploads one or multiple PDF files through the Streamlit interface.**



**### 2. Text Extraction**  

**The system tries:**  

**- Digital extraction using PyPDF2**  

**- If that fails → OCR extraction via Tesseract**  



**Image preprocessing (grayscale + thresholding) is applied before OCR to improve accuracy.**



**### 3. Chunking \& Embeddings**  

**Extracted text is:**  

**- Split into overlapping chunks**  

**- Converted to embeddings using HuggingFace \*\*all-MiniLM-L6-v2\*\***  

**- Stored in a \*\*FAISS\*\* vector index**  



**### 4. Question Answering**  

**When a query is entered:**  

**- A similarity search retrieves top matching chunks**  

**- These chunks are passed to \*\*OllamaLLM (Mistral)\*\***  

**- The model generates an answer**  



**The user can optionally edit the answer manually.**





