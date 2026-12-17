# 🛍️ ReviewPulse AI: LLM Customer-Review Analyzer

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://review-pulse-ai.streamlit.app/)
![Python](https://img.shields.io/badge/Python-3.10%2B-0F2742?style=flat-square&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-0F2742?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-gpt--4o--mini-0F2742?style=flat-square&logo=openai&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-0F2742?style=flat-square&logo=streamlit&logoColor=white)

Paste a batch of messy product reviews and get a short, structured report a seller can act on: an **overall satisfaction score out of 10**, the **top 3 pros**, the **top 3 complaints** and **one recommendation**. You can then ask follow-up questions in the same chat.

**Live demo:** https://review-pulse-ai.streamlit.app/ (needs your own OpenAI API key; the free app may take ~30 seconds to wake up)

**Demo video, slides and notes:** in [`docs/`](docs/)

---

## Features

- **Session-only API key.** The key is checked with a real OpenAI call, then kept in the Streamlit session only.
- **Clear and log out.** Sidebar buttons start a new conversation or remove the key from the session.
- **Analyst system prompt.** The model acts as an e-commerce sentiment analyst and always returns the same four-part Markdown report.
- **Chat with memory.** The full conversation (system, user and AI messages) is sent with each request, so follow-ups like *"Which complaint should I fix first?"* work.
- **Error handling.** API errors are shown in the app instead of crashing it.

## How it works

```mermaid
flowchart LR
    A[Pasted reviews] --> B[Chat history<br/>System + Human + AI messages]
    B --> C[ChatOpenAI gpt-4o-mini<br/>temperature 0.3]
    C --> D[Report: score, pros, cons,<br/>recommendation]
    D --> B
```

## Run it locally

```bash
git clone https://github.com/Usman-Sultan7/ReviewPulse-AI.git
cd ReviewPulse-AI
python -m venv .venv
.venv\Scripts\activate            # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## Tech stack

Python · Streamlit (chat UI) · LangChain (`ChatOpenAI`, message history) · OpenAI `gpt-4o-mini`

## Next steps

- Upload a CSV of reviews and chart the sentiment split (pandas + Plotly).
- Return the report as JSON and show the score as a metric.
- Trim the long chat history to control token cost.

## Author

**Usman Sultan**, Python & Generative AI Developer
[LinkedIn](https://www.linkedin.com/in/usman-sultan-b16a53356/) · [Portfolio](https://usman-sultan7.github.io/) · [GitHub](https://github.com/Usman-Sultan7)
