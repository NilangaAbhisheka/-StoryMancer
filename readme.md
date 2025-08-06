# Semantic Book Recommender

A simple, interactive book recommendation app that combines:

- **Data Preprocessing & Classification**:  
  - Cleans and enriches a CSV of children’s books  
  - Zero-shot classification to label each book as Fiction or Nonfiction  
- **Emotion Analysis**:  
  - Sentence-level emotion scoring with a custom DistilRoBERTa model  
  - Aggregates maximum emotion intensities per book  
- **Semantic Search**:  
  - Uses a local HuggingFace embedding model (`all-MiniLM-L6-v2` or your custom RoBERTa)  
  - Stores embeddings in ChromaDB for fast similarity retrieval  
- **Gradio Dashboard**:  
  - Web UI where users input a natural-language query  
  - Filter by category (e.g. “All”, “Picture Book”, “Middle Grade”)  
  - Sort by emotional tone (Happy, Sad, Angry, Surprising, Suspenseful)  
  - Displays book covers and truncated descriptions  

---

## 🚀 Features

- **Data Pipeline**  
  - `books_cleaned.csv` → fill missing values, compute word counts → export  
  - `books_with_categories.csv` → zero-shot classify into Fiction/Nonfiction  
  - `books_with_emotions.csv` → label emotions per description  

- **Embedding & Vector Store**  
  - Splits tagged descriptions into chunks  
  - Creates local embeddings with HuggingFace + Chroma  

- **Recommendation Logic**  
  - `retrieve_semantic_recommendations()` for raw similarity + filtering  
  - Ranks by emotional score when a tone is chosen  

- **Interactive UI**  
  - Built with Gradio Blocks and Gallery  
  - Responsive, with category & tone dropdowns  

---

## 🛠️ Tech Stack

- **Python 3.8+**  
- **Data**: `pandas`, `numpy`  
- **NLP & Embeddings**:  
  - `transformers` (DistilRoBERTa emotion model)  
  - `langchain_community`, `langchain_huggingface`, `langchain_text_splitters`, `langchain_chroma`  
- **Vector DB**: `chromadb`  
- **Web UI**: `gradio`  
- **Environment**: `python-dotenv`  

---

## 📦 Installation

1. **Clone the repo**  
   ```bash
   git clone https://github.com/YourUsername/semantic-book-recommender.git
   cd semantic-book-recommender
2. **Create & activate a virtual environment**
  ```bash
    python -m venv venv
    source venv/bin/activate      # macOS/Linux
    venv\Scripts\activate.bat     # Windows
```
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
4. ** Download or fine-tune models**
   - Place your emotion model at my_models/emotion-english-distilroberta-base
   - Or adjust paths in code to point to HuggingFace Hub models
  
5. **Prepare data files**
- books_cleaned.csv, books_with_categories.csv, books_with_emotions.csv
- tagged_description.txt

6. **Usage**
   ```bash
    python app.py
   ```
- Open the local Gradio link in your browser.
- Enter a book description (e.g. “A story about friendship and nature”).
- Optionally select a category and emotional tone.
- Click Find recommendations to see results!

**🤝 Contributing**
- Fork this repository
- Create a feature branch (git checkout -b feature/YourFeature)
- Commit your changes (git commit -m 'feat: …')
- Push to your branch (git push origin feature/YourFeature)
- Open a Pull Request

  
