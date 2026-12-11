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
| k=5 | 11 | 3 | 1 |

k is the number of chunks given to the model. Answers were checked
by hand against the book.|

## What I learned
- With k=3, the manual debugging question failed because the relevant
  chunk ranked 5th. k=5 fixed it.
- But k=5 also broke two answers (RAM, software development tools):
  extra chunks distracted the small model. More context is not always better.
- Both settings missed the halfword case (aligned access) and the
  CISC/RISC classification (ISA).
- The model correctly refused questions outside the document.

## Limitations
- Only one document and 15 questions, so these numbers are a small test.
- The small model sometimes adds information that is not in the book.
- Not yet tested on Urdu documents.

## Next steps
- Try k=4
- Test on public university documents
- Test on Urdu documents

