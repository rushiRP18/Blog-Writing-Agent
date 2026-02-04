

---

```markdown
# 🧠 Agentic AI Blog Writing System

An end-to-end **Agentic AI system** that autonomously plans, researches, writes, and assembles long-form technical blogs using **LangGraph** and **LLMs**, with minimal human input.

The system demonstrates how **multi-agent workflows** can be orchestrated to perform complex content generation tasks in a structured, scalable, and observable way.

---

## 🚀 Features

- **Agentic Workflow using LangGraph**
  - Router → Research → Orchestrator → Parallel Workers → Reducer
  - Dynamic decision-making based on topic and recency

- **Autonomous Blog Generation**
  - Structured blog planning with section-wise goals
  - Parallel generation of detailed sections
  - Reducer-based aggregation into a single coherent blog

- **Web Research Integration**
  - Optional live research using Tavily API
  - Evidence-aware content generation for up-to-date topics

- **Image-Aware Blog Assembly**
  - Automatic decision on where diagrams/images improve clarity
  - Placeholder-based image insertion into Markdown output

- **Interactive Streamlit Interface**
  - Visualize agent execution flow
  - Inspect generated plans, evidence, and sections
  - Preview and download final Markdown blogs with images

---

## 🧩 System Architecture

```

User Topic
↓
Router Agent
↓
(Research Agent – optional)
↓
Orchestrator Agent (Blog Plan)
↓
Parallel Worker Agents (Section Writing)
↓
Reducer Agent (Merge + Images)
↓
Final Markdown Blog

```

Each agent operates with a clearly defined responsibility and shared state, enabling modular and scalable design.

---

## 🛠️ Tech Stack

- **Programming Language:** Python  
- **Agentic Frameworks:** LangGraph, LangChain, LangSmith  
- **LLMs:** OpenAI / Ollama (local LLMs supported)  
- **Data Validation:** Pydantic  
- **Web Research:** Tavily API  
- **Frontend:** Streamlit  
- **Output Format:** Markdown  
- **Version Control:** Git, GitHub  

---

## 📂 Project Structure

```

.
├── bwa_backend.py      # LangGraph agent workflow (core logic)
├── bwa_frontend.py     # Streamlit UI for interaction and visualization
├── images/             # Generated images for blogs
├── *.md                # Generated blog markdown files
└── README.md

````

---

## ▶️ How to Run

### 1️⃣ Clone the repository
```bash
git clone https://github.com/rushiRP18/Agentic-Blog-Writer.git
cd Agentic-Blog-Writer
````

### 2️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Set environment variables

Create a `.env` file:

```env
OPENAI_API_KEY=your_api_key
TAVILY_API_KEY=your_tavily_key   # optional
```

(Optional) If using local LLMs:

```bash
ollama run llama3
```

---

### 4️⃣ Run the application

```bash
streamlit run bwa_frontend.py
```

---

## 📸 Example Use Case

* Enter a technical topic (e.g., *“Generative AI Architectures”*)
* System decides whether research is required
* Agents collaboratively generate:

  * Blog outline
  * Section-wise content
  * Images and diagrams
* Download a **fully formatted Markdown blog** ready for publishing

---

## 🎯 Why This Project Matters

This project showcases:

* Real-world **Agentic AI system design**
* Multi-agent coordination and state management
* Practical use of LLMs beyond simple chatbots
* Strong foundations in **AI systems engineering**

It is ideal for demonstrating skills relevant to **GenAI Engineer**, **AI Engineer**, and **Applied ML** roles.

---

## 📌 Future Enhancements

* Provider fallback for image generation
* Async agent execution
* Blog publishing integrations (Dev.to, Medium)
* Fine-grained cost and latency monitoring

---

## 👤 Author

**RP**
B.Tech CSE (AI & ML)
🔗 GitHub: [https://github.com/rushiRP18](https://github.com/rushiRP18)

---

⭐ If you found this project useful, consider starring the repository!

```

---

If you want, I can also:
- tailor this README for **research labs**
- simplify it for **startup recruiters**
- or add **architecture diagrams + screenshots section**

Just tell me what you want next.
```
