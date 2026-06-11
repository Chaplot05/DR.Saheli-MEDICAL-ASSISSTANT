# Dr. Saheli - Your Cyberpunk Medical Assistant

[![Python](https://img.shields.io/badge/python-3.8+-blue.svg?style=for-the-badge&logo=python&logoColor=yellow)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![LangChain](https://img.shields.io/badge/LangChain-LangChain-green?style=for-the-badge)](https://www.langchain.com/)
[![Pinecone](https://img.shields.io/badge/Pinecone-Pinecone-blueviolet?style=for-the-badge)](https://www.pinecone.io/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-Gemini%202.5%20Flash-orange?style=for-the-badge&logo=google-gemini)](https://ai.google.dev/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-HuggingFace-yellow?style=for-the-badge)](https://huggingface.co/)

Welcome to **Dr. Saheli**, a caring, friendly, and incredibly smart medical assistant designed to answer health-related questions. 

Unlike boring, robotic chatbots that spit out cold textbook definitions, Dr. Saheli is programmed to feel like a supportive friend or a comforting family doctor. She explains complex medical terms in simple, everyday language, reassures you when things are common, and guides you with warmth.

And did we mention the interface? It’s wrapped in a gorgeous **neon cyberpunk grid theme** with glowing cyan and magenta accents, making health discussions look like they’re straight out of *Neuromancer*!

---

## Key Features

*   **Friendly & Caring Persona:** Explains complex health issues in calm, simple, human terms.
*   **Conversational RAG (Retrieval-Augmented Generation):** Backed by the massive `Medical_book.pdf` so you get accurate, grounded information instead of random internet assumptions.
*   **Lightning-Fast Vector Search:** Uses Pinecone Serverless Vector Store to retrieve the most relevant medical context in milliseconds.
*   **Local Embedding Processing:** Hugging Face's `all-MiniLM-L6-v2` runs locally to convert PDF text into dense, 384-dimensional semantic embeddings.
*   **Next-Gen LLM:** Powered by Google's `gemini-2.5-flash` model for high-quality, natural-sounding conversations.
*   **Cyber-Grid UI:** Interactive web chat interface with custom CSS featuring pulsing grid overlays, neon borders, and scrolling animations.

---

## The Magic Under the Hood (Architecture)

Here is how Dr. Saheli processes your medical questions to deliver precise, context-aware answers:

```mermaid
flowchart TD
    subgraph Data Ingestion
        A[Medical_book.pdf] --> B[PyPDF DirectoryLoader]
        B --> C[Text Splitter: 500 chars / 20 overlap]
        C --> D[Hugging Face embeddings: all-MiniLM-L6-v2]
        D --> E[(Pinecone Vector Index)]
    end

    subgraph Chat Retrieval & Gen (RAG)
        F[User Question] --> G[Pinecone Retriever]
        E --> G
        G --> H[Relevant Context Chunks]
        H --> I[LangChain Stuff Doc Chain]
        J[System Prompt Persona] --> I
        F --> I
        I --> K[Gemini 2.5 Flash]
        K --> L[Warm & Friendly Answer]
    end
```

---

## Project Structure

Here is a quick map of where everything lives:

```text
Medical Chatbot/
│
├── data/
│   └── Medical_book.pdf         # The knowledge source (PDF)
│
├── src/
│   ├── __init__.py
│   ├── helper.py                # Functions for loading PDFs, splitting text, and embedding
│   └── prompt.py                # The secret sauce: Dr. Saheli's caring system prompt
│
├── static/
│   ├── bot_icon.jpg             # Chatbot avatar
│   └── style.css                # Glowing Cyberpunk neon-grid stylesheet
│
├── templates/
│   └── chat.html                # The interactive chat interface
│
├── .env                         # API Credentials (Pinecone & Google Gemini)
├── app.py                       # The Flask Server & RAG Execution Chain
├── store_index.py               # Ingestion script (Indexes PDF to Pinecone)
├── requirements.txt             # Project dependencies
└── setup.py                     # Source distribution package configuration
```

---

## Quick Start Guide

Ready to get Dr. Saheli up and running? Let's go!

### 1. Clone & Set Up the Environment
Make sure you have Python installed. Create a virtual environment and activate it:

```bash
# Create virtual environment
python -m venv venv2

# Activate virtual environment
# On Windows:
venv2\Scripts\activate
# On macOS/Linux:
source venv2/bin/activate
```

### 2. Install Dependencies
Install all the required python packages and the local package setup:

```bash
pip install -r requirements.txt
```

### 3. Configure API Keys
Create a `.env` file in the root of the `Medical Chatbot` directory (if it's not already there) and add your keys:

```ini
PINECONE_API_KEY = "your-pinecone-api-key"
GOOGLE_API_KEY = "your-google-gemini-api-key"
```

### 4. Vectorize & Index the Book
To load and split `Medical_book.pdf`, generate embeddings, and upload them to Pinecone, run the indexing script:

```bash
python store_index.py
```
> **Note:** Depending on your machine, this might take a few minutes as it reads pages, computes local embeddings, and uploads them to the Pinecone cloud database.

### 5. Launch the Chat App!
Once indexing is complete, start the Flask web server:

```bash
python app.py
```

Open your browser and navigate to:
**[http://localhost:8080](http://localhost:8080)**

---

## Sample Prompts to Try
Need some inspiration on what to ask? Try these friendly queries:
* *“What are some common symptoms of a cold, and how can I feel better?”*
* *“I have a minor scrape. How should I clean and bandage it?”*
* *“What does 'hypertension' mean in simple terms?”*

---

## Behind the Prompt: The Personality
We spent time designing Dr. Saheli’s personality in [prompt.py](file:///d:/college/sem%206/GEN%20AI/Dr.%20Saheli/Medical%20Chatbot/src/prompt.py). Here is what makes her special:
* **Empathetic Tone:** She opens with reassurances (e.g. *"Don't worry, this is quite common..."*).
* **Simplicity First:** Medical terms like *gastroenteritis* are explained as *stomach flu/tummy bug*.
* **Concise:** Answers are capped at **3-4 sentences** so you get the help you need without feeling overwhelmed.

---

## Medical Disclaimer
> [!WARNING]  
> **Dr. Saheli is an AI prototype and educational assistant.** She is designed to help summarize general information from medical textbooks. She is **NOT** a certified medical practitioner, and her responses should **NEVER** replace professional medical advice, diagnosis, or treatment. Always consult a qualified doctor for health concerns.
