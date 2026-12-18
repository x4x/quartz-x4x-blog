### Artificial Intelligence (AI / KI)

The umbrella field of systems that perform tasks associated with intelligence.

#### Symbolic / logic-based AI

Uses explicit symbols, rules, and logical reasoning rather than learning everything from examples. It can be as simple as just if/else rules.

### Machine Learning (ML)

Learns patterns from data instead of relying only on manually written rules.

#### Neural network

A neural network is a machine-learning model made of connected artificial “neurons” arranged in layers. These mathematical units transform inputs into outputs. During training, the network adjusts its weights and biases to learn patterns in data, allowing it to make predictions or recognize things such as text and images. Neural networks with many layers form the basis of deep learning.

### Deep Learning (DL)

Deep learning is a branch of machine learning that uses neural networks with many layers to learn increasingly complex patterns. A neural network is the model, deep learning is the approach based on using deep versions of those models.

#### Transformers

Transformers are a neural-network architecture used in deep learning. They use self-attention to weigh relationships between parts of the input—for example, how words relate within a sentence. They form the foundation of most modern LLMs.

### Generative AI

Generative AI creates content. Like text, images, audio, video or code using patterns learned from training data. Unlike “Transformers” which describes a model architecture, “Generative” describes what the system does. Generative LLMs are one example of generative AI.

### Large Language Models (LLMs)

LLMs are large deep-learning models, usually based on transformers, trained to process and generate language. Multimodal versions extend these capabilities to images, audio, or video, with supported inputs and outputs depending on the model.

#### Token

A token is a small unit of data a language model processes. For text, it can be a word, part of a word, punctuation, or whitespace. A tokenizer splits text into these units and converts them into numerical IDs. Most providers use it for billing model use. with now most commonly input and output tokens being billed differntly.

#### Prompt

input supplied to a model to guide its response. Depending on the application, it can contain instructions, questions, examples, or other data.

#### Hallucination

A hallucination is generated content that is unsupported, fabricated, or factually incorrect, even when it sounds convincing. RAG, better training, and verification can reduce hallucinations but do not eliminate them.

#### Context

Context is the information available to the model during a particular inference request. It can include system prompt (the core instruction or personality), the user's prompt, conversation history, retrieved documents, and tool results. LLM models are stateless and dosn't learn from prompting by it self. all info not built into the model needs to be in the context. The context is hard limeted by the model architecture or memory. context also can contribute to token usage.

#### Inference

Running a trained model to obtain an output.

### Pretraining

Pretraining is the initial large-scale training that gives a model its general capabilities. Generative language models commonly learn by predicting the next token across large amounts of text.

### Fine-Tuning

Further training of an existing model on more targeted examples. This changes the model parameters and kann enhance behavior, task performance, and domain-specific capabilities. It can teach new knolage but is not always optimal for it. RAG is often more suitable for frequently changing facts or information that needs source attribution!

#### LoRA (Low-Rank Adaptation)

LoRA is a memory-efficient fine-tuning technique. instead of updating all the weights of a pretrained model just some selected laiers are trained. The LoRA can then be added to give a base model (it was made for!) additonal knolage or functionality.

#### Neuron / Activation Steering
Neuron Steering changes a model's behavior by editing its internal state (activations) while it running. A steering vector is usually built by comparing activations from examples that show a certen behavior. Alternatively, single neurons can be nudged directly.
The vector or nudge is applayed to the chosen layer during inference with a dose(strength) to incrise or decrise the behaviore. It is cheap and reversible, but less reliable than fine-tuning.

#### Continued Pretraining (CPT)

Continued pretraining means training an existing pretrained model further on additional raw data, using the same learning objective as its original pretraining—usually next-token prediction for generative LLMs. It can adapt the model to a specialized domain, such as law, math, or code. Unlike supervised fine-tuning, it does not require curated question-and-answer examples.

### Embedding Models

Embedding models convert text, images, or other data into numerical vectors that capture useful relationships. Similar items tend to have similar vectors, enabling semantic search and retrieval. These vectors can be stored in a vector database or another system with vector-search support

#### RAG (Retrieval-Augmented Generation)

RAG retrieves relevant information from external sources and supplies it to a language model as context when generating an answer. Retrieval can use vector search, keyword search, structured queries, graph queries, or a combination of methods. RAG does not update the model's trained weights.

#### MCP (Model Context Protocol)

A standard for connecting AI applications to external tools and resources.

#### Quantization

Quantization reduces the precision used to store model weights, lowering their size and memory requirements. It can improve inference speed, but may also reduce quality, it does not change the model’s architecture.

**Common Quantization Levels:**

- **FP16**: The closest to original model quality, using 16-bit floating-point representation. This provides high accuracy but requires more memory
- **Q8_0**: 8-bit quantization that offers a good balance between quality and size reduction.
- **Q5_K_M**: Recommended for the best performance-to-resource balance. This 5-bit quantization maintains good quality while significantly reducing model size
- **Q4_K_M**: Ollama's default 4-bit quantization, which reduces memory usage by approximately 8x compared to full precision models. While some users claim 4-bit quantization is inadequate, it's often suitable for most general use cases.

### Agentic AI

Agentic AI describes systems that pursue a goal by planning steps, using tools, checking results, and adapting their actions with limited human supervision. Unlike simply generating an answer, they can carry out multi-step tasks. It is an application approach, often built around an LLM.