# FormSaathi
AI Agent for Simplifying Complex Forms.

## Included prototype
- React + Vite frontend
- FastAPI backend
- Multilingual-ready conversational workflow (English/Telugu)
- Service intent detection for scholarship, income certificate and bank/KYC
- Physical paper-form upload and analysis flow
- Document requirement detection
- Editable conversational field collection
- Filled-form image + printable PDF generation
- Demo mode that works without external LLM/OCR credentials
- Responsive, elderly-friendly UI

## Run backend
```bash
cd backend
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env  # Windows; use cp on macOS/Linux
uvicorn app.main:app --reload --port 8000
```

## Run frontend
```bash
cd frontend
npm install
npm run dev
```
Open the Vite URL, normally http://localhost:5173.

## Demo
1. Start backend and frontend.
2. Click Start with FormSaathi and try “I need a scholarship”.
3. Click Upload a paper form and upload any clear image/PDF. The demo parser maps it to a representative form profile.
4. Fill the detected fields and generate the printable PDF.

## Production extension points
Replace the demo form parser with PaddleOCR/Tesseract + layout detection, connect an LLM/RAG provider, add MongoDB persistence, browser/native speech APIs or BHASHINI, and add authentication/secure object storage.

## Safety
Use only dummy/sample personal documents during demonstrations. Never use real Aadhaar/PAN or other sensitive documents in public demos.
