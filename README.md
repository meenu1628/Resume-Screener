# Smart Resume Screener (ML + Streamlit)

An intelligent, feature-rich resume screening system that matches resumes against one or more job descriptions and ranks candidates based on semantic skill matching.

## 🚀 Features

- 📝 Upload multiple resumes & job descriptions
- 📊 Resume scoring based on semantic similarity (sentence-transformers)
- 📂 Batch processing with CSV export
- 📌 Multi-role screening and resume ranking
- ❌ Skill gap analysis (missing skills per resume)
- ✅ Approval filtering based on thresholds
- 🧠 LLM-free, works offline
- 🖥️ Streamlit UI for easy interaction

## 📦 Tech Stack

- Python, Streamlit
- spaCy, RAKE, sentence-transformers
- pandas, plotly, scikit-learn

## 🛠️ Setup & Run Locally

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Use venv\Scripts\activate on Windows
pip install -r requirements.txt
streamlit run streamlit_app.py
