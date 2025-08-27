# 🧠 Semantic Spotter – Insurance Policy Q&A System  

> **Author - Dinesh Namdev**

> **Batch: Upgrad AI/ML (IIIT Banglore) C68**

> **Repository: [Semantic-Spotter-Project-Dinesh-Namdev](https://github.com/dineshNamdev/Semantic-Spotter-Project---Dinesh-Namdev)


Semantic Spotter is a **Retrieval-Augmented Generation (RAG)** project built with [LlamaIndex](https://docs.llamaindex.ai) and [ChromaDB](https://docs.trychroma.com/) to help users query **insurance policy documents** with accuracy and transparency.  

The system allows natural-language questions about policies (e.g., exclusions, loan conditions, surrender value) and provides context-aware answers by combining **document retrieval** with **large language models (LLMs)**.  

---

## 🎯 Project Objective  

The objective of this project is to design and implement a **robust generative search system** in the insurance domain.  
The system should be capable of accurately answering user queries by retrieving and synthesizing information from diverse **insurance policy documents**.  

To achieve this, the project leverages **Retrieval-Augmented Generation (RAG)** techniques using frameworks such as **LlamaIndex** and **ChromaDB**.  

---

## ⚙️ System Architecture  

1. **Data Ingestion** → Policy documents (PDFs) loaded using LlamaIndex `SimpleDirectoryReader`.  
2. **Preprocessing** → Chunking with `HierarchicalNodeParser` to preserve **headings, sections, and tables**.  
3. **Embeddings** → Using [OpenAI Embeddings](https://platform.openai.com/docs/guides/embeddings) (`text-embedding-3-large`).  
4. **Vector Database** → [ChromaDB](https://docs.trychroma.com/) for persistent semantic search.  
5. **Reranking** → Cross-encoder model ([SentenceTransformers](https://www.sbert.net/)) improves retrieval precision.  
6. **Query Engine** → LlamaIndex `VectorStoreIndex` with **custom insurance-aware prompts**.  
7. **Output** → Context-rich answers with clauses, fine print, and unbiased explanations.  

---

## 📂 Project Structure  

```
Semantic-Spotter/
│── InsuranceDocuments/         # Folder with policy PDF files
│── insurance_chroma_db/        # Persistent vector store
│── Semantic_spotter_lamaindex_Dinesh.ipynb  # Main Jupyter Notebook
│── README.md                   # Project documentation
```

---

## 🛠️ Installation  

Install required libraries:  

```bash
pip install llama-index
pip install chromadb
pip install openai
pip install sentence-transformers
pip install diskcache
pip install pypdf
```

Additional references:  
- [Python](https://www.python.org/) (>=3.9 recommended)  
- [LlamaIndex Documentation](https://docs.llamaindex.ai)  
- [LangChain Documentation](https://python.langchain.com)  

---

## 🚀 How to Run  

1. Place all insurance policy documents (PDF) into the `InsuranceDocuments/` folder.  
2. Open the Jupyter notebook:  

   ```bash
   jupyter notebook Semantic_spotter_lamaindex_Dinesh.ipynb
   ```  

3. Run all cells sequentially to:  
   - Preprocess documents  
   - Create embeddings & store vectors in ChromaDB  
   - Query the policies with natural language  

---

## 💡 Example Usage  

**User Query 1:**  
*“Can a lapsed policy be revived, and what is the process?”*  

**Response:**  
- **Direct Answer:** Yes, policies can usually be revived within a fixed revival period (e.g., 2–5 years).  
- **Clauses / Conditions:** Requires payment of overdue premiums, interest charges, and possibly a health declaration.  
- **Fine Print:** Revival is subject to insurer’s approval and underwriting rules.  

---

**User Query 2:**  
*“Does the policy provide any surrender value, and under what conditions is it applicable?”*  

**Response:**  
- **Direct Answer:** Yes, surrender value is available after paying premiums for at least 3 consecutive years.  
- **Clauses / Conditions:** Value depends on the policy type (guaranteed vs. special surrender value).  
- **Fine Print:** Early surrender may result in reduced benefits or penalties.  

---

**User Query 3:**  
*“Compare claim settlement conditions between HDFC and ICICI policies.”*  

**Response:**  
- **HDFC:** Requires submission of claim form, medical documents, and proof of policy. Claim settlement within 30 days (if no investigation).  
- **ICICI:** Similar requirements, but additional medical examination may be requested for certain claims.  
- **Fine Print:** Both policies include exclusions such as fraud, misrepresentation, or suicide within 1 year.  

---

## 📊 Evaluation  

The project uses LlamaIndex evaluation tools:  
- **CorrectnessEvaluator** – factual accuracy  
- **FaithfulnessEvaluator** – avoids hallucination  
- **RelevancyEvaluator** – checks context alignment  
- **Similarity Score** – embedding closeness to original document  

---

## 🔮 Future Enhancements  

- Add **Cohere Reranker** for improved retrieval accuracy.  
- Enable **multi-modal support** (PDF text + tables + scanned images).  
- Deploy as a **chatbot web app** with Flask/FastAPI + React frontend.  
- Add support for **real-time policy comparison dashboards**.  

---

## 📚 References  

- [LlamaIndex Documentation](https://docs.llamaindex.ai)  
- [ChromaDB](https://docs.trychroma.com/)  
- [SentenceTransformers](https://www.sbert.net/)  
- [LangChain](https://python.langchain.com/)  
- [OpenAI API](https://platform.openai.com/)  
- [Python](https://www.python.org/)  
