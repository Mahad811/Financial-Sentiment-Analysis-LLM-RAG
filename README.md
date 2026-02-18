<h1 align="center">Financial Sentiment Analysis & RAG LLMs</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/Ollama-black?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
  <img src="https://img.shields.io/badge/Groq-f37626?style=for-the-badge" alt="Groq" />
</p>

> A comparative research repository analyzing sentiment classification across the Financial PhraseBank dataset. This project contrasts domain-specific BERT embeddings (FinBERT) with modern autoregressive Local LLMs (Ollama Llama-2) and highly scalable API-driven Retrieval-Augmented Generation models (Groq Llama-3.3-70b).

## 🔥 Key Technical Implementations

* **Domain-Specific FinBERT Pipeline:** Implemented ProsusAI's financial BERT model as the primary classification baseline, effectively extracting embeddings tailored to Wall-Street linguistic phrasing on 4k+ raw sentences.
* **Local LLM (Ollama) Integration:** Deployed local Llama-2 instances to test quantized inference constraints and compare few-shot prompting capabilities on localized hardware. 
* **High-Speed RAG over Groq API:** Engineered a RAG-enhanced query architecture utilizing the Llama-3.3-70b-versatile model. Navigated stringent API rate limiting while maintaining cached high-dimension semantic embeddings.

---

## 🏗️ Repository Architecture

```text
📦 Financial-Sentiment-Analysis-LLM-RAG
 ┣ 📂 src                               
 ┃ ┣ 📜 data_prep_eda.py               # Exploratory data preprocessing
 ┃ ┣ 📜 topic_modeling.py              # Semantic boundary clustering
 ┃ ┣ 📜 sentiment_finbert.py           # Discriminant huggingface implementation
 ┃ ┣ 📜 sentiment_ollama.py            # Localized Llama-2 API caller
 ┃ ┗ 📜 sentiment_rag_groq.py          # High-throughput RAG implementation
 ┣ 📂 docs                             # Final analysis reports and methodology
 ┃ ┗ 📜 Financial_Sentiment_Report.pdf 
 ┣ 📂 data                             # Output checkpoints and embeddings cache
 ┃ ┗ 📂 raw
 ┣ 📜 .gitignore
 ┣ 📜 requirements.txt                 # Unified Dependency Graph
 ┗ 📜 README.md
```

## 🚀 Quick Start (Running Models)

1. **Environment Setup:** 
   ```bash
   pip install -r requirements.txt
   ```
2. **Local Llama (Optional):** Download Ollama and pull the baseline weights.
   ```bash
   ollama pull llama2
   ```
3. **Running the Benchmarks:**
   Execute the baseline FinBERT classifier on the full phrasebank dataset. Visualizations and JSON metrics will be outputted to the `data/` directory.
   ```bash
   python src/sentiment_finbert.py
   ```

*(To run the high-parameter API methods, set your `$GROQ_API_KEY` and execute `python src/sentiment_rag_groq.py`)*

---
*Created by [Muhammad Mahad Khan](https://github.com/Mahad811)*
