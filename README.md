### Conversational RAG with History – Short Steps

1. Load PDF → PyPDFLoader
2. Split Documents → RecursiveCharacterTextSplitter
3. Generate Embeddings → HuggingFaceEmbeddings
4. Store Vectors → Chroma Vector Database
5. Create Retriever → db.as_retriever()
6. Build History-Aware Retriever → create_history_aware_retriever()
7. Define QA Prompt → ChatPromptTemplate
8. Create Document Chain → create_stuff_documents_chain()
9. Create Retrieval Chain → create_retrieval_chain()
10. Manage Chat History → ChatMessageHistory
11. Add Conversational Memory → RunnableWithMessageHistory
12. Invoke Chain with Session ID → invoke(..., config={"configurable":{"session_id":...}})
13. Generate Context-Aware Answers → ChatGroq (Llama 3.3 70B)
