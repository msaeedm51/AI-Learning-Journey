# AI Basics

## What is LLM?

A **Large Language Model (LLM)** is a type of artificial intelligence model trained on huge text datasets using deep learning (usually transformer architectures).

### Capabilities

- Text Generation (Chatbots, Content Creation)
- Summarization and Translation
- Code Generation and Debugging
- Question Answering and Reasoning

### Examples

- GPT (OpenAI)
- Claude (Anthropic)
- Gemini (Google)
- LLaMA (Meta)
- BERT

---

## How It Works

1. **Tokenization** → Breaks text into tokens (subword units).
2. **Training** → Learns statistical patterns and relationships between tokens across billions of examples.
3. **Attention Mechanism** → Transformer architecture uses “attention” to weigh which words matter most in context.
4. **Prediction** → Generates text by predicting the next token, one step at a time, creating coherent sentences.

![LLM Workflow Diagram](img/LLM_Process_Cycle.png)

---

## What is a Token?

The smallest unit of text an LLM processes.  
LLMs don’t see text as whole sentences; they see sequences of tokens.

### Examples

- A token can be a single word (`dog`), part of a word (`ing`), or punctuation (`.`).
- `"Hello world"` might become:  
  `["Hello", " world"]`

👉 **Note:** AI pricing and limits depend on tokens.  
🔗 [Token Calculator](https://tiktokenizer.vercel.app/)

---

## What is a Context Window?

The maximum number of tokens the model can “remember” at once.  
Think of it as the model’s **short-term memory**.

### Examples

- GPT‑3 → ~4,000 tokens
- GPT‑4 → up to ~128,000 tokens (depending on version)

### Why It Matters

- If input + output exceeds the context window, older parts of the conversation get “forgotten.”
- Larger context windows allow handling long documents, entire books, or extended conversations.

---

## What is Temperature?

A parameter that controls the **creativity vs. predictability** of the model’s output.

### Range

- Usually between **0 and 1** (sometimes higher).

### Effects

- **Low temperature (~0):** Deterministic, safe, repetitive. Picks the most likely next token.
- **High temperature (~1):** Random, creative, diverse. Explores less likely tokens.

### Example

**Prompt:** “Write a poem about the moon.”

- **Temp 0:**  
  _“The moon is bright. It shines at night.”_
- **Temp 1:**  
  _“Silver lantern drifting through velvet skies, whispering secrets to restless tides.”_
