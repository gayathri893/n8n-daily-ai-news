# 🤖 Daily AI News Automation (n8n + Google Gemini)

An automated daily news digest workflow built with **n8n** and **Google Gemini** that fetches the latest Artificial Intelligence headlines via RSS, curates and summarizes the top 5 stories into a clean, responsive HTML email, and delivers them automatically every morning at **7:00 AM IST**.

---

## 🔄 Workflow Architecture
<img width="1196" height="609" alt="n8n workflow" src="https://github.com/user-attachments/assets/da1ca18a-cf70-442b-a8f2-7d8733685fbe" />

```text
Schedule Trigger (7:00 AM IST)
       │
       ▼
   RSS Read (Google News AI Feed)
       │
       ▼
     Limit (Top 10 Articles)
       │
       ▼
   Aggregate (Combine Items)
       │
       ▼
Basic LLM Chain ◄── Google Gemini Chat Model (gemini-3.1-flash-lite)
       │
       ▼
 Send a message (Gmail HTML Digest)
