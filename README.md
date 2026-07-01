#  Salivary Biomarker Ranking System for Pancreatic Cancer

> AI-powered literature mining and semantic retrieval system for identifying and ranking salivary biomarkers associated with pancreatic cancer.

<img width="1536" height="1024" alt="ChatGPT Image Jun 28, 2026, 04_17_50 PM" src="https://github.com/user-attachments/assets/b3642263-9329-4ed8-8230-77bffbc89430" />


---

##  Project Overview

Pancreatic cancer is one of the deadliest cancers due to the lack of reliable methods for early detection. Recent research has identified salivary biomarkers as promising, non-invasive indicators that could support earlier diagnosis.

This project applies **Natural Language Processing (NLP)**, **semantic search**, and **vector databases** to automatically analyze biomedical literature and rank salivary biomarkers according to the supporting evidence found in published research.

The system transforms unstructured scientific papers into a searchable knowledge base, enabling evidence-based biomarker discovery.

---

##  Objectives

- Build a searchable biomedical knowledge base from research papers
- Extract and index scientific literature using semantic embeddings
- Retrieve relevant evidence using FAISS vector search
- Rank salivary biomarkers based on literature evidence
- Demonstrate Retrieval-Augmented Generation (RAG) for biomedical research

---

##  System Architecture

```
Research Papers (PDFs)
           │
           ▼
    Text Extraction
           │
           ▼
     Text Chunking
           │
           ▼
 Sentence Embeddings
           │
           ▼
      FAISS Index
           │
           ▼
 Semantic Retrieval
           │
           ▼
 Biomarker Ranking Agent
           │
           ▼
 Ranked Biomarkers + Evidence
```

---

##  Repository Structure

```
salivary-biomarker-ranking-system/

├── notebooks/
│   ├── 01_Knowledge_Base_Builder.ipynb
│   └── 02_Biomarker_Ranking_Agent.ipynb
│
├── images/
│   ├── thumbnail.png
│   ├── workflow.png
│   ├── architecture.png
│   └── ranking_output.png
│
├── sample_outputs/
│
├── data/
│
├── requirements.txt
└── README.md
```

---

##  Methodology

### 1. Literature Collection

Biomedical research papers related to:

- Pancreatic cancer
- Salivary biomarkers
- Liquid biopsy
- Long non-coding RNA (lncRNA)
- Clinical biomarkers

---

### 2. Knowledge Base Construction

Each PDF is

- Parsed using PyPDF
- Cleaned
- Split into overlapping text chunks
- Converted into vector embeddings

---

### 3. Semantic Search

A FAISS vector database stores all embeddings.

Given a research question, the system retrieves the most relevant passages using semantic similarity rather than keyword matching.

---

### 4. Biomarker Ranking

Retrieved passages are analyzed to identify biomarker mentions.

Biomarkers are ranked using:

- Frequency across retrieved literature
- Semantic relevance
- Number of supporting passages

---

##  Technologies Used

| Category | Tools |
|----------|-------|
| Programming | Python |
| NLP | Sentence Transformers |
| Vector Database | FAISS |
| PDF Processing | PyPDF |
| Machine Learning | NumPy |
| Notebook Environment | Kaggle |
| Biomedical Data | Scientific Literature |

---

##  Example Query

```
Compare salivary biomarkers for pancreatic cancer
```

Example output:

| Rank | Biomarker |
|------|-----------|
| 1 | HOTAIR |
| 2 | PVT1 |
| 3 | MALAT1 |

Supporting evidence is retrieved directly from the indexed research papers.

---

##  Features

- Semantic search over biomedical literature
- Retrieval-Augmented Generation (RAG) workflow
- Evidence-based biomarker ranking
- Modular notebook design
- Scalable architecture for additional biomedical domains

---

##  Future Improvements

Potential enhancements include:

- Named Entity Recognition (NER) for automatic biomarker extraction
- Study quality weighting
- Citation-aware ranking
- Multi-agent architecture
- LLM-based evidence summarization
- Interactive Streamlit dashboard
- Support for additional cancer types

---

##  Dataset

The project uses publicly available biomedical literature related to pancreatic cancer and salivary biomarkers.

Research papers are **not redistributed** in this repository due to publisher copyright restrictions.

Sources include:

- PubMed
- PubMed Central
- MDPI
- Oncotarget

---

##  Installation

```bash
git clone https://github.com/YOUR_USERNAME/salivary-biomarker-ranking-system.git

cd salivary-biomarker-ranking-system

pip install -r requirements.txt
```

---

##  Usage

1. Run Notebook 1 to build the vector database.
2. Run Notebook 2 to perform semantic retrieval and biomarker ranking.
3. Enter a research query to retrieve evidence and ranked biomarkers.

---

##  Current Status

 Knowledge Base Builder

 FAISS Semantic Search

 Biomarker Ranking Agent

 Multi-Agent Biomedical Research Assistant (planned)

---

## Author

**Siju Johnson**


## 📄 License

This project is released under the MIT License.
