# 📚 DocuMind AI – Intelligent Document Question Answering System

## 📌 Project Overview

DocuMind AI is an AI-powered document question-answering system that allows users to upload PDF and DOCX documents and ask questions based on their content.

The system uses Natural Language Processing (NLP), semantic search, keyword search, and AI-based answer generation to retrieve relevant information and provide meaningful answers with document citations.

It also supports multiple questions in a single submission, processing each question independently.

## 🎯 Objectives

- Automate information extraction from documents.
- Enable users to ask questions about uploaded documents.
- Retrieve relevant information using hybrid search.
- Generate natural-language answers using FLAN-T5.
- Provide document source references and citations.
- Identify questions whose answers are not available in the uploaded document.
- Support multiple questions in one submission.

## 🚀 Key Features

- **PDF and DOCX Upload:** Upload documents for automatic processing.
- **Text Extraction:** Extract textual content from uploaded documents.
- **Text Chunking:** Divide lengthy documents into smaller sections.
- **Semantic Search:** Retrieve contextually relevant content using FAISS.
- **Keyword Search:** Find matching terms using BM25.
- **Hybrid Retrieval:** Combine semantic and keyword search.
- **AI Answer Generation:** Generate answers using FLAN-T5.
- **Relevance Checking:** Reject questions that are not sufficiently related to the document.
- **Multiple Question Answering:** Process multiple questions entered on separate lines.
- **Document Citations:** Display source references for retrieved information.
- **Interactive Dashboard:** User-friendly interface built using Gradio.

## 🛠️ Technologies Used

| Technology            | Purpose                            |
| --------------------- | ---------------------------------- |
| Python                | Core programming language          |
| Google Colab          | Development environment            |
| Gradio                | Interactive web dashboard          |
| Sentence Transformers | Text embeddings                    |
| FAISS                 | Semantic similarity search         |
| BM25                  | Keyword-based retrieval            |
| Hybrid Search         | Combined information retrieval     |
| FLAN-T5               | Natural-language answer generation |
| PyPDF                 | PDF text extraction                |
| python-docx           | DOCX text extraction               |
| NumPy                 | Numerical operations               |

## ⚙️ System Workflow

1. User uploads a PDF or DOCX document.
2. The system extracts text from the document.
3. Extracted text is divided into smaller chunks.
4. Sentence Transformers generates embeddings.
5. FAISS creates a semantic search index.
6. BM25 performs keyword-based retrieval.
7. Hybrid search retrieves relevant document passages.
8. Relevance checking evaluates the retrieved information.
9. FLAN-T5 generates an answer using the retrieved context.
10. The system displays answers and document citations.

## 🖥️ Application Interface

The DocuMind AI dashboard provides:

- Document upload section.
- Document processing status.
- Multiple-question input textbox.
- AI-generated answers.
- Document citations.

### 📸 Screenshots

Add your actual project screenshots in the `screenshots` folder.

Example:

```markdown
![DocuMind Dashboard](screenshots/dashboard.png)

![Document Upload](screenshots/document_upload.png)

![Multiple Question Answers](screenshots/multiple_answers.png)
```

## 📂 Project Structure

```text
DocuMind-AI/
│
├── README.md
├── DocuMind_Complete.ipynb
├── requirements.txt
│
├── screenshots/
│   ├── dashboard.png
│   ├── document_upload.png
│   └── multiple_answers.png
│
└── sample_documents/
    └── Sample_Report.pdf
```

## 📦 Installation

Install the required libraries:

```bash
pip install gradio pypdf python-docx sentence-transformers faiss-cpu rank-bm25 transformers sentencepiece
```

## ▶️ How to Run

1. Open the project notebook in Google Colab.
2. Install the required dependencies.
3. Run the notebook cells in sequence.
4. Load the embedding and answer-generation models.
5. Launch the Gradio application.
6. Open the generated Gradio public URL.
7. Upload a PDF or DOCX document.
8. Wait until document processing is complete.
9. Enter multiple questions, one question per line.
10. Click **Get All Answers** to view individual answers and citations.

## 🔮 Future Enhancements

- Support for additional document formats.
- Multilingual question answering.
- Improved answer accuracy and relevance.
- Faster document processing.
- Advanced citation and page-level references.
- Cloud deployment and scalable document storage.

## 🎓 Project Information

**Project Name:** DocuMind AI – Intelligent Document Question Answering System

**Student Name:** Amrutha Sri

**Organization:** Glowlogics

**Domain:** Artificial Intelligence and Natural Language Processing

**Development Environment:** Google Colab

## 👩‍💻 Author

**A. Amrutha Sri**

B.Tech – Data Science

## 📄 License

This project is developed for educational and internship purposes.
