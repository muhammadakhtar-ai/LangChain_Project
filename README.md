# 🤖 Multi-Model AI Arena — LangChain Model Comparison Platform

A Streamlit app that sends **one prompt to four AI models at the same time** and compares their answers side by side — response time, length, success rate, and full text. Built with **LangChain** using parallel async calls, automatic retries, and friendly error handling.

## ✨ Features

- **Parallel racing** — all selected models answer simultaneously (async), not one by one
- **4 providers in one UI** — OpenAI, Google Gemini, Groq, and Mistral
- **Live comparison table** — status, time, and response preview for every model
- **Winner banner + statistics** — fastest model, success rate, average time, and a response-time bar chart
- **Smart error handling** — errors are classified (rate limit, authentication, quota, timeout…) and shown as clean notification cards instead of raw tracebacks
- **Automatic retries** — exponential backoff for temporary failures; no retries for auth/quota errors
- **Download results** — full report (.txt) and comparison table (.csv)
- **API key status panel** — sidebar shows which providers are configured

## 🤖 Models Compared

| Provider | Model |
|---|---|
| OpenAI | GPT-4o Mini |
| Google | Gemini 3.8 Flash |
| Groq | Llama 3.3 70B Versatile |
| Mistral | Mistral Small |

## 🛠️ Tech Stack

Python • Streamlit • LangChain • OpenAI API • Google Gemini API • Groq API • Mistral API • Pandas • Asyncio

## ▶️ Run Locally

```bash
pip install -r requirements.txt
```

Create a `.env` file with the keys you have (any one key is enough to start):

```
OPENAI_API_KEY = "your-key"
GOOGLE_API_KEY = "your-key"
GROQ_API_KEY = "your-key"
MISTRAL_API_KEY = "your-key"
```

```bash
streamlit run app.py
```

## ☁️ Deployment (Streamlit Community Cloud)

1. Push this repo to GitHub (never commit your `.env` — it is in `.gitignore`)
2. Go to [share.streamlit.io](https://share.streamlit.io) → **Create app** → select this repo, branch `main`, main file `app.py`
3. In **Advanced settings → Secrets**, add the same four keys as above
4. **Deploy**

## 👤 Author

**Muhammad Akhtar** — Aspiring AI Engineer (Generative AI & Agentic AI)
AI Intern at Adeeb Technology Lab

- LinkedIn: https://www.linkedin.com/in/ai-engineer-muhammad-akhtar
- GitHub: https://github.com/muhammadakhtar-ai
