

# 📄 Customer Support AI Evaluation (Promptfoo)

## 🚀 Overview

This project tests a **customer support AI system** using Promptfoo.
It checks if LLM responses are correct, polite, and useful across different customer scenarios.

---

## ⚙️ Tech Stack

* Promptfoo (LLM evaluation)
* Groq & Gemini APIs
* Ollama (local embeddings)
* PowerShell (setup & env variables)

---

## 📦 Setup

### 1. Install Promptfoo

```bash
npm install -g promptfoo
```

---

### 2. Setup API Keys (PowerShell)

#### Groq

```powershell
$env:GROQ_API_KEY="your_key"
```

#### Google Gemini

```powershell
$env:GEMINI_API_KEY="your_key"
```

---

### 3. Install Ollama (Local)

```bash
winget install Ollama.Ollama
```

Pull embedding model:

```bash
ollama pull nomic-embed-text
```

Start Ollama:

```bash
ollama serve
```

---

## 🧪 Run Evaluation

### Run tests

```bash
promptfoo eval
```

### View results

```bash
promptfoo view
```

---

## 🧠 What We Test

* Refund requests
* Angry customer handling
* Order tracking
* Damaged/wrong items
* Email format validation (regex)
* Order cancellation

---

## 📊 Assertion Types

* **Regex** → checks formats (like email)
* **Contains / Not Contains** → keyword checks
* **Similarity** → semantic matching
* **LLM Rubric** → AI judge for quality & tone

---

## 🎯 Goal

To evaluate how well AI behaves in **real customer support situations** using automated testing.

---
