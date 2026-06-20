### Conversational RAG with History – Short Steps

Load PDF → PyPDFLoader
Split Text → RecursiveCharacterTextSplitter
Create Embeddings → HuggingFaceEmbeddings
Store Vectors → Chroma
Create Retriever → db.as_retriever()
Create History-Aware Retriever → create_history_aware_retriever()
Create QA Prompt → ChatPromptTemplate
Create Document Chain → create_stuff_documents_chain()
Create Retrieval Chain → create_retrieval_chain()
Store Chat History → ChatMessageHistory
Add Memory → RunnableWithMessageHistory
Invoke Chain with Session ID → .invoke(..., config={"configurable":{"session_id":...}})