# 1 => What is a transformer?
Think of a Transformer as the core engine inside most modern LLMs.

You type:

> “The animal was tired, so it stopped walking.”

The model does not initially understand “animal,” “tired,” or what “it” refers to the way you do. It sees tokens. The Transformer’s job is to repeatedly process those tokens so that each token can understand which other tokens matter to it, build richer context, and finally predict what should come next.

A useful visual pipeline is:

**Text → Tokens → Embeddings → Transformer blocks → Output probabilities → Next token**

Inside each Transformer block, two major things happen.

First, **attention** lets tokens look at other relevant tokens. So when processing “it,” the model can give more importance to “animal” than to an unrelated word.

Second, a **feed-forward network** further transforms what each token has learned. You can think of attention as “gather the relevant context,” and the feed-forward part as “process that gathered information.”

This happens repeatedly across many layers.

So after one layer, the representation of “it” becomes slightly more informed. After many layers, it may encode that “it” refers to the animal, that the animal is tired, that tiredness explains why it stopped, and so on.

Then the final representation is converted into probabilities over possible next tokens.

For example, given:

**“The capital of France is”**

the Transformer might produce something conceptually like:

**Paris: 0.92**  
**London: 0.02**  
**France: 0.01**  
**others: 0.05**

The system chooses or samples the next token, appends it to the text, and runs the process again.

So generation is basically:

**understand current context → predict one token → append it → repeat**

Technically, a **Transformer is a neural-network architecture that processes sequences using attention mechanisms, allowing tokens to incorporate information from other relevant tokens in the context.**

One important mental model: the Transformer is not a database lookup engine and does not retrieve a stored sentence word-for-word every time. Its layers transform numerical representations of the current context and calculate what token is likely to come next.

For GenAI architecture, this matters because the Transformer is ultimately what processes everything you put into the prompt:

**System prompt + conversation + retrieved RAG chunks + tool results + user question**

All of those become tokens inside the context window. The Transformer then uses attention and its learned parameters to reason over that combined context.

That is why things like **context length, irrelevant RAG chunks, prompt size, latency, KV caching, and token cost** matter architecturally: you are controlling what information the Transformer has available to process.

### What I should remember for interviews

A Transformer is the neural-network architecture behind most modern LLMs. It converts tokens into contextual representations using repeated Transformer blocks, where attention lets tokens use information from other relevant tokens and feed-forward networks further process that information. The final representations are used to predict the next token, and generation repeats this process token by token.

---
# 2 => Why did transformers become the foundation of modern LLMs?
Imagine you want a model to understand:

> “The server restarted after the deployment because it ran out of memory.”

To understand “it,” the model may need information from several words earlier. Now imagine this is not one sentence, but a 50-page document, a RAG prompt with 20 chunks, or an agent conversation with tool outputs.

Older sequence models like RNNs and LSTMs processed text mainly **step by step**. That created two major problems: long-range information was harder to preserve, and training was slow because later tokens depended on earlier processing.

Transformers changed that.

Instead of forcing information to flow strictly one token at a time, a Transformer lets tokens directly examine other relevant tokens through **attention**.

So conceptually:

**Older approach:**  
token 1 → token 2 → token 3 → token 4 → token 5

Information has to travel through the chain.

**Transformer:**  
each token can directly consider many other tokens in the sequence.

That solved several things at once.

1. **Better long-range context**. A token can directly give attention to something much earlier instead of relying on information surviving many sequential steps.
2. **Much better training parallelism**. During training, many tokens in a sequence can be processed together rather than strictly one after another. That made it practical to train on enormous datasets using GPUs and TPUs.
3. **Transformers scale extremely well**. When researchers increased model size, training data, and compute, Transformer-based models kept improving in surprisingly predictable ways. That made them suitable for models with billions and later hundreds of billions of parameters.
4. **The same basic architecture turned out to be extremely flexible**. You could train it for language generation, translation, code, summarization, multimodal tasks, embeddings, tool use, and more.

That combination was the important part:

**attention + parallel training + scalability + general-purpose architecture**

None of those alone would have been enough.

For modern LLMs, there is another huge advantage: a Transformer can process a large **context window** containing many different sources of information.

For example:

**System instructions**
- **user question**
- **chat history**
- **RAG documents**
- **tool results**
→ **Transformer**

Attention lets the model relate information across all of those tokens.

That is one reason Transformers fit RAG and agent systems so naturally. You can inject external information into the context and let the model reason over it without retraining the model itself.

There is still an important limitation: attention becomes computationally expensive as the context becomes very large. So Transformers did not magically make long context free. This is why architecture discussions today include context-window size, prompt compression, RAG filtering, KV cache, and efficient attention techniques.

### What I should remember for interviews

Transformers became the foundation of modern LLMs because attention handles long-range relationships better than older sequential architectures, while the architecture also allows highly parallel training. More importantly, Transformers scale extremely well with additional data, parameters, and compute. Their ability to reason over large supplied contexts also makes them naturally suitable for modern systems such as RAG, agents, and tool-calling.

---
# 3 => What are the parts of a transformer?
Think of the Transformer as a stack of processing stages:

**Text → Tokens → Embeddings → Positional information → Transformer blocks → Output layer → Next-token probabilities**

The important part is that **most of the actual reasoning happens inside the repeated Transformer blocks**.

### 1. Tokenization

Input text:

> “The cat sat”

becomes tokens such as:

**["The", " cat", " sat"]**

The Transformer itself does not read raw text. It works on token IDs.

### 2. Embeddings

Each token ID is converted into a learned numerical representation called an **embedding**.

Conceptually:

**"cat" → representation containing learned information about "cat"**

At this point, however, the model still needs to know where the token appeared in the sequence.

### 3. Positional information

Attention by itself does not naturally understand order.

These two sentences contain similar words but mean different things:

> “Dog bites man.”  
> “Man bites dog.”

So the model adds information representing **where each token occurs**.

Modern models may implement this in different ways, such as rotary positional embeddings, but architecturally the purpose is the same:

**token meaning + token position**

Now the representations enter the main engine.
## 4. Transformer blocks

A model contains many Transformer blocks stacked one after another:

**Block 1 → Block 2 → Block 3 → ... → Block N**

Each block mainly contains:

**Attention → Feed-forward network**

with **normalization and residual connections** around them.

Let's open one block.
### A. Self-attention

Input:

**contextual representations of all current tokens**

Attention allows each token to determine:

> “Which other tokens should influence me?”

For:

> “The animal was tired, so it stopped.”

the representation of **“it”** may pay strong attention to **“animal.”**

Output:

**the same tokens, but now each representation contains information gathered from relevant surrounding tokens.**

There are normally multiple **attention heads** doing this simultaneously. Different heads can learn to focus on different kinds of relationships.

We can discuss Query, Key, and Value separately because that is the machinery used to calculate this attention.
### B. Feed-forward network

After attention has gathered useful context, every token goes through a small neural network.

A good mental model is:

**Attention = gather useful information from other tokens.**

**Feed-forward network = process what was gathered.**

Unlike attention, the feed-forward network processes each token representation individually.

Its output becomes an even richer representation.
### C. Residual connections

Instead of replacing the previous representation completely, the model keeps a path for the earlier information.

Conceptually:

**old representation + newly processed information**

This helps information survive through dozens or hundreds of layers and makes very deep Transformers trainable.
### D. Normalization

Normalization keeps the numerical signals flowing through the network at manageable scales.

For your architecture-level understanding:

**Normalization helps keep deep Transformer computation stable.**

You generally don't need to know the underlying math for GenAI architecture interviews.

Then the entire process repeats.

```text
Token representations
       ↓
   Attention
       ↓
Feed-forward network
       ↓
  Transformer block
       ↓
   Next block
       ↓
   Next block
       ↓
      ...
```

Every layer progressively changes what the tokens represent.

The token **“bank”**, for example, might initially just represent the general concept of a bank.

After processing:

> “I deposited money into the bank.”

its representation becomes biased toward **financial institution**.

But in:

> “We sat on the river bank.”

later Transformer layers push its representation toward **river edge**.

That changing representation is what we mean by **contextual understanding**.
## 5. Output layer

After the final Transformer block, the model has a rich representation for the current context.

For a generative LLM, that representation is converted into scores for every possible next token.

For:

> “The capital of France is”

the model might produce something conceptually like:

```text
Paris      very high
London     low
Berlin     low
France     low
...
```

These raw scores are called **logits**.

The logits are converted into probabilities, and the decoding strategy chooses the next token.

Then:

**new token gets appended → entire generation process continues**

So the full picture you should visualize is:

```text
Text
 ↓
Tokenizer
 ↓
Token IDs
 ↓
Embeddings
 +
Positional information
 ↓
┌─────────────────────┐
│ Transformer Block   │
│                     │
│ Attention           │
│ ↓                   │
│ Feed-Forward Network│
│                     │
│ + Residuals         │
│ + Normalization     │
└─────────────────────┘
 ↓
┌─────────────────────┐
│ Transformer Block   │
└─────────────────────┘
 ↓
       ... many ...
 ↓
Final representation
 ↓
Output layer
 ↓
Logits
 ↓
Probabilities
 ↓
Next token
```

One important detail: this describes the **decoder-style Transformer used by modern generative LLMs** such as GPT-style models. The original Transformer architecture also had a separate encoder and decoder. We'll want to distinguish **encoder-only, decoder-only, and encoder-decoder Transformers** later because that comes up in interviews.
### What I should remember for interviews

A generative Transformer consists of token embeddings and positional information followed by a stack of Transformer blocks. Each block mainly contains self-attention, which lets tokens exchange relevant context, and a feed-forward network that further processes each token, with residual connections and normalization helping deep networks remain stable. After the final block, an output layer produces logits over the vocabulary, which are used to select the next token.

---
# 4 => What happens to text before it enters a transformer?
Before text enters the Transformer itself, it goes through a small preprocessing pipeline:

**Raw text → Tokenization → Token IDs → Embeddings → Positional information → Transformer**

Take this input:

> “The cat is sleeping.”

The model cannot feed those characters directly into the Transformer. It first needs to convert them into numerical representations.
### 1. Raw text is tokenized

The tokenizer breaks text into **tokens**.

Conceptually, it might become:

```text
"The"
" cat"
" is"
" sleeping"
"."
```

A token is not always a whole word. It may be:

- a whole word,
- part of a word,
- punctuation,
- whitespace combined with a word,
- or occasionally a single character.

For example:

> “unbelievable”

might be split into something conceptually like:

```text
"un"
"believ"
"able"
```

The exact split depends on the tokenizer used by that model.

This matters architecturally because LLM limits and pricing are based primarily on **tokens, not characters or words**.
### 2. Each token becomes a token ID

The model has a fixed vocabulary.

Imagine a tiny vocabulary:

```text
"The"       → 145
" cat"      → 782
" is"       → 318
" sleeping" → 9214
"."         → 13
```

So:

> “The cat is sleeping.”

becomes:

```text
[145, 782, 318, 9214, 13]
```

These numbers are just identifiers.

Token ID `782` doesn't mean "catness = 782." It simply says:

> “Use vocabulary entry number 782.”

The Transformer still cannot do much useful reasoning with those IDs directly.
### 3. Token IDs become embeddings

Each token ID is used to look up a learned **embedding**.

You can visualize the embedding as the model's internal representation of that token.

So instead of:

```text
782
```

the model now gets something conceptually like:

```text
"cat"
→ learned numerical representation
```

During training, tokens used in similar linguistic situations develop representations that allow the model to work with relationships between them.

A simplified mental model might be:

```text
cat → animal-ish, living-thing-ish, noun-ish
dog → animal-ish, living-thing-ish, noun-ish
server → machine-ish, computing-ish
```

That is only intuition. Technically, an embedding is a learned vector of numbers; it does not contain explicit labelled fields such as `"animal = true"`.
### 4. Position information is added

Now imagine:

> “Dog bites man.”

versus:

> “Man bites dog.”

The same words occur, but the meaning changes because their **positions** change.

So the model also needs information telling it:

```text
Dog → position 1
bites → position 2
man → position 3
```

Modern Transformers may encode position using techniques such as **RoPE — Rotary Positional Embeddings** rather than simply adding a position number.

You don't need the math yet. The important idea is:

> The model receives both information about **what the token is** and **where it occurs relative to other tokens**.
### 5. Only now does it enter the Transformer blocks

So by the time your text reaches self-attention, the Transformer is no longer seeing:

> “The cat is sleeping.”

It is effectively receiving something like:

```text
token representation + positional information
token representation + positional information
token representation + positional information
...
```

**Embedding gives the token its starting representation.**

**Transformer layers turn that into a contextual representation.**
### 6. RAG applicability

For a real RAG system, there is another useful architectural point.

Suppose your application constructs:

```text
System prompt
+
Chat history
+
Retrieved documents
+
User question
```

To your application these look like separate pieces.

Before entering the model, however, they are assembled into an input sequence and tokenized.

So conceptually:

```text
System prompt ─────┐
Chat history ──────┤
RAG chunks ────────┼→ combined input → tokenizer → tokens → Transformer
User question ─────┘
```

The Transformer ultimately sees a sequence of tokens, not your application-level concepts such as `"RAG document"` or `"system prompt"`.

Special tokens or model-specific formatting can mark boundaries and roles, but fundamentally everything becomes tokens.

This is why excessive chat history, irrelevant retrieved chunks, verbose tool outputs, and huge system prompts all consume the same scarce resource:

**the model's context window.**
### What I should remember for interviews

Before text reaches a Transformer, a tokenizer converts it into tokens and maps those tokens to vocabulary IDs. Those IDs are converted into learned embeddings, and positional information is incorporated so the model understands token order. The resulting representations enter the Transformer blocks, where attention turns those initial token representations into context-dependent ones.

---
# 5 => What are tokens, token IDs, and embeddings?
Refer above answer for what these 3 are. I am only adding extra details here. (Don't want to repeat again)
## Why can't we just feed token IDs into the Transformer?

Imagine:

```
cat → 782
dog → 783
```

Because the numbers happen to be close, should the model conclude that cats and dogs are similar?

No.

And:

```
cat → 782
tiger → 14893
```

The IDs are far apart, but semantically cat and tiger are related.

Token IDs are arbitrary identifiers.

Embeddings solve this by giving the model a representation whose structure was **learned during training**.

So:

```
Token ID
   ↓
"What token is this?"

Embedding
   ↓
"What useful learned representation should I start with for this token?"
```

---

## One important distinction: embedding is not yet full contextual meaning

Suppose we have:

> “I deposited money in the bank.”

and:

> “We sat beside the river bank.”

The token `"bank"` starts with roughly the same learned token embedding in both sentences.

But its actual meaning depends on context.

So the process is:

```
"bank"
 ↓
initial embedding
 ↓
Transformer layers examine surrounding tokens
 ↓
contextual representation
```

In the first sentence:

```
money + deposited + bank
→ financial institution
```

In the second:

```
river + beside + bank
→ edge of a river
```

This distinction is important:

**Embedding = starting representation.**

**Transformer output = context-aware representation.**

---

## Why should a GenAI architect care?

These three concepts appear everywhere.

When someone says:

**“This prompt is 8,000 tokens”**

they mean the tokenizer produced roughly 8,000 text units.

When someone says:

**“The model has a 128k context window”**

they mean the model can process approximately that many tokens in one context.

And when you build RAG:

```
Document
 ↓
chunks
 ↓
embedding model
 ↓
vector embeddings
 ↓
vector database
```

you encounter another kind of embedding.

There is an important distinction we'll cover separately:

**Token embeddings inside the Transformer** are representations of individual tokens.

**RAG embeddings** usually represent entire chunks, sentences, or documents so you can perform semantic similarity search.

Same general idea—learned numerical representations—but used for different purposes.

### What I should remember for interviews

Tokens are the pieces of text produced by a tokenizer. Token IDs are arbitrary vocabulary identifiers assigned to those tokens, while embeddings are learned numerical representations that give the model useful semantic starting information. Token embeddings are then transformed by the Transformer into contextual representations based on the surrounding tokens.

---
# 6 => What is self-attention in simple terms?
Consider:

> “The animal was tired, so it stopped walking.”

When you read **“it”**, you immediately understand that **“it” refers to “the animal.”**

A Transformer does not start with that understanding. It sees token representations. So when it reaches **“it”**, it needs a mechanism to ask:

> “Which other tokens in this sentence matter most for understanding me?”

Without self-attention, each token would be processed mostly from its own local representation, and the model would struggle to connect related words across the sequence.

With self-attention, the token for **“it”** can look at the other tokens:

```text
The
animal   ← very relevant
was
tired    ← somewhat relevant
so
it       ← current token
stopped
walking
```

The model gives different amounts of importance to different tokens. Conceptually, it may decide:

```text
"animal"  → high attention
"tired"   → medium attention
"the"     → low attention
```

Then the representation of **“it”** is updated using information from those relevant tokens.

So it stops being just:

**“it”**

and becomes more like:

**“it, referring to that tired animal in this sentence.”**

That is the core idea.

And every token can do this, not just `"it"`.

For example:

> “The database became slow after the cache failed.”

The token representing **“slow”** might use information from `"database"` and `"cache failed"` to build its contextual meaning.

This is why it is called **self-attention**: the sequence is paying attention to **other tokens within the same sequence**.

Technically, self-attention is the mechanism that lets each token compute how relevant other tokens in the current sequence are, then combine information from those tokens to produce a more context-aware representation.

One simplification to keep in mind: the model is not literally thinking, _“animal is important.”_ Underneath, it calculates attention scores using learned Query, Key, and Value representations. But that machinery exists to achieve roughly the behavior we just visualized.

For GenAI architecture, this matters because attention is how the model connects information across your prompt:

**User question ↔ RAG chunk ↔ system instruction ↔ earlier conversation ↔ tool output**

If a relevant fact is somewhere in the context, attention is one of the main mechanisms that allows the model to use it when generating the answer.

### What I should remember for interviews

Self-attention lets each token look at other tokens in the same context and decide which ones are relevant to understanding it. It then combines information from those relevant tokens to create a context-aware representation. This is what allows Transformers to capture relationships even between tokens that are far apart in the sequence.

---
# 7 => Why is self-attention useful for understanding context?
It’s useful because **context changes what a token means**, and self-attention is how the model lets surrounding tokens influence that meaning.

Take just one word:

> “bank”

By itself, it is ambiguous.

Now compare:

> “I deposited money in the bank.”

and:

> “We sat on the river bank.”

The token starts from roughly the same initial embedding, but the surrounding words are different. Self-attention lets `"bank"` pull in different signals from its context.

In the first sentence, words like:

**deposited → money → bank**

push the representation toward **financial institution**.

In the second:

**river → sat beside → bank**

push it toward **river edge**.

So the important point is not merely that tokens can “look at other tokens.” The useful part is that **their internal representation gets rewritten based on the surrounding context**.

This happens repeatedly across Transformer layers. Early layers may capture fairly local relationships. Later layers can build richer ones involving syntax, meaning, instructions, relationships across paragraphs, and so on.

That becomes especially important in LLM applications. Suppose your prompt contains:

> “Refunds are normally allowed within 30 days.”  
> “For enterprise customers, the limit is 90 days.”  
> “Customer X is an enterprise customer.”  
> “Can Customer X get a refund after 60 days?”

The model needs to connect:

**Customer X → enterprise → 90-day rule → 60 days is allowed**

Self-attention helps information from those separate tokens influence the representation being used to answer the question.

A limitation follows from this too: simply putting information somewhere in the context does **not** guarantee the model will use it correctly. If you dump 50 irrelevant RAG chunks around one useful chunk, the relevant information has to compete with a lot of noise. That is one reason retrieval quality and context construction matter so much.

### What I should remember for interviews

Self-attention is useful because token meaning depends on surrounding context. It allows the representation of a token to change based on relevant information elsewhere in the sequence, which helps the model resolve ambiguity and connect facts across the prompt. In RAG systems, this is also why giving the model focused, relevant context is better than simply stuffing more documents into the context window.

---
# 8 => What are Query, Key, and Value conceptually?
Use one sentence:

> “The animal was tired, so it stopped walking.”

Focus on the token **“it.”**

For self-attention to work, `"it"` needs a way to decide which other tokens are relevant. Query, Key, and Value are the three roles used to do that.

Think of them like this:

- **Query = what am I looking for?**
- **Key = what kind of information do I represent?**
- **Value = what information should I contribute if I am relevant?**

For the token `"it"`:

**Query of “it”** might encode something like:

> “I am a pronoun. Which earlier token is likely my referent?”

Now every other token has a **Key**.

Conceptually:

```text
"animal" → Key says: noun, entity, possible referent
"tired"  → Key says: adjective/state
"so"     → Key says: connector
```

The model compares the **Query of “it”** with the **Keys of the other tokens**.

The key for `"animal"` matches strongly.

So `"animal"` gets a high attention score.

Then comes the **Value**.

The Value is the actual information that `"animal"` contributes to `"it"` once the model decides it matters.

So the flow is:

```text
"it" creates Query
       ↓
Query compared with Keys of other tokens
       ↓
"animal" gets strong match
       ↓
Value from "animal" contributes strongly
       ↓
representation of "it" becomes more context-aware
```

The important distinction is this:

**Key is used to decide relevance.**

**Value is the information you actually take from that token.**

A useful analogy is search, but only as a simplified mental model.

Imagine searching a catalog.

Your search request is the **Query**.

Each item has searchable metadata—that is like the **Key**.

Once an item matches, the actual content you retrieve is like the **Value**.

But technically, the Transformer does not create human-readable queries like `"find the noun this pronoun refers to"`. Query, Key, and Value are learned numerical representations produced from each token.

Also, every token gets all three.

So `"animal"` itself has:

```text
Query(animal)
Key(animal)
Value(animal)
```

And `"it"` has:

```text
Query(it)
Key(it)
Value(it)
```

When we are figuring out what should influence `"it"`, we mainly care about:

**Query(it) compared against Key(all tokens)**

Then we combine the corresponding **Values** based on how strong those matches were.

That is essentially the heart of attention.

### What I should remember for interviews

In self-attention, Query represents what a token is looking for, Key represents what each token can be matched on, and Value contains the information that token contributes if it is relevant. The model compares a token’s Query against other tokens’ Keys to calculate attention scores, then combines their Values according to those scores.

---
# 9 => What is the difference between encoder-only, decoder-only, and encoder-decoder transformers?
Use the same input to see the difference:

> “The database connection failed because the password was wrong.”

The three Transformer families differ mainly in **what they are optimized to do with input text**.

|Type|Main job|Typical use|
|---|---|---|
|Encoder-only|Understand input|classification, embeddings, search|
|Decoder-only|Generate text|LLM chat, coding, agents|
|Encoder-decoder|Read input, then generate transformed output|translation, summarization|

### Encoder-only

Pipeline:

**Input text → Encoder → contextual representation**

The model sees the whole input and builds rich representations of it.

For:

> “The database connection failed because the password was wrong.”

an encoder-only model is good at answering things like:

**What is this sentence about?**  
**Is this a database error or network error?**  
**What embedding represents this text?**

It is primarily designed for **understanding**, not free-form next-token generation.

BERT is the classic example.

For GenAI architecture, embedding models and rerankers often use encoder-style architectures because they need to understand text rather than generate long responses.

### Decoder-only

Pipeline:

**Input/context → Decoder → next token → next token → next token...**

Now give it:

> “The database connection failed because…”

It predicts what should come next.

Conceptually:

```text
"The database connection failed because"
                 ↓
             "the"
                 ↓
           "password"
                 ↓
              "was"
                 ↓
             "wrong"
```

This is the architecture behind GPT-style LLMs.

The key behavioral difference is that decoder-only models generate **autoregressively**: each new token is generated based on the tokens available before it.

That makes them ideal for:

- chat
- coding
- reasoning
- tool calling
- agents
- RAG answer generation

Most general-purpose modern LLMs you interact with are decoder-only or closely related to that design.

### Encoder-decoder

Here there are two major stages:

**Input → Encoder → internal representation → Decoder → generated output**

Suppose the input is:

> “The database connection failed because the password was wrong.”

and the task is:

> Translate this to French.

The encoder first processes the entire English sentence and builds a representation of what it means.

Then the decoder generates the French translation token by token.

So visually:

```text
English sentence
      ↓
   Encoder
      ↓
Meaning/context representation
      ↓
   Decoder
      ↓
French sentence
```

The decoder can pay attention to the encoder's output while generating.

That interaction is called **cross-attention**.

Models like T5 use this architecture.

It works very naturally when the problem looks like:

**input sequence → transformed output sequence**

For example:

**English → French**

**long document → summary**

**question/context → answer**

The easiest mental model is:

```text
Encoder-only
READ → UNDERSTAND

Decoder-only
READ WHAT EXISTS → CONTINUE / GENERATE

Encoder-decoder
READ → UNDERSTAND → GENERATE A NEW OUTPUT
```

There is also an important attention difference.

An encoder usually uses **bidirectional self-attention**. A token can use information from tokens both before and after it.

So in:

> “The bank beside the river flooded.”

the token `"bank"` can use `"river"` even though `"river"` comes later.

A decoder generating text cannot normally look into the future because those tokens do not exist yet.

So it uses **causal/masked self-attention**:

```text
Token 1 → can see token 1
Token 2 → can see 1,2
Token 3 → can see 1,2,3
Token 4 → can see 1,2,3,4
```

It cannot cheat by looking at the token it is supposed to predict.

This is one of the most important structural differences.

For a GenAI architect, you mostly need this mapping:

**Embedding / semantic understanding → often encoder**

**Chat / RAG generation / agents / tool calling → usually decoder-only LLM**

**Explicit sequence transformation → encoder-decoder can be a natural fit**

You generally do not need to choose the Transformer architecture yourself when using commercial LLM APIs, but understanding the difference explains why embedding models and generative models behave differently.

### What I should remember for interviews

Encoder-only Transformers are mainly optimized for understanding input and are common in embeddings and classification. Decoder-only Transformers generate autoregressively and are the dominant architecture for modern conversational LLMs, RAG generation, and agents. Encoder-decoder models first encode the input and then use a decoder with cross-attention to generate a transformed output, making them well suited to tasks such as translation and summarization.

---
# 10 => What are feed forward networks?
Take this sentence:

> “The bank beside the river was flooded.”

Self-attention helps the token **“bank”** gather useful context from words like **“river”** and **“flooded.”**

But gathering context is not the whole job.

After attention says, roughly, “these other tokens matter,” the model still needs to **transform that information into a more useful internal representation**.

That is where the feed-forward network comes in.

A good mental model is:

**Attention = collect relevant information from other tokens.**  
**Feed-forward network = process and refine that collected information for each token.**

So for `"bank"`:

```text
initial bank representation
        ↓
attention pulls in "river" and "flooded"
        ↓
context-enriched bank representation
        ↓
feed-forward network transforms it further
        ↓
representation becomes more strongly aligned with "river bank"
```

The important structural detail is that the feed-forward network works **independently on each token position**.

So after attention has mixed information across tokens:

```text
Token 1 → FFN
Token 2 → FFN
Token 3 → FFN
Token 4 → FFN
```

Each token goes through the same learned transformation, but one token's FFN processing does not directly inspect another token. Cross-token interaction already happened in attention.

Technically, the feed-forward network is a small neural network inside every Transformer block, usually made of a few learned linear transformations plus a nonlinear activation. You do not need the matrix math for architecture interviews.

What matters is this split:

**Self-attention answers:**  
“Which other tokens should influence me?”

**Feed-forward network answers:**  
“Given the information I now have, how should my own representation be transformed?”

This repeats in every Transformer layer:

```text
Attention
   ↓
Feed-forward network
   ↓
Next Transformer block
   ↓
Attention
   ↓
Feed-forward network
```

Over many layers, this repeated **context gathering + local transformation** is a large part of how richer representations emerge.

One useful architecture-level point: FFNs contain a very large share of an LLM's parameters and computation. So when you hear about techniques like **Mixture of Experts**, they often change the feed-forward part by routing tokens through only some expert FFNs instead of activating all of them.

### What I should remember for interviews

The feed-forward network is the per-token processing stage inside each Transformer block. Attention lets a token gather relevant information from other tokens, while the feed-forward network transforms that enriched representation independently for each token. Repeating attention and feed-forward processing across many layers gradually builds richer contextual representations.

---
# 11 => Why are GPT-style LLMs decoder-only?
Because their main job is:

**Given everything so far, predict what comes next.**

That matches a decoder-only architecture almost perfectly.

Imagine training on:

> “The capital of France is Paris.”

A GPT-style model is trained repeatedly on tasks like:

```text
"The" → predict "capital"
"The capital" → predict "of"
"The capital of" → predict "France"
"The capital of France" → predict "is"
"The capital of France is" → predict "Paris"
```

So the training objective itself is:

**previous tokens → predict next token**

A decoder already works that way because causal attention prevents it from looking at future tokens.

If the model is currently predicting `"Paris"`, it can see:

> “The capital of France is”

but not the answer token `"Paris"` itself.

That makes the architecture naturally suited to autoregressive generation.

There is another big reason: **you don't really need a separate encoder if the input and output can all be treated as one sequence.**

Suppose you ask:

> “Summarize this document: [document]”

A decoder-only model can treat everything as:

```text
Instruction
+
Document
+
Generated summary
```

Similarly:

```text
Question + RAG context + answer
```

or:

```text
Conversation + tool result + assistant response
```

It's all just one growing token sequence.

So instead of:

```text
Encoder handles input
        ↓
Decoder generates output
```

you can have:

```text
One Transformer stack
        ↓
process everything seen so far
        ↓
generate continuation
```

That is architecturally simpler.

And once decoder-only models became very large and were trained on huge amounts of text, something useful happened: next-token prediction turned out to teach them a surprisingly broad range of capabilities.

To correctly predict the next token across billions of examples, the model has to learn things like:

- language structure,
- facts,
- relationships,
- instruction patterns,
- code structure,
- reasoning patterns.

So the apparently simple objective:

**“predict the next token”**

can produce a very general-purpose model when scaled sufficiently.

There is also a practical scaling advantage. A company can train essentially one general-purpose model and express many tasks through prompting:

```text
Translate this...
Summarize this...
Classify this...
Write code...
Answer using these RAG documents...
Call this tool...
```

The model always performs fundamentally the same operation:

**process the context → generate the appropriate continuation.**

That simplicity is a major reason decoder-only models became dominant for general-purpose LLMs.

One nuance: this does **not** mean decoder-only is universally superior to encoder or encoder-decoder architectures. Encoder models can still be excellent for embeddings, classification, and reranking. Encoder-decoder designs can also be very efficient for particular sequence-to-sequence tasks.

Decoder-only won the general-purpose LLM race largely because **autoregressive generation + simple architecture + scalable pretraining + task flexibility** turned out to be an extremely powerful combination.

### What I should remember for interviews

GPT-style LLMs are decoder-only because their core training objective is autoregressive next-token prediction, which naturally matches causal self-attention. They don't need a separate encoder because instructions, context, RAG data, and generated output can all be represented as one token sequence. This makes the architecture relatively simple to scale while supporting many tasks through the same generate-the-next-token mechanism.

---
# 12 => What is autoregressive next-token prediction?
Imagine you type:

> “The capital of France is”

The model does **not** generate the whole answer at once.

It predicts just the next token.

So it may internally rank possibilities like:

```text
Paris      very likely
London     unlikely
Berlin     unlikely
...
```

It chooses:

> “Paris”

Now the context becomes:

> “The capital of France is Paris”

Then it predicts the next token again.

Maybe:

> “.”

So generation looks like:

```text
"The capital of France is"
        ↓
predict next token: "Paris"
        ↓
"The capital of France is Paris"
        ↓
predict next token: "."
        ↓
"The capital of France is Paris."
```

That repeated process is **autoregressive generation**.

“Autoregressive” basically means:

> each new output is generated based on the outputs that came before it.

This is important because every generated token becomes part of the context for generating the next one.

That creates both power and risk.

If the model starts correctly:

> “The database failed because the connection pool was exhausted…”

the next tokens are conditioned on that useful path.

But if it makes an early bad choice:

> “The database failed because the CPU…”

later tokens may continue building on that mistaken direction.

So errors can compound during generation.

Training works similarly in spirit. The model sees sequences and learns:

```text
Given these previous tokens
→ what token should come next?
```

For:

> “The cat sat on the mat.”

it learns predictions like:

```text
"The cat" → "sat"
"The cat sat" → "on"
"The cat sat on" → "the"
```

Technically, training is usually more parallelized than this visual sequence suggests; the model can learn predictions for many positions in the training sequence at once. But at inference time, output generation is fundamentally sequential because token N+1 depends on token N already having been generated.

That has an architectural consequence: **LLM decoding latency is inherently sequential.**

You can parallelize lots of work inside each Transformer pass, but you cannot fully generate token 100 before token 99 exists.

That is why output length directly affects response latency.

### What I should remember for interviews

Autoregressive next-token prediction means the model generates one token at a time, with each new token conditioned on all previous tokens in the context. The generated token is appended to the sequence and then used when predicting the next one. This sequential dependency is also why longer generated outputs increase inference latency.

---
# 13 => What is causal attention, and why can GPT only look backward?
Take this sentence during training:

> “The capital of France is Paris.”

Suppose GPT is trying to learn to predict **“Paris.”**

If it were allowed to look at the token `"Paris"` while making that prediction, the task would be pointless. It would already have the answer.

So GPT uses **causal attention**.

That means each token position is allowed to attend only to:

**itself + tokens before it**

and not to future tokens.

Visually:

```text
"The"       → can see: The
"capital"   → can see: The capital
"of"        → can see: The capital of
"France"    → can see: The capital of France
"is"        → can see: The capital of France is
"Paris"     → can see: The capital of France is Paris
```

It cannot do this:

```text
"is" → look ahead and see "Paris"
```

because `"Paris"` is what it is supposed to learn to predict.

### Why is it called "causal"?

Because information is only allowed to flow in the direction that generation actually happens:

**past → present → future**

Future information cannot influence an earlier prediction.

Underneath, GPT enforces this with a **causal mask**. The mask essentially tells attention:

> "You are not allowed to pay attention to positions to your right."

You don't need the matrix representation of the mask unless someone specifically asks.

### But what about a prompt I already gave GPT?

This is where "GPT can only look backward" can sound misleading.

Suppose you send:

> “John went to Chennai because his office is there.”

When GPT starts generating an answer, **the entire prompt already exists in its past**.

So while generating the first response token, it can use:

```text
John
went
to
Chennai
because
his
office
is
there
```

All of those tokens are behind the token it is about to generate.

So GPT can absolutely understand relationships throughout your full prompt.

What it cannot see is **its own future output**.

Suppose it's generating:

> “John works in…”

At that moment:

```text
John works in
```

exists.

Whatever comes next does not.

It cannot look ahead and see that it will eventually generate:

> “Chennai.”

It has to generate `"Chennai"` first, then that token becomes available for predicting the next token.

That's the key distinction.

### Why encoder models are different

An encoder like BERT is usually given a complete sentence whose purpose is to be understood rather than generated left-to-right.

So with:

> “The bank beside the river flooded.”

the representation of `"bank"` can look both directions:

```text
The ← bank → beside → the → river → flooded
```

It can immediately use `"river"` even though `"river"` occurs later.

That's called **bidirectional attention**.

GPT instead uses:

```text
past ← current token     future blocked
```

because it is designed for autoregressive generation.

### Architectural consequence

Causal attention is one reason LLM output generation remains sequential.

If the model has produced:

**token 1 → token 2 → token 3**

it needs token 3 before it can correctly generate token 4.

So we can't simply generate all 500 output tokens simultaneously.

This is also where **KV caching** becomes important: instead of repeatedly recomputing everything about all previous tokens during every generation step, the model caches useful attention information from those earlier tokens.

We'll probably cover that separately.

### What I should remember for interviews

Causal attention means each token can attend only to itself and earlier tokens, not future tokens. GPT needs this restriction because it is trained for next-token prediction; allowing access to future tokens would leak the answer. During inference, the entire user prompt is already in the model's past, so GPT can use all of it—the restriction applies to future tokens that have not yet been generated.

---
# 14 => How does an LLM predict the next token?
Take:

> “The capital of France is”

By the time this text has passed through all Transformer layers, the model has built a rich representation of the context, especially at the final position.

Now it has to answer one question:

> “Given everything so far, which token should come next?”

The flow is:

**Contextual representation → vocabulary scores → probabilities → choose next token**

Suppose the model’s vocabulary has 100,000 possible tokens. The final Transformer output is passed through an output layer that gives **one score to every possible token**.

Conceptually:

```text
Paris    12.4
London    3.1
Berlin    2.7
France    1.8
banana   -4.2
...
```

These raw scores are called **logits**.

A logit is not yet a probability. It is basically the model saying:

> “How strongly do I currently favor this token?”

Those logits are then converted into probabilities.

Conceptually:

```text
Paris   → 91%
London  → 2%
Berlin  → 1%
...
```

Now the decoding strategy decides which token to actually output.

If the model always chose the highest probability, it might pick:

> “Paris”

But LLMs often use controlled sampling, so settings like **temperature, top-p, or top-k** can affect which likely token gets selected.

Once `"Paris"` is selected, it gets appended:

> “The capital of France is Paris”

Now that entire sequence becomes the context for the next prediction.

The Transformer runs again for the new position and might predict:

> “.”

Then:

**append → predict again → append → predict again**

until generation stops.

The key thing is that the model does **not** search its parameters for a stored sentence saying `"capital of France = Paris"` in a database-like way.

Its learned weights plus the current contextual representations produce a probability distribution over the vocabulary.

A useful compact pipeline is:

```text
Prompt
↓
Transformer layers
↓
Final contextual representation
↓
Output projection
↓
Logits for every vocabulary token
↓
Probability distribution
↓
Decoder chooses one token
↓
Append it
↓
Repeat
```

For RAG, the same process happens. The retrieved documents do not bypass this mechanism.

You may provide:

**RAG context:** “The customer’s refund period is 90 days.”

Then ask:

> “Can they refund after 60 days?”

The Transformer uses that retrieved information to shape its contextual representation, which then changes the logits for the next token. Ideally tokens leading toward `"Yes"` become much more probable.

That is basically how retrieved knowledge influences generation.

### What I should remember for interviews

After processing the context, an LLM converts the final contextual representation into logits, which are scores for every token in its vocabulary. Those scores are converted into probabilities, and a decoding strategy selects the next token. That token is appended to the context, and the process repeats autoregressively.

---
# 15 => What are logits?
Logits are the **raw scores** the model gives to every possible next token.

Take:

> “The capital of France is”

After the Transformer processes the context, the output layer scores the vocabulary:

```text
Paris    12.4
London    3.1
Berlin    2.8
France    1.7
banana   -4.0
```

Those numbers are **logits**.

The important thing is that the values are only meaningful **relative to each other**.

So:

```text
Paris = 12.4
London = 3.1
```

means the model strongly prefers `"Paris"` over `"London"` as the next token.

But `12.4` does **not** mean 12.4%, confidence 12.4, or any human-readable certainty score. It is just an internal score used to rank competing next-token candidates.

The model produces one such score for essentially every token in its vocabulary.

So if the vocabulary contains 100,000 tokens, the model produces roughly:

**100,000 candidate tokens → 100,000 logits**

The later decoding stages decide what to do with those scores. We can cover those separately.

### What I should remember for interviews

Logits are the raw scores an LLM assigns to every possible next token. They are not probabilities; their main meaning is relative, where a higher logit means the model currently favors that token more strongly than alternatives.

---
# 16 => What are probabilities?
Take the logits from the previous example:

```text
Paris    12.4
London    3.1
Berlin    2.8
banana   -4.0
```

Those are just raw preference scores. They are not easy to interpret directly.

So the model converts them into **probabilities**.

Conceptually:

```text
Paris    92%
London    3%
Berlin    2%
banana   ~0%
...
```

Now the meaning is easier to understand:

> “Given the current context, how likely is each token to be the next token relative to all the other candidates?”

All token probabilities together form a **probability distribution** over the model's vocabulary.

So for:

> “The capital of France is”

the model might strongly favor `"Paris"`.

But for something ambiguous like:

> “For dinner, I want”

the distribution may be much flatter:

```text
pizza     14%
something 10%
to         8%
a          7%
...
```

That tells you there are many plausible continuations.

Technically, the raw logits are converted into probabilities using **softmax**, which makes all the resulting values fall between 0 and 1 and sum to 1.

You do not need the formula for interviews unless someone explicitly asks.

One important point: a probability here is **not the model's confidence that a statement is factually true**.

If the model gives a token a 90% probability, that means:

> “This token is highly likely as the next continuation given the context and model.”

It does **not** necessarily mean:

> “The underlying fact is 90% likely to be correct.”

That distinction matters for hallucinations.

### What I should remember for interviews

Probabilities represent how likely each vocabulary token is to be selected as the next token given the current context. They are produced from logits and together form a probability distribution that sums to 1. A high next-token probability is not the same thing as factual confidence.

---
# 17 => What is temperature?
Take this prompt:

> “For dinner, I want…”

Suppose the model’s next-token probabilities are roughly:

```text
pizza      40%
pasta      30%
rice       20%
salad      10%
```

**Temperature controls how aggressively the model favors the most likely options versus allowing less likely ones to compete.**

With a **low temperature**, the distribution becomes sharper:

```text
pizza      70%
pasta      20%
rice        8%
salad       2%
```

So the model behaves more predictably and consistently.

With a **higher temperature**, the distribution becomes flatter:

```text
pizza      30%
pasta      27%
rice       23%
salad      20%
```

Now more alternatives have a realistic chance of being selected, so outputs become more varied and creative.

Conceptually:

**Low temperature → conservative, deterministic-ish output**

**High temperature → more diversity, more randomness**

The important point is that temperature does **not** make the model smarter or less smart. It changes the **shape of the token-selection distribution**.

For production systems, this matters a lot.

For example, in:

- extraction
- classification
- tool calling
- structured JSON output
- deterministic workflows

you usually want lower temperature because consistency matters.

For:

- brainstorming
- creative writing
- generating alternatives

a higher temperature can be useful.

One nuance: temperature does not directly “add randomness.” It adjusts the relative token scores before selection, which then changes how spread out the probabilities are.

### What I should remember for interviews

Temperature controls how concentrated or spread out the model’s next-token probability distribution is. Lower temperature makes high-probability tokens dominate, giving more consistent outputs, while higher temperature gives lower-probability tokens more chance and increases diversity. It affects decoding behavior, not the model’s underlying knowledge.

---
# 18 => What is top-p?
Take the model’s possible next tokens:

```text
pizza   40%
pasta   30%
rice    15%
salad   10%
soup     5%
```

With **top-p**, you choose a cumulative probability threshold, say **0.9**.

The model keeps adding the most likely tokens until their probabilities reach at least 90%:

```text
pizza   40%
pasta   30%   → cumulative 70%
rice    15%   → cumulative 85%
salad   10%   → cumulative 95%
```

Now the candidate pool is:

**pizza, pasta, rice, salad**

`soup` is excluded for this step.

Then the next token is sampled from that retained set.

So unlike top-k, top-p does **not** keep a fixed number of candidates. The number changes depending on how concentrated the probability distribution is.

If one token already has 92% probability, top-p = 0.9 may effectively keep only that one. If probabilities are spread out, many tokens may be retained.

Technically, this is called **nucleus sampling**.

### What I should remember for interviews

Top-p keeps the smallest set of highest-probability tokens whose cumulative probability reaches a threshold such as 0.9. The size of that candidate set changes dynamically depending on the probability distribution. It is also called nucleus sampling.

---
# 19 => What is top-k?
Take the same next-token probabilities:

```text
pizza   40%
pasta   30%
rice    15%
salad   10%
soup     5%
```

If **top-k = 3**, the model keeps only the **3 highest-probability tokens**:

```text
pizza   40%
pasta   30%
rice    15%
```

`salad` and `soup` are excluded from consideration for that generation step.

Then the next token is sampled from those remaining candidates.

The key difference from top-p is simple:

**Top-k = fixed number of candidates.**

**Top-p = variable number of candidates based on cumulative probability.**

### What I should remember for interviews

Top-k limits next-token selection to the **k most probable tokens**. For example, top-k = 20 means only the 20 highest-probability tokens are considered for sampling. It provides a fixed-size candidate pool, unlike top-p, which uses a probability threshold.

---
# 20 => What is a context window?
A **context window** is the maximum amount of tokenized information an LLM can consider at one time.

For a chat or RAG system, that window may contain:

```text
System prompt
+ conversation history
+ retrieved documents
+ tool outputs
+ current user question
+ generated response
```

All of that competes for the same token budget.

So if a model has a **128k-token context window**, the total active sequence must fit within roughly that limit. If you exceed it, something has to be truncated, summarized, or excluded.

The important point is: the context window is **not the model’s permanent memory**. It is the working information available for the current inference.

### What I should remember for interviews

A context window is the maximum number of tokens an LLM can process as part of the current sequence. It includes prompts, chat history, RAG context, tool outputs, and generated tokens. It is temporary working context, not permanent model memory.

---
# 21 => Why does context length affect latency and cost?
Imagine two prompts asking the same question.

Prompt A has **2,000 tokens** of instructions, chat history, and RAG context.

Prompt B has **100,000 tokens**.

Even if the final answer is only 50 tokens long, Prompt B is more expensive to process because the model has much more input to read and incorporate before it can generate the answer.

The basic cause-and-effect is:

**More context → more tokens to process → more attention/computation → higher latency and higher cost.**

For latency, the model first has to process the entire supplied context so it can build contextual representations from it. A larger prompt means more work before the first output token can appear.

So:

```text
2k-token prompt
→ relatively little input processing
→ faster first token

100k-token prompt
→ much more input processing
→ slower first token
```

Attention also becomes increasingly expensive as sequences get longer because tokens need to consider relationships with many other tokens. Modern models use optimizations, so the exact scaling depends on the architecture, but the practical rule remains:

**longer context generally means more compute and more latency.**

For cost, commercial LLM APIs usually charge based partly on the number of **input tokens** processed.

So if your RAG system sends:

```text
User question        100 tokens
System prompt      1,000 tokens
Chat history      10,000 tokens
Retrieved chunks  20,000 tokens
```

you are paying to process roughly **31,100 input tokens** for that request, even if only a small portion of those retrieved chunks actually helped answer the question.

This is why a badly designed RAG system that says:

> “We have a 1-million-token context window, so just send everything.”

can become unnecessarily slow and expensive.

A larger context window gives you **capacity**, not a reason to fill it.

There is also a model-quality consequence, separate from pure cost: adding more context can introduce irrelevant or conflicting information, so more tokens do not automatically mean a better answer.

### What I should remember for interviews

Longer context increases latency because the model has more input tokens to process before and during inference. It also increases cost because API pricing commonly charges for input tokens. So in RAG and agent systems, I would still retrieve and send only relevant context rather than filling the available context window just because it is large.

---
# 22 => What is KV cache, and why does it matter for inference?
Imagine the model has already generated:

> “The capital of France is Paris”

Now it wants to generate the next token.

Without a KV cache, the model would repeatedly redo a lot of attention-related work for the earlier tokens:

> “The capital of France is Paris”

even though those previous tokens have not changed.

KV cache avoids that repeated work.

During attention, each token produces **Key** and **Value** representations. Once the model has computed those for previous tokens, it stores them.

So generation becomes conceptually:

```text
Generate token 1
→ compute K/V
→ store them

Generate token 2
→ reuse token 1's stored K/V
→ compute K/V only for token 2
→ store them

Generate token 3
→ reuse stored K/V for tokens 1 and 2
→ compute K/V only for token 3
```

So instead of repeatedly rebuilding attention information for the entire sequence, the model reuses what it already calculated.

That is the **KV cache**:

> a cache of the Key and Value representations of previously processed tokens, reused during autoregressive generation.

Why does it matter?

Because LLMs generate one token at a time. Without KV caching, every new token would require much more repeated computation over the growing sequence.

With KV caching:

**previous work is reused → token generation becomes much faster.**

But there is a tradeoff: the cache consumes memory.

As the sequence gets longer:

**more tokens → more cached Keys/Values → more GPU memory used**

This becomes especially important when serving many users simultaneously. Each active request may have its own KV cache, so long conversations can consume substantial inference memory.

That is why you may hear about things like **KV-cache optimization, quantized KV cache, paged attention, or prefix caching** in LLM-serving systems. You do not need those details to understand the core concept yet.

### What I should remember for interviews

KV cache stores the Key and Value representations of tokens that have already been processed during autoregressive generation. It lets the model reuse previous attention computation instead of recalculating it for every new token, which significantly speeds up inference. The tradeoff is memory: longer contexts and more concurrent requests require larger KV caches.

---
# 23 => What is the difference between prefill and token generation?
Think of one request:

> “Summarize this 20-page document.”

There are two distinct phases.

**Prefill** is when the model first processes the entire input you gave it:

```text
System prompt
+ document
+ user question
→ Transformer processes all input tokens
```

During this phase, the model builds the internal representations for the prompt and prepares the attention state it will need for generation.

Then comes **token generation**, also called decoding.

Now the model starts producing output one token at a time:

```text
"The"
→ "document"
→ "explains"
→ ...
```

Each new token depends on the tokens that came before it.

So the difference is:

**Prefill = process the input context.**

**Generation = produce the output autoregressively, one token at a time.**

This distinction matters for latency because they behave differently.

A huge RAG prompt can make **prefill** slow even if the answer is short.

A short prompt with a very long answer can have fast prefill but slow **generation** because hundreds or thousands of output tokens must be produced sequentially.

So when someone says an LLM request is “slow,” it helps to ask:

> Is the delay before the first token caused by prefill, or is the model just taking a long time to generate the output?

### What I should remember for interviews

Prefill is the phase where the LLM processes the full input context before generating anything. Token generation is the autoregressive phase where it produces output one token at a time. Large inputs mainly increase prefill work, while long outputs mainly increase generation time.

---
# 24 => Why are LLMs slow or expensive at inference time?
Imagine two systems answering the same user request.

A normal REST service might do:

**request → database lookup → business logic → response**

An LLM does something much heavier:

**request tokens → many Transformer layers → attention + FFN computation → next-token scores → generate one token → repeat**

That repeated large-scale computation is why inference is both slow and expensive.

A few things drive it.

First, **the model itself is huge**. Modern LLMs may have billions of parameters. During inference, the hardware has to repeatedly use those learned weights to process the request. That requires expensive GPUs or other accelerators and a lot of memory bandwidth.

Second, **input processing costs compute**. A long system prompt, chat history, RAG context, and tool outputs all have to be processed before generation starts.

So:

```text
2k input tokens  → less work
100k input tokens → much more work
```

Third, **output generation is sequential**.

If the model needs to produce:

> “Your order has been successfully cancelled.”

it generates roughly:

```text
"Your"
→ " order"
→ " has"
→ " been"
→ ...
```

It cannot fully generate token 20 before token 19 exists.

So a 2,000-token answer requires far more generation work than a 100-token answer.

Fourth, every active request consumes inference resources. Serving:

**1 user × long context**

is one problem.

Serving:

**10,000 concurrent users × long contexts × long outputs**

requires substantial GPU memory and compute capacity.

This is why LLM providers often charge separately for **input tokens and output tokens**. Both consume resources, although they have different computational characteristics.

So for an architect, the practical cost equation is roughly:

**model size + input length + output length + concurrency = inference cost and latency pressure**

This is why production GenAI systems often try to avoid unnecessary work—for example, sending only useful RAG context, trimming old conversation history, choosing an appropriately sized model, and limiting unnecessarily verbose outputs.

### What I should remember for interviews

LLM inference is expensive because every request requires running a very large neural network over the input and then repeatedly running generation steps for each output token. Longer contexts increase input processing, while longer outputs increase sequential decoding work. At scale, model size, token volume, and concurrency translate directly into GPU compute, memory usage, latency, and cost.

---
# 25 => why LLM providers often charge separately for input tokens and output tokens?
Because **input processing and output generation have different compute characteristics**.

Input tokens are handled during **prefill**. The model can process many of those tokens in parallel, so this phase uses a lot of compute but is relatively efficient on GPUs.

Output tokens are produced during **decoding**, one token at a time. Each generated token requires another forward pass, and token N+1 depends on token N. That makes output generation more sequential and usually more expensive per token.

So providers often price them differently because:

**10,000 input tokens ≠ 10,000 output tokens in actual serving cost.**

In many APIs, output tokens cost more per token for exactly this reason: they keep the model occupied through repeated sequential generation steps.

There are also caching differences. Reused prompt prefixes may sometimes be served more cheaply because some input-side work can be reused, whereas newly generated output still has to be produced token by token.

So separate pricing is basically the provider reflecting that **reading your context and generating your answer consume infrastructure differently**.

---
# 26 => Why do LLMs hallucinate even though they understand context?

Take a RAG-style question:

> “What is our company’s refund limit for enterprise customers?”

Suppose the model has seen lots of general customer-support text during training, and your prompt contains incomplete or ambiguous context.

The LLM can still understand the question perfectly. It may understand that you are asking about a policy, that “enterprise customers” are a customer segment, and that you want a numeric limit.

But understanding the **structure and meaning** of the request is not the same as having the **correct fact**.

The model’s job during generation is still:

> “Given the context so far, what token is most plausible next?”

So if the exact answer is missing, unclear, or contradicted, the model may still produce a fluent continuation such as:

> “Enterprise customers have a 90-day refund window.”

That can sound confident even if the actual policy is 60 days.

This happens because the model is optimized for **plausible next-token generation**, not for checking every statement against an external source of truth.

So the failure pattern is:

**understands the question → lacks reliable grounding → still must generate → chooses a plausible continuation → hallucination**

Hallucination can also happen even when the correct information is present in context. For example, the prompt may contain many documents, conflicting passages, or distracting information. The model may attend to the wrong evidence or combine pieces incorrectly.

And some hallucinations come from the model’s learned knowledge itself being incomplete, outdated, or internally inconsistent.

The important distinction is:

**Context understanding = “I understand what these words and relationships mean.”**

**Factual grounding = “I have reliable evidence that this specific answer is true.”**

Those are different capabilities.

That is why production RAG systems do more than just “give the LLM context.” They try to retrieve relevant evidence, reduce conflicting noise, and sometimes require citations or validation before accepting the answer.

### What I should remember for interviews

LLMs hallucinate because understanding context does not guarantee access to a correct fact. They are trained to generate plausible next tokens, so when evidence is missing, ambiguous, or conflicting, they may still produce a fluent but incorrect answer. RAG helps by grounding generation in external evidence, but retrieval quality and context quality still matter.

---
# 27 => What is the difference between model knowledge and retrieved RAG context?
Model knowledge is what the model learned during training and stored implicitly in its parameters. Retrieved RAG context is external information fetched at runtime and inserted into the prompt.

Example:

You ask:

> “What is our refund policy?”

The model’s built-in knowledge might know general patterns like:

> “Many companies offer 30-day refunds.”

But that is not your company’s actual policy.

A RAG system might retrieve:

> “Enterprise customers are eligible for refunds within 90 days.”

Now the model has two different sources available:

```text
Model knowledge
→ learned during training
→ broad, implicit, may be outdated

Retrieved RAG context
→ fetched at query time
→ explicit, task-specific, can be current
```

The key difference is that RAG context does **not** modify the model’s weights. It is simply extra text placed into the current context window.

So conceptually:

```text
Model parameters
        +
Retrieved documents
        +
User question
        ↓
     Transformer
        ↓
      Answer
```

For private or frequently changing information, you generally want the answer grounded in retrieved context rather than relying on what the model may have learned during training.

### What I should remember for interviews

Model knowledge is implicit knowledge learned during training and stored in the model’s parameters. RAG context is external information retrieved at runtime and supplied in the prompt without retraining the model. RAG is therefore useful for private, domain-specific, or frequently changing knowledge.

---
# 28 => What is the difference between transformer attention and vector similarity search?
They solve very different problems.

Suppose the user asks:

> “What is our enterprise refund policy?”

A RAG system may first use **vector similarity search** to find which documents are relevant.

Conceptually:

```text
User question
→ embedding
→ compare against document embeddings
→ retrieve the closest chunks
```

This happens **outside the LLM**.

It answers:

> “Which external pieces of information should I bring into the prompt?”

Then those retrieved chunks are sent to the LLM.

Inside the Transformer, **attention** takes over.

Now the model has something like:

```text
User question
+ retrieved refund-policy chunk
+ system prompt
```

Attention helps the tokens inside that context interact and decide which parts matter while building the answer.

So attention answers something more like:

> “Among the tokens I already have in this context, which ones should influence this token?”

The clean distinction is:

**Vector similarity search = retrieval across external stored data.**

**Transformer attention = contextual interaction among tokens already inside the model’s current context.**

Another important difference is what they compare.

Vector search usually compares **one embedding representing a query** against **embeddings representing chunks/documents**.

Attention works at the token level inside the Transformer and repeatedly changes contextual representations across layers.

So in RAG:

```text
Vector search
→ decides WHAT context enters the LLM

Transformer attention
→ decides HOW that supplied context influences processing
```

They complement each other; attention does not replace retrieval, and retrieval does not replace attention.

### What I should remember for interviews

Vector similarity search is an external retrieval mechanism used to find semantically relevant documents or chunks. Transformer attention operates inside the model and lets tokens already in the context influence one another. In RAG, vector search selects the evidence, while attention helps the LLM reason over that evidence.

---
# 29 =>How are embeddings used in RAG different from token embeddings inside an LLM?
Use the same word to see the difference.

Suppose your document says:

> “Enterprise customers can request refunds within 90 days.”

In **RAG**, you may convert that whole sentence or chunk into **one embedding**.

That embedding is used for retrieval:

```text
Document chunk
→ embedding vector
→ stored in vector DB
```

Later:

```text
User question
→ query embedding
→ compare with document embeddings
→ retrieve similar chunks
```

So a RAG embedding represents the **semantic meaning of a larger piece of text** and is mainly used for similarity search.

Inside the LLM, token embeddings are different.

The tokenizer might split the sentence into tokens like:

```text
"Enterprise"
" customers"
" can"
" request"
" refunds"
...
```

Each token gets its own initial embedding before entering the Transformer.

So:

```text
Token
→ token embedding
→ Transformer layers
→ contextual representation
```

The clean distinction is:

**RAG embedding = representation used to retrieve relevant external content.**

**Token embedding = starting representation of an individual token inside the LLM.**

There is also an important lifecycle difference.

RAG embeddings are usually computed once and stored in a vector database.

Token embeddings are part of the model’s internal inference process and are transformed layer by layer every time the model processes a prompt.

### What I should remember for interviews

RAG embeddings usually represent chunks, sentences, or documents and are used for semantic retrieval in a vector database. Token embeddings represent individual tokens as they enter the Transformer. RAG embeddings help decide what information to retrieve, while token embeddings are part of how the LLM processes that information internally.

---
# 30 => Why doesn't putting more documents into the context always improve an answer?
Imagine a RAG system retrieves 20 chunks for this question:

> “What is the enterprise refund period?”

Only one chunk actually says:

> “Enterprise customers can request refunds within 90 days.”

The other 19 talk about cancellation rules, shipping, standard customers, old policies, and unrelated support topics.

You might think:

> “More context means more information, so the answer should improve.”

But the Transformer now has to reason over all of this:

```text
Relevant chunk
+ 19 irrelevant chunks
+ system prompt
+ chat history
+ user question
```

That creates several problems.

First, **the useful evidence gets diluted by noise**. Attention can use all supplied tokens, but that does not mean the model will always focus perfectly on the one correct passage.

Second, documents may contain **conflicting information**.

For example:

```text
Old policy: 30 days
Standard customers: 60 days
Enterprise customers: 90 days
```

If retrieval brings all three without enough context, the model now has to determine which one applies. More retrieved information actually made the reasoning problem harder.

Third, unrelated text can create misleading associations. If most retrieved chunks repeatedly mention `"30 days"`, that pattern can influence generation even though the one relevant enterprise-policy chunk says `"90 days"`.

So there is a practical idea often described as **context quality over context quantity**.

You generally want:

```text
small amount of highly relevant evidence
```

rather than:

```text
large amount of vaguely related evidence
```

For RAG architecture, this is why retrieval isn't simply:

> “Fetch as many chunks as the context window allows.”

You usually care about retrieval precision, chunk quality, filtering, ranking, and sometimes reranking so the model receives the strongest evidence.

There is also a separate efficiency problem: additional documents consume context tokens, which means more processing and cost, while potentially giving you a worse answer.

So a 1-million-token context window does not mean:

> “Let's dump the entire knowledge base into the prompt.”

It means:

> “I have more capacity when I genuinely need it.”

### What I should remember for interviews

More context does not automatically improve LLM answers because irrelevant or conflicting documents can dilute the useful evidence and make reasoning harder. In RAG, I would optimize for relevant, high-quality context rather than maximizing the number of retrieved chunks. Larger context also consumes more tokens and inference resources, so retrieval precision is important for both quality and efficiency.

---
# 31 => What transformer/model characteristics matter when choosing an LLM for a RAG or agent system?
For a RAG or agent system, you usually do **not** choose a model because one Transformer architecture has “better attention” or “more layers.” You choose based on the model characteristics that affect the behavior of your system.

The most important ones are:

- **Context-window size** — Can the model fit your system prompt, chat history, retrieved chunks, tool outputs, and expected answer?
- **Instruction-following quality** — Will it reliably obey prompts like “answer only from retrieved context” or “return this JSON schema”?
- **Reasoning quality** — Can it combine multiple retrieved facts, resolve conflicts, and make multi-step decisions?
- **Tool/function-calling reliability** — Critical for agents. Can it choose the right tool, populate arguments correctly, and know when not to call one?
- **Structured-output reliability** — Important if downstream systems expect JSON, schemas, classifications, or extraction.
- **Long-context behavior** — A model may advertise 200k tokens but still perform poorly when the useful fact is buried among lots of irrelevant context. Maximum context length and effective context usage are not the same thing.
- **Latency and throughput** — How quickly does it process prompts and generate tokens, especially under concurrent production traffic?
- **Cost** — Input/output token pricing matters heavily for RAG because retrieved context can make prompts large, while agent workflows may make several LLM calls for a single user request.
- **Model size/capability tradeoff** — You may not need your strongest model for routing, classification, extraction, or simple tool selection. Smaller models can reduce latency and cost.
- **Domain capability** — Coding, legal, financial, multilingual, enterprise text, etc. Different models can behave differently even if their benchmark scores look similar.
- **Hallucination/grounding behavior** — How well does the model use provided evidence instead of overriding it with its own learned knowledge?
- **Multimodal support**, if your RAG/agent needs PDFs, images, screenshots, audio, or other modalities.

For a **RAG system**, I would put extra weight on:

**context handling + grounding + reasoning over retrieved evidence + structured output + cost**

For an **agent system**, I would put extra weight on:

**instruction following + tool calling + reasoning + structured output + latency**

For example, imagine you are building an employee-support agent.

The workflow is:

```text
Question
↓
retrieve policy documents
↓
LLM determines answer or required action
↓
maybe call HR tool
↓
interpret tool result
↓
respond
```

A model with a massive context window but unreliable tool calling could still be a poor agent model.

Likewise, a brilliant reasoning model could be unnecessarily expensive if the majority of requests are simple FAQ retrieval.

So model selection is usually a **system-level tradeoff**, not simply:

> “Which model has the highest intelligence score?”

And one important architectural practice is to benchmark models using **your actual workload**—your RAG chunks, tool schemas, prompts, output formats, and failure cases—rather than selecting entirely from public benchmark scores.

### What I should remember for interviews

For RAG, I care about effective context handling, grounding, reasoning over retrieved evidence, latency, and cost. For agents, I additionally care heavily about instruction following, reliable tool calling, and structured outputs. I would benchmark models against the actual production workload rather than choosing purely by model size or advertised context window.

---
# 32 => When should I choose a smaller model versus a larger model?
Choose based on the **difficulty of the decision the model has to make**, not just on whether the system is called “RAG” or “agentic.”

Suppose you have an agent workflow:

```text
User request
↓
Classify intent
↓
Choose tool
↓
Read tool result
↓
Generate final answer
```

You do not necessarily need the same model for every step.

For something simple like:

> “Is this question about billing, shipping, or refunds?”

a smaller model may be enough.

Likewise for:

- simple classification
- routing
- extracting fields
- rewriting
- basic summarization
- straightforward tool selection
- answering from one clear retrieved chunk

Using a large model there may just increase latency and cost without giving much practical benefit.

Now consider:

> “Compare these three conflicting policy documents, determine which rule applies to this customer, explain the exception, and decide whether to call the refund tool.”

That involves multiple pieces of evidence, conflict resolution, reasoning, and action selection.

That is where a larger/more capable model becomes more valuable.

So a useful rule is:

**Smaller model → predictable, narrow, well-constrained task**

**Larger model → ambiguous, multi-step, reasoning-heavy, high-stakes task**

For RAG, for example:

```text
Question: "What is the refund period?"
+
one clearly relevant chunk
```

A smaller model may answer perfectly.

But:

```text
Question
+
8 retrieved chunks
+
conflicting dates
+
exceptions
+
customer-specific conditions
```

may justify a stronger model.

There is also a common architecture pattern:

```text
Small model
→ handle easy cases

if uncertain / complex
→ escalate to larger model
```

That can give you much better economics than sending every request to the largest model.

The tradeoff is that model routing itself adds complexity, so I would only introduce it if traffic or cost justifies it.

### What I should remember for interviews

I would use smaller models for narrow, predictable tasks such as classification, routing, extraction, and simple grounded answers. I would use larger models when the task requires multi-step reasoning, resolving ambiguity or conflicting evidence, or making more consequential decisions. In larger systems, I may use model routing so easy requests stay on cheaper models and only complex cases escalate.

---
# 33 => What are the practical tradeoffs among context size, quality, latency, throughput, and cost?
Think of these five as a set of knobs that push against each other.

Suppose you are building a RAG assistant.

If you increase **context size**, you can include more retrieved chunks, more chat history, and more instructions. That may improve answer quality **if the extra context is relevant**.

But it also usually causes:

**more context → more input processing → higher latency + higher cost + lower throughput**

Throughput means how many requests your system can handle in a given time. If each request is huge, each one occupies more compute and memory, so you can serve fewer concurrent users with the same infrastructure.

Now quality complicates things.

More context does not always mean better quality:

```text
5 highly relevant chunks
→ often good

50 loosely relevant chunks
→ more noise, conflicts, distraction
→ quality may get worse
```

So you are usually balancing:

**context quantity vs context quality**

Similarly, larger models may improve reasoning quality, but they often cost more and respond more slowly.

A practical comparison looks like this:

|Choice|Likely benefit|Likely downside|
|---|---|---|
|Larger context|More information available|Higher latency/cost, possibly more noise|
|Better-filtered context|Better grounding|More retrieval/reranking complexity|
|Larger model|Better reasoning/robustness|Higher cost, lower throughput|
|Smaller model|Cheaper, faster, more throughput|May fail on complex reasoning|
|Longer output|More complete answer|More generation latency and cost|

For example, imagine your current system sends 30 RAG chunks to a large model and takes 6 seconds.

You might discover that reranking down to the best 6 chunks lets a smaller model produce equally good answers.

Then you've potentially improved several things simultaneously:

**less context → lower latency → lower token cost → higher throughput**

without sacrificing quality.

That is the architecture goal: **don't optimize any one metric in isolation.**

You also need to think about workload type.

For an internal research assistant, you might accept:

**higher latency + larger context + stronger model**

because answer quality matters most.

For a customer-facing agent handling thousands of simple requests:

**smaller context + smaller model + lower latency + high throughput**

may be much more important.

So model/system design is really about finding the cheapest and fastest configuration that still meets your required quality and reliability.

### What I should remember for interviews

Context size, model capability, latency, throughput, cost, and quality trade against each other. Larger contexts and stronger models can improve difficult answers, but they consume more compute and reduce throughput, while extra context can even hurt quality if it adds noise. I would optimize retrieval quality and benchmark the smallest context and model combination that still meets the required answer quality.

---
# 34 => What is fine-tuning, and when would I choose it over RAG?
Fine-tuning means taking an already-trained model and **training it further on your own examples so its behavior changes in a desired direction**.

Suppose a base model can already understand support tickets, but your company wants every ticket classified into exactly these labels:

```text
BILLING
TECHNICAL
CANCELLATION
ACCOUNT_ACCESS
```

You collect examples like:

```text
Input: "My card was charged twice"
Desired output: BILLING

Input: "I cannot log in"
Desired output: ACCOUNT_ACCESS
```

During fine-tuning, the model learns from many such input-output examples and its parameters are adjusted so that, later, it becomes more likely to produce the behavior you want.

So the key idea is:

**Prompting tells the model what to do for this request.**

**Fine-tuning changes the model so that this behavior becomes more natural and consistent across requests.**

Fine-tuning can be useful when the model repeatedly struggles with a narrow behavior even after good prompting.

Typical cases include:

- very specific classification schemes
- domain-specific writing style
- specialized extraction formats
- repeated structured outputs
- company-specific terminology or response patterns
- improving consistency on a narrow task

For example, suppose you want the model to convert support conversations into this exact internal format every time:

```text
ISSUE_TYPE:
SEVERITY:
CUSTOMER_IMPACT:
NEXT_ACTION:
```

You can try prompt engineering first. But if the model is used millions of times and you need very consistent behavior, fine-tuning may improve reliability and reduce the amount of instruction you need to send in every prompt.

Fine-tuning does **not** work like uploading documents into the model and turning it into a perfect database.

The model's parameters are changed statistically. You cannot expect it to reliably reproduce every exact fact from the fine-tuning dataset.

That is why fine-tuning is usually better thought of as:

**teaching behavior and patterns**

rather than:

**storing frequently changing factual knowledge**

Now compare it with RAG.

Suppose your company refund policy changes:

```text
January → 30 days
June → 60 days
September → 90 days
```

Fine-tuning would be awkward because you would potentially need new training whenever policies change.

With RAG, you simply retrieve the current policy at runtime.

So:

```text
Fine-tuning
→ modify model parameters
→ improve how it behaves

RAG
→ leave model unchanged
→ provide relevant knowledge at runtime
```

You may also use both.

For example:

```text
Fine-tuned model
→ reliably produces your required support format

RAG
→ supplies the latest customer and policy information
```

That is often a stronger architecture than treating them as mutually exclusive alternatives.

### What I should remember for interviews

Fine-tuning means continuing training on task-specific examples so the model's parameters change and it becomes more consistent at a desired behavior or specialized task. I would use it for things like classification, extraction, domain style, or repeated output patterns when prompting alone is insufficient. I would prefer RAG when the main problem is supplying current or frequently changing factual knowledge.

---
# 35 => What are quantization and model size, and why should an architect care?
Think of model size first.

When someone says a model is **7B, 13B, 70B**, they usually mean roughly how many learned parameters it has.

Conceptually:

**more parameters → more capacity to represent patterns and capabilities**

but also:

**more parameters → more memory + more compute + usually higher latency and serving cost**

So a 70B model is much heavier to run than a 7B model.

Now quantization changes **how precisely those parameters are stored and computed**.

Imagine every parameter is normally stored with relatively high precision. Quantization says:

> “Can I represent these numbers using fewer bits without hurting model quality too much?”

For example, conceptually:

```text
Higher precision
→ more memory
→ more compute/bandwidth

Quantized representation
→ fewer bits per parameter
→ lower memory usage
→ cheaper/faster inference
```

So instead of storing weights in something like 16-bit precision, you may use 8-bit or 4-bit representations.

The model still has the same number of parameters.

A **70B model quantized to 4-bit is still a 70B-parameter model**. You have compressed how those parameters are represented; you have not turned it into a 7B model.

That distinction matters.

Why should an architect care?

Suppose you want to self-host an LLM.

A model might require too much GPU memory at its normal precision. Quantization may let it fit on substantially cheaper hardware or allow more concurrent requests on the same hardware.

So:

```text
Model size
→ determines much of the capability / compute footprint

Precision / quantization
→ determines how expensive those parameters are to store and operate on
```

But quantization has a tradeoff.

Reducing precision too aggressively can degrade quality. The amount of degradation depends on the model, quantization method, task, and precision level.

For production architecture, this becomes a choice:

**larger quantized model vs smaller full-precision model**

For example, depending on your workload, a quantized larger model might give better reasoning while still fitting your hardware, or a smaller model might give better throughput and simpler operations.

This matters much more when you **self-host models**. If you're simply calling a managed LLM API, the provider usually makes these low-level serving decisions for you.

### What I should remember for interviews

Model size usually refers to the number of learned parameters, such as 7B or 70B, and larger models generally require more memory and compute. Quantization reduces the precision used to represent those parameters, such as moving from 16-bit to 8-bit or 4-bit, which can significantly reduce inference memory and cost. As an architect, I care mainly when choosing or self-hosting models because quantization lets me trade some model quality for better latency, throughput, hardware utilization, and cost.

---
# 36 => What changes architecturally when serving an LLM locally versus using an API?
Think of the same application in two deployments.

**API-hosted model:**

```text
Your app
→ prompt
→ external LLM API
→ response
```

**Locally/self-hosted model:**

```text
Your app
→ your inference server
→ model running on your GPU/CPU infrastructure
→ response
```

The application-level RAG or agent logic can stay similar, but a lot of infrastructure responsibility shifts to you.

With an API, the provider usually handles model loading, GPU scheduling, batching, scaling, failover, inference optimization, model upgrades, and much of the serving stack. You mostly care about prompt design, retries, rate limits, latency, cost, data policies, and provider availability.

With local serving, you now own things like:

- **Hardware sizing** — which GPU/CPU, how much VRAM/RAM, how many replicas.
- **Model format and precision** — full precision vs quantized variants.
- **Inference server** — for example, something that exposes the model over HTTP and manages decoding.
- **Concurrency and batching** — how many users can generate at once without blowing up latency.
- **KV-cache memory** — longer contexts and more concurrent requests consume more memory.
- **Scaling and load balancing** — when to add another inference replica and how requests are routed.
- **Model lifecycle** — downloading, versioning, warming, upgrading, rollback.
- **Observability** — TTFT, tokens/sec, GPU utilization, queue depth, OOMs, request failures.
- **Reliability** — what happens if a GPU dies, a model process crashes, or a node becomes overloaded.

The tradeoff is control.

Local hosting can give you more control over:

**data privacy, model choice, quantization, latency locality, customization, and potentially cost at sustained high utilization.**

But you lose the simplicity of:

> “Send request to provider and let them handle inference.”

There is also a capacity-planning difference.

With an API, you often think in terms of:

**requests/minute + token limits + API spend**

With self-hosting, you think more in terms of:

**GPU memory + tokens/sec + concurrent sequences + queueing + utilization**

For example, suppose your RAG system suddenly gets 10× traffic.

With an API, the main concern may be provider rate limits and spend.

With local hosting, that traffic spike can directly produce:

**GPU saturation → request queueing → higher TTFT → memory pressure → possibly OOM or rejected requests**

So the biggest architectural shift is this:

**API model = inference is an external managed dependency.**

**Local model = inference becomes part of your own distributed systems and capacity-management problem.**

### What I should remember for interviews

Using an LLM API keeps inference infrastructure managed by the provider, so I mainly design around API latency, limits, cost, retries, and data governance. With local serving, I also own GPU sizing, inference servers, batching, KV-cache memory, scaling, observability, failover, and model lifecycle. Architecturally, self-hosting turns the LLM from an external service into a core infrastructure component I must operate.

---
# 37 => What transformer knowledge is actually useful when debugging a failing RAG or agent system?
A failing RAG or agent system usually does **not** require deep Transformer internals to debug. The useful knowledge is the part that explains **how the model consumes context and generates output**.

Suppose your RAG system gives a wrong answer even though the correct document was retrieved.

The Transformer knowledge that helps is:

- **Context window** — did the full prompt, history, retrieved chunks, and tool output actually fit?
- **Attention/context usage** — the model can only reason over what is present in context, and irrelevant or conflicting text can dilute useful evidence.
- **Tokenization** — long prompts may consume far more tokens than expected, especially with code, tables, logs, or structured data.
- **Autoregressive generation** — once the model starts down a bad path, later tokens are conditioned on that earlier output, so errors can compound.
- **Logits/probabilities/decoding** — output is probabilistic, so unstable answers may come from decoding settings rather than retrieval failure.
- **Contextual representations** — the model does not “look up” facts directly; it builds a representation from the entire prompt, so prompt ordering, wording, and conflicting instructions matter.
- **Causal attention** — during generation, the model only has access to the prompt and already-generated tokens, not future output. This matters when reasoning across long agent traces.
- **KV cache / inference behavior** — mainly useful when the problem is latency, memory, long conversations, or serving throughput rather than answer correctness.

Now take an agent failure:

> The model keeps calling the wrong tool.

You probably do **not** need to inspect attention heads.

You would first inspect:

**system prompt → tool descriptions → argument schemas → conversation history → tool outputs → model choice → decoding behavior**

Transformer knowledge helps you reason that all of those are just tokens in the context competing to influence the next generated token.

Likewise, if a RAG answer ignores the best document, the debugging path is usually:

```text
Was the right chunk retrieved?
↓
Was it actually included in context?
↓
Was it buried among noisy/conflicting chunks?
↓
Were instructions clear about using retrieved evidence?
↓
Did the model have enough capability to reason over it?
↓
Did decoding introduce instability?
```

That is much more useful than knowing the exact matrix math behind attention.

For GenAI architecture interviews, I would know enough Transformer internals to explain **context handling, attention, tokenization, autoregressive generation, decoding, and inference cost/latency**.

I would not spend much time on:

**attention matrix derivations, backpropagation math, optimizer internals, exact FFN equations, or head-level interpretability**

unless the role is specifically ML research or LLM infrastructure.

### What I should remember for interviews

For debugging RAG and agents, the most useful Transformer knowledge is how tokens enter the context, how attention uses that context, how autoregressive generation works, and how decoding affects output. Most real failures come from retrieval quality, context construction, conflicting instructions, model capability, or tool schema design—not from low-level Transformer math.

---
