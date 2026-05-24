1. What is LLM?
   A type of artificial intelligence model trained on huge text datasets using deep learning (usually transformer architectures).

Capabilities:

1. Text Generation (Chatbots, Content Creation)

2. Summarization and Translation

3. Code Generation and Debugging

4. Question Answering and Reasoning

Examples: GPT (OpenAI), Claude (Anthropic), Gemini (Google), LLaMA (Meta), BERT.

How it works:

1. Tokenization → Breaks text into tokens (subword units).

2. Training → The model learns statistical patterns and relationships between tokens across billions of examples.

3. Attention Mechanism → The transformer architecture uses “attention” to weigh which words matter most in context.

4. Prediction → The model generates text by predicting the next token, one step at a time, creating coherent sentences.

5. What is Token?
   The smallest unit of text an LLM processes. When we send text to LLM it converts it into tokens because LLM's dont see text as whole sentence they see sequence of tokens

Examples:

A token can be a single word (dog), part of a word (ing), or even punctuation (.).

"Hello world"

Might become:

["Hello", " world"]

AI pricing and limits depend on tokens.

https://tiktokenizer.vercel.app/ for Token calculation

3. What is Context Window?
   The maximum number of tokens the model can “remember” at once. can say Model short term memory
   Examples:

GPT-3 had a context window of ~4,000 tokens.

GPT-4 can handle up to ~128,000 tokens (depending on version).

Why it matters:

If your input + output exceeds the context window, older parts of the conversation get “forgotten.”

Larger context windows allow handling long documents, entire books, or extended conversations.

4. What is Temprature
   Temprature is a parameter that controls the creativity vs. predictability of the model’s output.

Range: Usually between 0 and 1 (sometimes higher).

Effects:

Low temperature (≈0): Output is deterministic, safe, and repetitive. The model picks the most likely next token.

High temperature (≈1): Output is more random, creative, and diverse. The model explores less likely tokens.

Example:

Prompt: “Write a poem about the moon.”

Temp 0: “The moon is bright. It shines at night.”

Temp 1: “Silver lantern drifting through velvet skies, whispering secrets to restless tides.”
