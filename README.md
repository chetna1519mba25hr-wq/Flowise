
#  RAG Chatbot using Flowise

##  Overview

This project implements a **Retrieval-Augmented Generation (RAG) Chatbot** using Flowise. The chatbot is designed to answer user queries based on custom documents by combining **document retrieval** with **large language model responses**.

It enables conversational Q&A with context awareness, making it suitable for knowledge-based applications like FAQs, document analysis, and support systems.

<img width="1907" height="617" alt="Screenshot 2026-04-07 144711" src="https://github.com/user-attachments/assets/25ac44b6-e134-489b-8dbf-aed2f7213e2b" />


##  Features

*  Upload and process documents (PDF, text, etc.)
*  Automatic text chunking for better retrieval
*  Embedding generation using Google Gemini
*  In-memory vector storage for fast retrieval
*  Conversational AI using Mistral model
*  Chat memory for context-aware responses
*  Question-answering based on document context

---

## Architecture

The chatbot follows a RAG pipeline:

1. **Document Loading**

   * Files are uploaded using the File Loader node.

2. **Text Splitting**

   * Documents are split into chunks using Recursive Character Text Splitter.

3. **Embedding Generation**

   * Each chunk is converted into embeddings using Google Gemini Embeddings.

4. **Vector Storage**

   * Embeddings are stored in an In-Memory Vector Store.

5. **Retriever**

   * Relevant document chunks are retrieved based on user queries.

6. **LLM Response**

   * Mistral AI model generates answers using retrieved context.

7. **Conversational Chain**

   * Maintains chat history and provides contextual responses.

---

##  Components Used

* **File Loader** – Loads documents
* **Recursive Character Text Splitter** – Splits text into chunks
* **Google Gemini Embeddings** – Converts text into vectors
* **In-Memory Vector Store** – Stores embeddings
* **Mistral AI Chat Model** – Generates responses
* **Buffer Memory** – Maintains conversation history
* **Conversational Retrieval QA Chain** – Combines retrieval + chat

---

##  How It Works

1. Upload a document.
2. The system splits it into smaller chunks.
3. Each chunk is converted into embeddings.
4. When a user asks a question:

   * Relevant chunks are retrieved.
   * The AI generates an answer based only on that context.
5. If no relevant data is found, it responds:

   > “Hmm, I'm not sure.”

---

##  Requirements

* Flowise installed
* API Keys:

  * Google Generative AI (for embeddings)
  * Mistral AI (for chat model)

---

##  Setup Instructions

1. Import the provided Chatflow JSON into Flowise.
2. Configure API credentials:

   * Google Generative AI
   * Mistral AI
3. Upload your document(s).
4. Run the chatbot and start asking questions.

---

##  Use Cases

*  Document-based Q&A systems
*  Internal knowledge assistants
*  Educational chatbots
*  Customer support automation

---

##  Limitations

* Uses in-memory storage (data not persistent)
* Accuracy depends on document quality
* Cannot answer outside provided context

---

##  Future Improvements

* Add persistent vector database (e.g., Pinecone, FAISS)
* Improve UI/UX
* Multi-document support
* Advanced filtering and ranking

---

##  Author

Developed as part of an AI/ML learning project using Flowise and RAG architecture.

---

##  License

This project is for educational purposes.


