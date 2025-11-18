Content-Based Recommendation Engine using TF-IDF, SBERT & FAISS + FastAPI + Streamlit UI
🚀 Overview

This project is a production-grade content-based movie recommendation system that supports both keyword-based and semantic search. It is designed with a fully modular architecture containing:

Text Preprocessing Pipeline (SpaCy)

Index Building

TF-IDF Vectorization

SBERT Embeddings + FAISS Vector Search

Recommendation Engine

FastAPI Backend (REST API)

Streamlit Web UI

The system can recommend movies by:

Movie ID (item-based)

User text query (query-based)

🧠 Features
✔ TF-IDF Based Similarity

Traditional keyword matching

Uses Cosine Similarity

✔ SBERT + FAISS Based Similarity

Deep-learning powered semantic matching

Uses SentenceTransformers

FAISS IndexFlatIP for lightning-fast vector search

✔ Clean & Modular Code Architecture

preprocess.py → Data cleaning

build_index.py → Index creation

recommend.py → Recommendation logic

api.py → REST API

app.py → Streamlit UI

✔ Dual Search Modes

Item-based recommendation

Text query recommendation

✔ Configurable Methods

auto (default)

tfidf

faiss

🗂 Project Structure
project/
│
├── data/
│   ├── items.csv
│   └── items_preprocessed.csv
│
├── models/
│   ├── tfidf_vectorizer.pkl
│   ├── tfidf_matrix.pkl
│   ├── faiss_index.bin
│   ├── embeddings.npy
│   └── id_mapping.pkl
│
├── src/
│   ├── preprocess.py
│   ├── build_index.py
│   ├── recommend.py
│   └── api.py
│
└── app.py   (Streamlit UI)

🧹 1. Text Preprocessing (SpaCy)
🔧 Steps:

Lowercasing

Remove HTML tags

Remove special characters

SpaCy-based cleaning

Tokenization

Lemmatization

Stopword removal

POS filtering (NOUN, VERB, ADJ, PROPN)

📄 Output Columns:

combined_text_raw

combined_text_clean

Run preprocessing:

python src/preprocess.py

🏗 2. Index Building (TF-IDF & SBERT)
✨ TF-IDF

Vector size: up to 30,000 features

N-gram range: (1,2)

Cosine similarity

✨ SBERT + FAISS

Model: all-MiniLM-L6-v2

Embedding dimension: 384

FAISS Index: IndexFlatIP

L2 normalization enabled

Run index builder:

python src/build_index.py

🔍 3. Recommendation Engine

Main operations supported:

✔ Item-Based
engine.get_recommendations(item_id=1, k=10)

✔ Text Query-Based
engine.get_recommendations(query_text="sci-fi action", k=10)

✔ Auto Method Selection

Automatically chooses FAISS if available.

🌐 4. FastAPI Backend

Start the API:

uvicorn src.api:app --host 0.0.0.0 --port 8000 --reload

📌 Key Endpoints:
Method	Endpoint	Description
GET	/	Health Check
GET	/items	Get all items
GET	/items/{id}	Single movie details
GET	/recommend/by-id	Item-based recommendations
POST	/recommend/by-text	Query-based recommendations
GET	/stats	System statistics
🖥 5. Streamlit UI

Start UI:

streamlit run app.py

UI Features:

Dropdown selection for movies

Text search

Movie detail cards

Score visualization

Method selection (auto/faiss/tfidf)

📊 Recommendation Flow Diagram
                ┌──────────────────────┐
                │      items.csv       │
                └──────────┬───────────┘
                           │
                 Preprocessing (SpaCy)
                           │
                ┌──────────▼───────────┐
                │ items_preprocessed   │
                └──────────┬───────────┘
     ┌──────────────────────┼─────────────────────┐
     │                      │                     │
 TF-IDF Vectorizer   SBERT Embeddings      ID Mapping
     │                      │                     │
 Cosine Similarity     FAISS Index        id_to_idx, idx_to_id
     └──────────────┬─────┴─────┬────────────────┘
                    │           │
              Recommendation Engine
                    │
     ┌──────────────┼─────────────────────────┐
     │              │                         │
 Item-based   Text Query-based         Method Selection
                    │
               FastAPI Backend
                    │
               Streamlit UI

📈 Performance Notes

TF-IDF → Fast, light, good baseline

SBERT → High-quality semantic matching

FAISS → Millisecond-level vector search

Clean architecture → Easy to extend (Hybrid + Collaborative)

🧪 Testing

Run automated tests:

python src/recommend.py

📝 Tech Stack

NLP & ML:

SpaCy

SentenceTransformers

Scikit-Learn

FAISS

Backend:

FastAPI

Pydantic

Uvicorn

Frontend:

Streamlit

Requests

Utilities:

Pandas

NumPy

Joblib

TQDM
