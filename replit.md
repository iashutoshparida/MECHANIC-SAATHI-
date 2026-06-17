# AI Mechanic Saathi

A bike troubleshooting assistant grounded strictly in owner's manuals. Riders ask questions (or upload a photo of a problem) and get answers sourced only from the indexed bike manuals.

## Run & Operate

- **App:** `cd artifacts/mechanic-saathi && streamlit run app.py` (port 5000)
- **Re-ingest PDFs:** `cd artifacts/mechanic-saathi && python -c "from src.ingest import main; main()"`
- **Add more bikes:** Drop a PDF into `artifacts/mechanic-saathi/data/`, then re-run ingest

## Stack

- Python + Streamlit UI
- PDF ingestion: `pypdf` → 600-char overlapping chunks
- Retrieval: TF-IDF (`scikit-learn`) — fast, no GPU, no embedding API needed
- LLM: Sarvam AI (primary, OpenAI-compatible) → OpenAI (fallback) → Mock (demo)
- Vision: OpenAI `gpt-4o-mini` (image analysis when `OPENAI_API_KEY` is set)

## Where things live

- `artifacts/mechanic-saathi/app.py` — Streamlit UI and chat logic
- `artifacts/mechanic-saathi/src/ingest.py` — PDF → chunks → TF-IDF index
- `artifacts/mechanic-saathi/src/rag.py` — Retriever class
- `artifacts/mechanic-saathi/src/bot.py` — MechanicSaathiBot (retrieval → prompt → LLM)
- `artifacts/mechanic-saathi/src/llm.py` — Sarvam / OpenAI / Mock providers
- `artifacts/mechanic-saathi/data/` — Bike PDF manuals (source of truth)
- `artifacts/mechanic-saathi/vectorstore/store.pkl` — Pickled TF-IDF index

## Bikes indexed

- Honda Activa 6G (504 chunks across both bikes combined)
- Royal Enfield Classic 350

## Architecture decisions

- TF-IDF over dense embeddings: bike manual queries are literal (`white smoke`, `battery dead`, `MIL light`) — TF-IDF matches these reliably and avoids heavy ML dependencies.
- Three-layer grounding guarantee: (1) retriever score threshold, (2) bot refuses if no hits, (3) system prompt forbids outside knowledge.
- Sarvam-first with OpenAI fallback: designed for Indian riders; Sarvam's models handle Hinglish naturally.
- Single combined vectorstore with per-chunk `bike` field — filtered at retrieval time, so adding bikes is just re-running ingest.

## Product

Riders select their bike, type a question or upload a photo of the problem, and get a manual-grounded answer with page citations. Out-of-scope questions are refused cleanly.

## Secrets required

- `SARVAM_API_KEY` — Sarvam AI for text answers (primary)
- `OPENAI_API_KEY` — fallback + image vision (gpt-4o-mini)

## Gotchas

- Always re-run ingest after adding/replacing a PDF
- Scanned (image-only) PDFs produce no text — use text-based PDFs
- The vectorstore is pickled; after ingest the Streamlit app auto-reloads it on next query
