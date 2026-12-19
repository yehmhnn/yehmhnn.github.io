---
title: Why Decoder-Only Transformer?
created: 2026-07-14 23:13
tags file:
  - "[[LLM]]"
---
The original Transformer, introduced in the 2017 paper _Attention Is All You Need_, was designed for tasks like translating English into French.

It had **two separate parts**:

- **Encoder (Reader):** Reads the entire English sentence and builds a representation of its meaning.
    
- **Decoder (Writer):** Uses that representation to generate the French translation, one token at a time.
    

But modern generative LLMs, such as GPT and LLaMA, typically use a **Decoder-Only architecture**.

Why? Because researchers discovered that a Decoder can both process the input text and generate new text without needing a separate Encoder.

## 1. One Tower Instead of Two

In the original Transformer, the Encoder and Decoder have different responsibilities.

```mermaid
flowchart TD
    A["English input"] --> B["Encoder"]
    B -->|"Context representations"| C["Decoder"]
    D["Previous French tokens"] --> C
    C --> E["Next French token"]
```

The Encoder reads the source sentence, while the Decoder generates the translation using both the Encoder's representations and the French tokens generated so far.

In a **Decoder-Only Transformer**, there is no separate Encoder.

```mermaid
flowchart TD
    A["Prompt + previous tokens"] --> B["Decoder-Only Transformer"]
    B --> C["Predict next token"]
    C --> D{"EOS generated?"}
    D -->|"No: append token"| A
    D -->|"Yes"| E["Stop"]
```

Instead of separating reading and writing, the model treats everything as **one continuous sequence**.

For example:

- **Prompt:** `The capital of France is`
    
- **Generated continuation:** `Paris.`
    

The model reads the prompt as context and predicts what comes next.

> [!important] Key Idea  
> A Decoder-Only Transformer uses the **same architecture** to process the prompt and generate the response. It doesn't need a separate Encoder to understand the input context.

## 2. Removing Cross-Attention Makes the Architecture Simpler

In the original Transformer, the Decoder contains a special layer called **Cross-Attention**.

This layer connects the Decoder to the Encoder:

- **Queries (Q):** Come from the Decoder's current hidden representations.
    
- **Keys (K) and Values (V):** Come from the Encoder's output.
    

Cross-attention allows the Decoder to look at relevant parts of the input sentence when generating its next token.

```mermaid
flowchart TD
    A["Encoder output"] -->|"Keys + Values"| C["Cross-Attention"]
    B["Decoder hidden states"] -->|"Queries"| C
    C --> D["Updated decoder representations"]
```

But Decoder-Only models don't have a separate Encoder, so they don't need this cross-attention layer.

Instead, they use **Causal Self-Attention**:

- Every token can attend to itself and earlier tokens.
    
- Tokens cannot attend to future tokens.
    
- The prompt and generated response are processed within the same sequence.
    

This offers several advantages:

- **Simpler architecture:** Only one Transformer stack is needed.
    
- **Unified processing:** The same attention mechanism handles both prompt and response.
    
- **Convenient scaling:** A single architecture can be optimized for large-scale language modeling.
    

> [!note] Important  
> Removing Cross-Attention simplifies the architecture, but it does not automatically make every Decoder-Only model smaller or faster. Performance also depends on model size and implementation.

## 3. Predicting the Next Token Also Teaches Understanding

Originally, the Encoder was useful because it could read a sentence **bidirectionally**.

For example, when processing the word `bank`, an Encoder can examine words before and after it to determine whether it means a financial institution or a riverbank.

A Decoder uses **Causal Attention**, meaning it only sees tokens up to the current position.

So how can a Decoder understand complicated text without looking ahead?

The answer is **Next-Token Prediction**.

During training, the model repeatedly learns to predict the next token in enormous amounts of text.

For example:

`The capital of France is` → `Paris`

But real training examples are much more complicated, involving code, mathematics, scientific explanations, stories, and conversations.

To make good predictions, the model benefits from learning:

- Grammar and relationships between words.
    
- Facts and concepts.
    
- Context across long passages.
    
- Patterns useful for reasoning and problem-solving.
    

As models and datasets became larger, researchers found that this simple training objective could produce powerful general-purpose language models.

> [!important] Key Idea  
> A Decoder doesn't need a separate Encoder to learn useful language representations. By repeatedly learning what comes next, it can also learn patterns needed to understand and respond to complex inputs.

However, Encoders are still useful for tasks such as classification, search, and text representation. They have not disappeared from AI.

## 4. How Decoder-Only Models Work During Training and Inference

The architecture stays essentially the same, but how we feed tokens into it changes.

### During Training: Predict Many Tokens in Parallel

Suppose the training sentence is:

`I want to eat pizza <EOS>`

The model receives:

**Input:** `<BOS> I want to eat pizza`

It learns to predict:

**Target:** `I want to eat pizza <EOS>`

The target sequence is shifted by one position relative to the input.

Because of **Causal Self-Attention**, each position can only access the current and previous tokens.

This allows the model to learn multiple next-token predictions in one forward pass.

```
flowchart TD
    A["Entire input sequence"] --> B["Token Embeddings"]
    B --> C["Decoder-Only Transformer"]
    C --> D["Predict next token at every position"]
    D --> E["Compare predictions with targets"]
    E --> F["Calculate loss"]
    F --> G["Backpropagation: update weights"]
```

**Important:** During standard training, the model does not feed its predicted tokens back into its input. It uses the correct training tokens (teacher forcing) to calculate predictions and learning errors.

### During Inference: Generate One Token at a Time

During inference, the model does not know the correct continuation.

Instead, it starts with the prompt and repeatedly predicts the next token.

For example:

1. `I want to eat` → predicts `pizza`
    
2. `I want to eat pizza` → predicts `.`
    
3. `I want to eat pizza.` → predicts `<EOS>` and stops.
    

The generated token is appended to the sequence and used as context for the next prediction.

This is called **Autoregressive Generation**.

> [!tip] Training vs. Inference
> 
> - **Training:** Predict the next tokens at many positions in parallel, compare them with the correct targets, and update the model's weights.
>     
> - **Inference:** Predict one new token, append it to the context, and repeat until generation stops.
>     
> 
> `<BOS>` means Beginning of Sequence, and `<EOS>` means End of Sequence. Their exact names and usage vary between models.

## 5. KV Caching Makes Generation Faster

During inference, the model repeatedly uses the previous tokens to predict the next one.

Without optimization, repeatedly recalculating attention information for all earlier tokens would waste computation.

This is where **[[KV Caching]]** helps.

In self-attention, tokens are transformed into three types of vectors:

- **Query (Q):** What information is the current token looking for?
    
- **Key (K):** What information can each token be matched against?
    
- **Value (V):** What information can each token contribute?
    

With KV caching:

1. The model processes the prompt and stores its attention Keys and Values.
    
2. When generating a new token, it reuses the stored Keys and Values.
    
3. It calculates new attention information only for the new token, rather than recomputing all previous tokens.
    
4. The cache grows as new tokens are generated.
    

```
flowchart TD
    A["Process initial prompt"] --> B["Store Keys and Values in KV Cache"]
    B --> C["Generate next token"]
    C --> D["Add new token's K and V to cache"]
    D --> E{"Finished?"}
    E -->|"No"| C
    E -->|"Yes"| F["Stop"]
```

This makes autoregressive generation much more efficient, especially for long prompts and responses.

> [!note] Important  
> KV caching is **not exclusive to Decoder-Only models**. Encoder–Decoder Transformers can also cache attention information. The Encoder can process its input once, and the Decoder can reuse both the Encoder's representations and previously cached decoder states.

## 6. Why Decoder-Only Became So Popular

Decoder-Only Transformers became especially successful for general-purpose generative AI because they combine several useful properties:

|Advantage|Why it matters|
|---|---|
|Simple architecture|Only one Transformer stack is required|
|Unified input and output|Prompt and response form one continuous sequence|
|Next-token training|Can learn from massive amounts of text without manually labeled answers|
|Causal Self-Attention|Supports autoregressive text generation|
|KV caching|Reduces repeated computation during inference|
|Scalable training|Works well with large datasets, models, and optimized GPU systems|

This doesn't mean that Decoder-Only Transformers are always superior.

- **Encoder-Only models** remain useful for understanding and representing text.
    
- **Encoder–Decoder models** remain useful for tasks such as translation and other sequence-to-sequence problems.
    
- **Decoder-Only models** are particularly well suited to flexible, general-purpose text generation.
    

## In Summary: One Model That Reads and Writes

The original Transformer separated the system into two parts:

**Encoder (Reader) + Decoder (Writer)**

Modern Decoder-Only language models simplify this into:

**One Decoder that reads the context and predicts what comes next.**

The most important concepts to remember are:

1. The Encoder is not strictly necessary for learning useful language representations.
    
2. Decoder-Only models use Causal Self-Attention instead of Encoder–Decoder Cross-Attention.
    
3. During training, the model learns from many next-token predictions in parallel.
    
4. During inference, it generates tokens one by one through an autoregressive loop.
    
5. KV caching makes this repeated generation more efficient.
    

> [!abstract] Final Takeaway  
> **Decoder-Only Transformers became popular because one scalable architecture can learn from massive amounts of text, process prompts, and generate responses—all using the same fundamental next-token prediction mechanism.**

