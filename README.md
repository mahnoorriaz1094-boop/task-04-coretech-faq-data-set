# CoreTech FAQ Rule-Based Chatbot

A Python rule-based chatbot that answers customer support questions about **CoreTech** services using keyword matching and fuzzy string similarity.

---

## 📁 Files in this Repository

| File | Description |
|------|-------------|
| `coretech_chatbot.py` | Main chatbot script (run in terminal) |
| `coretech_faq.csv` | FAQ dataset with 27 questions and answers |
| `coretech_colab_notebook.py` | Colab-friendly version with 5 runnable cells |
| `README.md` | Project documentation |

---

## ✅ Features

- 📋 **27 FAQ entries** across 15+ CoreTech service categories
- 🔑 **Keyword matching** — scores answers by how many keywords match
- 🔍 **Fuzzy matching** — handles typos and rephrased questions
- 🤖 **Intent detection** — greetings, thanks, and exit handled separately
- 🔄 **Fallback responses** — rotating replies when no match is found
- 💬 **Continuous conversation** — chat until you type `bye` or `exit`

---

## 🚀 How to Run

### Option 1 — Google Colab (Recommended for internship)
1. Open [Google Colab](https://colab.research.google.com)
2. Upload `coretech_colab_notebook.py`
3. Run each cell from top to bottom
4. Change the question in **Cell 4** and re-run to chat

### Option 2 — Terminal / Local Python
```bash
python coretech_chatbot.py
```
Make sure `coretech_faq.csv` is in the same folder.

---

## 💬 Example Questions to Ask

- "What cloud services do you offer?"
- "How much does it cost?"
- "Is there a free trial?"
- "Tell me about cybersecurity"
- "Do you support Docker and Kubernetes?"
- "What is your uptime guarantee?"

---

## 🗂️ FAQ Categories Covered

Cloud Services · Pricing · Support · Cybersecurity · Software Development ·
Refund Policy · Uptime · Data Backup · Domain · Email Hosting · Free Trial ·
SSL Certificate · Scalability · Data Center · API · IT Consulting ·
Cloud Migration · Managed Services · Payment Methods · Compliance ·
VPS · Dedicated Server · Control Panel · Partnerships · DevOps · Onboarding · SLA

---

## 🛠️ Tech Stack

- Python 3.x
- `csv` — read FAQ dataset
- `re` — normalize user input
- `difflib.SequenceMatcher` — fuzzy string matching

---

## 👩‍💻 Internship Task

This project was built as part of an internship task to:
- Create a FAQ dataset with 25+ Q&A pairs
- Build a rule-based chatbot using keyword and fuzzy matching
- Handle unknown questions gracefully
- Maintain conversation until the user exits
