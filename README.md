# GROQ-LPU-RAG-CHATBOT
Fast local-hybrid RAG chatbot built with LangChain, Groq LPU, Ollama embeddings, FAISS, and Streamlit, featuring real-time LangSmith observability.


⚡ Ultra-Fast Local-Hybrid RAG Chatbot (Groq LPU + Ollama + LangSmith)

A production-ready Retrieval-Augmented Generation (RAG) application built with LangChain and Streamlit that enables users to query multi-page PDF documents with sub-second inference speeds, privacy-preserving local embeddings, and full-stack LLM observability via LangSmith.

🎯 Why This Project Matters (Key Highlights)

• Sub-Second Inference Latency: Powered by Groq's LPU (qwen/qwen3.8-27b), achieving end-to-end retrieval and generation times of ~0.7s – 1.8s.
• Zero-Cost, Private Document Indexing: Uses Ollama (nomic-embed-text) to generate dense vector embeddings locally—eliminating third-party embedding API costs and keeping sensitive documents on-premise.
• Hallucination Control & Source Transparency: Enforces strict context-only prompting and surfaces the exact retrieved PDF chunks in an expandable UI drawer for instant verification.
• Production Observability: Integrated with LangSmith to trace retrieval_chain execution waterfalls, monitor token consumption, and debug retrieval quality in real time.

🏗️ System Architecture


<img width="787" height="360" alt="diagram (2)" src="https://github.com/user-attachments/assets/296a81f9-90a5-4109-8cf7-d33b2f98a7f4" />

<img width="552" height="160" alt="diagram" src="https://github.com/user-attachments/assets/545120b5-b7ad-44e1-80bb-6ce1c929fa0d" />


🛠️ Tech Stack

• LLM Inference: Groq Cloud API (qwen/qwen3.8-27b)
• Embeddings: Ollama (nomic-embed-text)
• Orchestration: LangChain (create_retrieval_chain, create_stuff_documents_chain)
• Vector Store: FAISS (faiss-cpu)
• Observability & Tracing: LangSmith
• Frontend & State Management: Streamlit (st.session_state)

📂 Project Structure

Show Code
Download diagram SVG

🚀 Setup & Installation


1. Prerequisites

• Python 3.10+
• Ollama installed locally
• API keys for Groq and LangSmith

2. Pull the Local Embedding Model

Run the following command in your terminal to download the embedding model:
bash
ollama pull nomic-embed-text
Use code with caution.

3. Clone & Install Dependencies

bash
git clone https://github.com/<your-username>/groq-ollama-rag-chatbot.git
cd groq-ollama-rag-chatbot

python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt
Use code with caution.

4. Configure Environment Variables

Create a .env file in the root directory and add your keys:
env
GROQ_API_KEY="your_groq_api_key"
LANGSMITH_TRACING=true
LANGSMITH_API_KEY="your_langsmith_api_key"
LANGSMITH_PROJECT="groq-ollama-rag"
Use code with caution.

5. Run the Application

1. Place one or more PDF files inside the data/ folder.
2. Start the Streamlit server:bash
streamlit run app.py
Use code with caution.
3. Click "Generate Embeddings" to index the documents into FAISS, then enter your query.

📊 Observability & Screenshots


• Interactive RAG Interface: Shows real-time answers alongside expandable source document chunks.

<img width="763" height="821" alt="image" src="https://github.com/user-attachments/assets/ac593aeb-a022-4405-8847-49241e494754" />

• LangSmith Monitoring: Tracks step-by-step latency (0.76s–1.84s), prompt inputs, retrieved context, and token metrics.


<img width="1580" height="405" alt="image" src="https://github.com/user-attachments/assets/4a68d848-6e2b-470b-86d6-ec30db56b371" />

🔮 Future Improvements

• Add persistent disk storage for FAISS (save_local / load_local) so embeddings persist across server restarts.
• Implement hybrid search (BM25 + FAISS) and re-ranking to improve retrieval precision on technical documents.
• Add conversational memory (create_history_aware_retriever) for multi-turn follow-up questions.
