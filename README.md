# Doc Vision 🔍
### Offline Document Question Answering with OCR + Hybrid Retrieval

Doc Vision is an offline, privacy-first document assistant that lets you ask 
natural-language questions over scanned or digital PDFs — no internet, no API 
keys, no data leaving your machine.

Built with Tesseract OCR, a hybrid TF-IDF + FAISS retrieval pipeline, and a 
locally running LLM via Ollama.

---

## Why Doc Vision?

Most document QA tools either require cloud APIs (privacy risk) or fail on 
scanned/noisy PDFs. Doc Vision solves both:

- Works **fully offline** — LLM runs locally via Ollama
- Handles **scanned PDFs** through OCR with image preprocessing
- Uses a **hybrid retrieval approach** (TF-IDF + embeddings) designed 
  specifically for OCR-noisy text where pure semantic search underperforms

---

## Architecture
```
PDF Upload
    │
    ▼
┌─────────────────────────────────┐
│         Text Extraction         │
│  PyPDF2 (digital) → fallback    │
│  Tesseract OCR (scanned)        │
│  + image preprocessing          │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│      Chunking & Indexing        │
│  Overlapping text chunks        │
│  ├── TF-IDF index (keyword)     │
│  └── FAISS index (semantic)     │
│      via all-MiniLM-L6-v2       │
└────────────────┬────────────────┘
                 │
          User Query
                 │
                 ▼
┌─────────────────────────────────┐
│       Hybrid Retrieval          │
│  TF-IDF score + semantic score  │
│  → merged & ranked chunks       │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│     Local LLM (Ollama/Mistral)  │
│  Context-grounded answer        │
│  with source + page metadata    │
└─────────────────────────────────┘
```

---

## Features

- **Dual extraction**: Digital PDF text via PyPDF2; scanned PDFs via Tesseract 
  OCR with grayscale + threshold preprocessing
- **Hybrid retrieval**: TF-IDF preserves document-specific keyword importance 
  (critical for OCR noise); FAISS handles semantic similarity — combined for 
  better precision than either alone
- **Source-aware answers**: Every answer is grounded in specific document chunks 
  with page-level metadata
- **Fully offline**: LLM runs locally via Ollama — no data sent externally
- **Editable outputs**: Users can manually refine generated answers in the UI

---

## Tech Stack

| Component         | Technology                        |
|-------------------|-----------------------------------|
| UI                | Streamlit                         |
| OCR               | Tesseract + Pillow (preprocessing)|
| PDF parsing       | PyPDF2                            |
| Embeddings        | HuggingFace all-MiniLM-L6-v2      |
| Vector search     | FAISS (IndexFlatL2)               |
| Keyword retrieval | Scikit-learn TF-IDF               |
| LLM               | Ollama (Mistral, local)           |

---

## Why Hybrid Retrieval (TF-IDF + FAISS)?

Pure embedding-based search struggles on OCR output because:
- OCR noise corrupts rare but important terms (e.g., names, IDs, serial numbers)
- Embeddings smooth over these into generic semantic space
- TF-IDF explicitly weights document-specific rare terms

The hybrid approach uses TF-IDF to catch exact/rare keyword matches and FAISS 
for semantic context — merged before passing to the LLM.

---

## Installation

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/doc-vision.git
cd doc-vision
```

### 2. Set up virtual environment
```bash
python -m venv venv
source venv/bin/activate        # Linux/macOS
venv\Scripts\activate           # Windows
```

### 3. Install Python dependencies
```bash
pip install -r requirements.txt
```

### 4. Install Tesseract OCR
Download from: https://github.com/tesseract-ocr/tesseract

> Windows users: ensure Tesseract is installed at  
> `C:\Program Files\Tesseract-OCR\tesseract.exe`  
> (modify the path in code if different)

### 5. Install and run Ollama
Download from: https://ollama.com
```bash
ollama pull mistral
ollama run mistral
```

### 6. Run the app
```bash
streamlit run StreamlitApp.py
```

---

## Usage

1. Upload one or more PDF files (digital or scanned)
2. Wait for processing — text extraction, chunking, and indexing happen 
   automatically
3. Type your question in the input box
4. Get a grounded answer with source document and page references
5. Optionally edit the answer directly in the UI

---

## Limitations

- OCR accuracy depends on scan quality — very low-res or skewed scans may 
  produce poor results
- Local LLM (Mistral via Ollama) requires ~4GB RAM minimum
- Currently tested on English-language documents only
