<h1 align="center">Healthcare RAG Chatbot</h1>

<p align="center">
  A notebook-based retrieval-augmented generation prototype that answers questions
  using a medical encyclopedia as its reference corpus.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-RAG%20prototype-blue?style=for-the-badge" alt="RAG prototype">
  <img src="https://img.shields.io/badge/Interface-Gradio-orange?style=for-the-badge" alt="Gradio interface">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License">
</p>

---

> **Technical report:** [Read the Healthcare RAG Chatbot technical report (PDF)](Technical-Report.pdf) | [View the editable report](Technical-Report.html)

> **Educational prototype only.** This chatbot is not a doctor, does not diagnose or prescribe, and is not for emergencies. Generated answers can be incomplete or incorrect. Consult a qualified healthcare professional for medical advice.

## How it works

1. Loads pages from `Medical-Encyclopedia.pdf`.
2. Splits extracted text into overlapping chunks (2,500 characters, with 250 characters of overlap).
3. Embeds the chunks with `neuml/pubmedbert-base-embeddings`.
4. Stores vectors in a local in-memory Qdrant collection using cosine similarity.
5. Retrieves relevant chunks for a question and sends them with the question to Groq's hosted `llama-3.3-70b-versatile` model.
6. Displays the generated response in a Gradio interface.

The notebook also saves and reloads chunk and vector data in `medical_encyclopedia.json`. The index is rebuilt in memory when the notebook runs; Qdrant is not configured as a persistent database.

## Run locally

### Requirements

- Python 3.10 or later
- A Groq API key
- Internet access to download Python dependencies, the embedding model, and to call Groq

### Setup

From the project directory, create and activate a virtual environment, then install dependencies:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

In PowerShell, set the API key for the current terminal session:

```powershell
$env:GROQ_API_KEY = "your-groq-api-key"
jupyter lab
```

On macOS or Linux, use:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export GROQ_API_KEY="your-groq-api-key"
jupyter lab
```

Open `healtcare_rag.ipynb` in Jupyter and run its cells from top to bottom. Keep the notebook and API key private. Never commit API keys, `.env` files, or notebook outputs containing sensitive information.

## Project files

| File | Description |
|---|---|
| `healtcare_rag.ipynb` | End-to-end ingestion, embedding, retrieval, generation, and Gradio prototype |
| `Medical-Encyclopedia.pdf` | Source document used to build the knowledge corpus |
| `medical_encyclopedia.json` | Serialized chunk IDs, embedding vectors, and extracted text |
| `my_list.pkl` | Serialized extracted text chunks |
| `Technical-Report.pdf` | Technical architecture, security, and limitations report |
| `Technical-Report.html` | Editable source for the technical report |
| `requirements.txt` | Python package dependencies |

## Privacy and safety

- Questions and retrieved document passages are sent to Groq to generate answers. Do not enter personally identifiable or confidential health information.
- Keep your Groq API key in the `GROQ_API_KEY` environment variable. The notebook reads the key at runtime and does not include it in source code.
- The model and retrieval pipeline have not been clinically validated. No accuracy or clinical-performance guarantees are made.
- Check the encyclopedia's license and attribution requirements before redistributing its source or derived materials.

## Known limitations

- No automated evaluation of retrieval relevance, answer quality, safety, or latency is included.
- Answers do not currently cite encyclopedia pages, so users cannot easily verify which passages support a response.
- Retrieval returns a small number of chunks; incomplete or irrelevant context can lead to unsupported answers.
- Qdrant runs in memory and is rebuilt when the notebook executes.
- The notebook is an experimental workflow rather than a production-ready, monitored service.

## License

Original project code and documentation are licensed under the [MIT License](LICENSE). The medical encyclopedia and its derived content may have separate terms; those terms apply to the source document and related data.
