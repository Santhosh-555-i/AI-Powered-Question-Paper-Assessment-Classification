# EduMind.AI - Intelligent Assessment Processor

A high-performance RAG-based tool to analyze exam papers (PDF/Images) and classify questions based on Bloom's Taxonomy.

## 🚀 Speed Optimized
- **5-10 Second Analysis:** Uses batch-processing and lean AI prompts.
- **Hybrid OCR:** Supports selectable text PDFs AND scanned image-based documents.
- **Smart RAG:** Pulls context from your provided study materials.

---

## 🛠️ Prerequisites

Before running, ensure you have the following installed on your Windows machine:

1. **Ollama:** [Download here](https://ollama.com/)
   - Run this command in your terminal to get the model:
     ```bash
     ollama run phi3
     ```
2. **Tesseract-OCR:** [Download for Windows](https://github.com/UB-Mannheim/tesseract/wiki)
   - Add `C:\Program Files\Tesseract-OCR` to your System PATH.
3. **Poppler:** [Download for Windows](https://github.com/oschwartz10612/poppler-windows/releases/)
   - Add the `bin` folder to your System PATH. This is required for reading scanned PDFs.

---

## 🏃 How to Run the Program

Follow these steps in **two separate terminals**:

### 1. Start the Backend (API)
```bash
cd backend
.\.venv\Scripts\activate
python main.py
```
*The backend will run on http://localhost:8000*

### 2. Start the Frontend (Website)
```bash
cd frontend
npm run dev
```
*The website will open automatically at http://localhost:5173*

---

## 📖 How to Use
1. **First, Ingest Study Material:** Use the `/ingest` endpoint (or a provided tool) to upload your PDF/TXT textbooks. This builds the RAG memory.
2. **Upload Question Paper:** Drag and drop your exam paper (PDF or JPG) into the website box.
3. **Get Results:** Wait 5-10 seconds to see the Bloom's Taxonomy classification for every question!

---

## 📝 Technologies Used
- **Backend:** FastAPI, LangChain, Ollama (Phi-3), ChromaDB, Pytesseract.
- **Frontend:** React, Vite, Vanilla CSS (Glassmorphism).
- **OCR:** Tesseract-OCR, Poppler.
