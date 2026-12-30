# Advanced RAG Document Assistant using Google Gemini

An Advanced Retrieval-Augmented Generation (RAG) notebook that answers questions from PDF documents using Google's Gemini models.

## Features

- PDF loading with LangChain
- Recursive character text splitting
- Gemini embeddings (`gemini-embedding-001`)
- ChromaDB vector storage
- Hybrid retrieval using vector similarity and BM25
- Multi-query retrieval and query transformation
- Cross-encoder reranking
- LLM-based contextual compression
- Gemini answer generation with source/page metadata
- RAGAS evaluation using Faithfulness, Answer Relevancy, Context Precision, and Context Recall

## Architecture

```text
PDF
 |
 v
Document Loading -> Chunking -> Gemini Embeddings -> ChromaDB
                                             |
User Question -> Query Transformation -> Multi-query Hybrid Retrieval
                                             |
                                      Cross-Encoder Reranking
                                             |
                                      Contextual Compression
                                             |
                                      Gemini Answer + Sources
```

## Repository files

```text
advanced-rag-document-assistant/
├── Advanced_RAG_Gemini.ipynb
├── genai_guide.pdf
├── advanced_rag_evaluation.csv
├── requirements.txt
├── .gitignore
├── README.md
└── LICENSE
```

## Run in Google Colab

1. Open `Advanced_RAG_Gemini.ipynb` in Google Colab.
2. Upload `genai_guide.pdf` to the Colab session, or place your own PDF at the path configured in the notebook.
3. Add your Gemini API key to **Colab Secrets** using the name `GOOGLE_API_KEY`.
4. Run the notebook cells from top to bottom.
5. The notebook creates a RAG pipeline and evaluates sample questions.

## Requirements

Install the packages listed in `requirements.txt`. The notebook also includes an installation cell.

## Evaluation

The notebook evaluates the generated answers using four RAGAS metrics:

- **Faithfulness:** whether the answer is supported by retrieved context.
- **Answer Relevancy:** whether the answer addresses the question.
- **Context Precision:** whether retrieved context is relevant to the reference answer.
- **Context Recall:** whether the retrieved context contains the information needed by the reference answer.

The included evaluation CSV contains results from a small three-question demonstration set. These scores are illustrative and should not be treated as a general performance guarantee.

## Security

- Never commit your Gemini API key.
- Store the key in Colab Secrets as `GOOGLE_API_KEY`.
- Do not upload private or confidential documents.

## Limitations and future improvements

- The sample evaluation set is small.
- Retrieval quality depends on the document content, chunking settings, and search configuration.
- A larger evaluation dataset and additional document types can be added.
- A user interface and hosted deployment can be added as future work.

## Author

Diya

## License

MIT
