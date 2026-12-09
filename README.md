# Math_agent — AI Knowledge Assistant for Mathematics

An agentic Retrieval-Augmented Generation (RAG) assistant for mathematics built with Streamlit, Pinecone, HuggingFace embeddings, Tavily web search, and Groq LLM inference. It automatically routes each math query between a local vector knowledge base and domain-restricted web search while applying input, context, and output guardrails.

---

## Intent

`Math_agent` was created to explore **threshold-based hybrid RAG routing** and **safety guardrails** for domain-specific educational Q&A—ensuring mathematical queries hit curated reference materials first when vector similarity is high, fall back to trusted mathematical web sources when coverage is low, and stay strictly scoped to math topics.

---

## Architecture & Workflow

```mermaid
flowchart TD
    U[User Math Query - Streamlit UI] --> G1[Guardrails.validate_input]
    G1 --> R[Router.route_query]
    R --> KB[MathKnowledgeBase.search_knowledge_base<br/>all-MiniLM-L6-v2 + Pinecone top_k=3]
    KB -->|max score >= 0.7| G2[Guardrails.validate_context]
    KB -->|max score < 0.7| WS[WebSearch.search<br/>Tavily math-domain filter]
    WS -->|results found| G2
    WS -->|no web results & KB fallback| G2
    G2 --> LLM[LLMIntegration.generate_response<br/>Groq API]
    LLM --> G3[Guardrails.validate_output]
    G3 --> UI[Display Answer, Source & Contexts]
```

### Key Modules

| File | Responsibility |
|---|---|
| `app.py` | Streamlit UI, cached resource initialization (`LLMIntegration`, `Router`, `Guardrails`), query execution, and expandable context display. |
| `main.py` | `LLMIntegration` class managing Groq chat completions (`temperature=0.1`, `max_tokens=1024`) with a math-focused system prompt. |
| `kb.py` | `MathKnowledgeBase` handling PDF loading (`PyPDFLoader`), chunking (`RecursiveCharacterTextSplitter`, `chunk_size=1000`, `chunk_overlap=200`), `sentence-transformers/all-MiniLM-L6-v2` (384-d) embeddings, and Pinecone upsert/query. |
| `router.py` | `Router` comparing maximum Pinecone cosine similarity against `similarity_threshold = 0.7` to choose between `"kb"` and `"web"`. |
| `web_search.py` | `WebSearch` querying the Tavily REST API restricted to `mathworld.wolfram.com`, `khanacademy.org`, `math.stackexchange.com`, `brilliant.org`, and `purplemath.com`. |
| `guardrails.py` | `Guardrails` enforcing query/response length bounds and regex safety checks on inputs, retrieved chunks, and LLM outputs. |
| `feedback.py` | Standalone `FeedbackCollector` module for JSON-persisted (`feedback_data.json`) helpfulness metrics and improvement suggestions (not yet wired into `app.py`). |
| `Data/` | Sample reference PDFs (`MATHEMATICS.pdf`, `PHYSICS.pdf`). |

---

## Requirements & Versions

- **Python:** 3.10+ (recommended)
- **External Services / Keys Required:**
  - `GROQ_API_KEY` (Groq API)
  - `PINECONE_API_KEY` & `PINECONE_INDEX_NAME` (pre-created Pinecone index with **dimension `384`**)
  - `TAVILY_API_KEY` (Tavily Search API)
- **Python Dependencies (`requirements.txt`):**
  `streamlit`, `groq`, `pinecone-client`, `langchain`, `langchain-community`, `langchain-huggingface`, `sentence-transformers`, `pypdf`, `python-dotenv`, `requests`, `transformers`, `dspy`, `tavily-python`.
  - *Compatibility note:* `kb.py` uses `langchain.text_splitter` and `langchain.schema`, which target `langchain < 1.0` (`0.1.x–0.3.x`), and `pinecone-client >= 3.0.0, < 6.0.0`.
  - *Model note:* `main.py` currently defaults to `llama3-70b-8192`; update `self.model` to an active Groq model ID (such as `llama-3.3-70b-versatile`) when running against current Groq endpoints.

---

## How to Clone & Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/KarthikeyaSuppa/Math_agent.git
   cd Math_agent
   ```

2. **Create a virtual environment & install dependencies**
   ```bash
   python -m venv .venv
   # Windows: .venv\Scripts\activate
   # macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. **Configure environment variables**
   Create a `.env` file in the project root:
   ```env
   GROQ_API_KEY=your_groq_api_key
   TAVILY_API_KEY=your_tavily_api_key
   PINECONE_API_KEY=your_pinecone_api_key
   PINECONE_INDEX_NAME=your_384d_pinecone_index
   ```

4. **Ingest knowledge base PDFs (optional: keep only math PDFs in `Data/`)**
   ```bash
   python kb.py
   ```

5. **Run the Streamlit app**
   ```bash
   streamlit run app.py
   ```

---

## Version Changes & Evolution

- **May 16, 2025 (`Initial clean commit`):** Added core Streamlit UI (`app.py`), Groq integration (`main.py`), Pinecone KB ingestion (`kb.py`), router (`router.py`), Tavily search (`web_search.py`), guardrails (`guardrails.py`), feedback module (`feedback.py`), and sample `Data/` PDFs.
- **May 17, 2025:** Cleaned scratch test notebooks/scripts from the repository and updated documentation.

---

## License

Distributed under the [MIT License](LICENSE).
