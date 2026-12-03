## pgvector learning lab v1.0

A beginner-friendly, end-to-end lab that redoes two Oracle 23ai vector examples in PostgreSQL with pgvector.

### What's inside
| Path | What it is |
|---|---|
| `docker-compose.yml` | PostgreSQL 17 + pgvector on your own PC (localhost only) |
| `sql/01_setup.sql` | Creates the `vector` extension and two tables |
| `sql/02_mf_similarity.sql` | "Which funds behave like this one?" (Euclidean distance) |
| `sql/03_index.sql` | HNSW indexes, and an EXPLAIN showing one in use |
| `load_mf.py` | Loads 1,187 mutual-fund feature vectors (15 numbers each) |
| `embed_stocks.py` | Turns 2,415 NSE company names into 384-number embeddings with all-MiniLM-L12-v2 |
| `search_names.py` | Search by meaning; `--hybrid` mixes in spelling (pg_trgm) |
| `what_model_knows.py` | Asks the model directly what it knows, with no database involved |
| `blog/` | Two step-by-step posts: Docker on a laptop, and EDB Postgres on a CentOS VM |

### Results (identical to Oracle 23ai)
- Nearest flexi-cap fund to Parag Parikh Flexi Cap: Franklin India Flexi Cap, distance 0.7051
- "Tata Consultancy Services" → TCS, cosine distance 0.1624
- Lesson learned: the model does not know that TCS = Tata Consultancy Services ("TCS" alone is 0.53 away). The match comes from storing the symbol and company name together.

### Quick start (Docker)
    docker compose up -d
    docker exec pgvector_lab psql -U lab -d vectorlab -f /sql/01_setup.sql
    python -m venv .venv
    .venv\Scripts\python -m pip install -r requirements.txt
    .venv\Scripts\python load_mf.py
    .venv\Scripts\python embed_stocks.py
    .venv\Scripts\python search_names.py

For EDB Postgres on Linux, follow `blog/pgvector-edb-vm-blog-post.html` (Python 3.12, CPU-only PyTorch).

### Data
- Fund vectors: z-scored return and risk statistics computed from AMFI NAV history (rule-based SQL, no AI model).
- Company names: NSE's listed-equity names (symbol + 25-character name).

For learning only. Fund similarity compares past statistics and is not investment advice.
