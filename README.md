# RAG Document Question Answering
A small retrieval-augmented generation (RAG) system that answers questions from a random PDF.

## How it works
1. Extract text from the PDF (pypdf)
2. Split it into 500-character chunks with 100 overlap
3. Create embeddings (paraphrase-multilingual-MiniLM-L12-v2)
4. Search the most similar chunks (FAISS)
5. Generate an answer (Qwen2.5-1.5B-Instruct)

## How to run
Open the notebook in Google Colab, run the cells in order and upload your own PDF.

## Results
Tested on one English textbook chapter (not included due to copyright).
15 questions: 13 from the chapter, 2 outside it.

| Setting | Correct | Partial | Wrong |
|---|---|---|---|
| k=3 | 12 | 2 | 1 |

## What I learned
With k=3, the question on manual debugging methods failed because a relevant
chunk was ranked 5th. Increasing k to 5 fixed that question.

## Next steps
- Re-run all 15 questions with k=5
- Test on public university documents
- Test on Urdu documents

