# Multimodal AI — How AI Understands Images

> FDE Full Course #16 — [How AI Understands Images? Build a Multimodal AI App](https://www.youtube.com/watch?v=Ab36pXiE6IQ&list=PLWSlr9idVBc0&index=16), Coder Army.
>
> Study notes based on the topics in the lecture description, with additional explanations of Vision Transformers, visual embeddings, LLM inference, and multimodal RAG. These are explanatory notes, not a verbatim video transcript.

## End-to-End Architecture

![End-to-end multimodal LLM architecture: image patches, patch embeddings, Vision Transformer, projection adapter, text tokenizer, token embeddings, combined multimodal sequence, and LLM response](./multimodal-llm-flow.png)

The diagram illustrates a projection-based vision-language model. The tensor dimensions are examples, not universal model specifications. For simplicity, it assumes a 224 × 224 RGB image, 16 × 16 patches, a 768-dimensional vision encoder, a 4,096-dimensional LLM, and no extra special tokens or vision-token resampling.

## Table of Contents

1. [What is Multimodal AI?](#1-what-is-multimodal-ai)
2. [Multimodal vs. Multi-Model](#2-multimodal-vs-multi-model)
3. [How computers represent images](#3-how-do-computers-represent-images)
4. [Image patches](#4-image-patches)
5. [Patch embeddings](#5-patch-embeddings)
6. [Vision encoder and Vision Transformer](#6-vision-encoder-vision-transformer)
7. [Text embeddings vs. visual embeddings](#7-text-embeddings-vs-visual-embeddings)
8. [Projection / adapter layer](#8-projection--adapter-layer)
9. [How text and images are processed together](#9-how-text-and-images-are-processed-together)
10. [OCR vs. multimodal LLMs](#10-ocr-vs-multimodal-llms)
11. [How a multimodal model learns](#11-how-does-a-multimodal-model-learn)
12. [Building a multimodal chat application](#12-building-a-multimodal-chat-application)
13. [Multimodal AI vs. multimodal RAG](#13-multimodal-ai-vs-multimodal-rag)
14. [Final summary](#14-final-summary)
15. [References](#references)

---

## 1. What is Multimodal AI?

A **modality** refers to a type of data or information.

| Modality | Examples |
| --- | --- |
| Text | Documents, prompts, messages |
| Image | Photos, screenshots, diagrams |
| Audio | Speech, recordings, sounds |
| Video | Moving visuals, video clips |

**Multimodal AI is an AI system capable of processing or generating information across multiple modalities.**

For example, suppose a user uploads a picture of a red car and asks:

> What color is this car?

The model responds:

> The car is red.

The model understands both the textual question and the visual content. Multimodal AI extends the concepts used in text-based LLMs — embeddings, Transformers, and attention — to other types of data.

## 2. Multimodal vs. Multi-Model

These are two different concepts.

| Feature | Multimodal | Multi-Model |
| --- | --- | --- |
| Refers to | Multiple data types | Multiple AI models |
| Focus | Input/output capabilities | System architecture |
| Example | A model that understands text and images | A system using separate OCR and language models |
| Requires multiple models? | Not necessarily | Yes |
| Requires multiple modalities? | Yes, across its inputs and/or outputs | No |

A system can be both multimodal and multi-model.

For example, a system that uses Whisper to process audio and a separate LLM to interpret its transcription is a multi-model system with multimodal input capabilities.

---

## 3. How do computers represent images?

A computer does not directly see a dog, a car, or a person. It sees numerical values representing pixels.

### Pixels and RGB values

An RGB image consists of three color channels:

- **R:** Red
- **G:** Green
- **B:** Blue

For an 8-bit RGB image, each channel typically has a value between 0 and 255.

| Color | RGB representation |
| --- | --- |
| Red | `[255, 0, 0]` |
| Green | `[0, 255, 0]` |
| Blue | `[0, 0, 255]` |
| White | `[255, 255, 255]` |
| Black | `[0, 0, 0]` |
| Orange | `[255, 100, 50]` |

An image of size 224 × 224 pixels can be represented as a three-dimensional tensor with shape:

$$
224 \times 224 \times 3
$$

The total number of channel values is:

$$
224 \times 224 \times 3 = 150,528
$$

An image-processing pipeline generally decodes the image file, resizes or otherwise preprocesses it as required by the model, and normalizes the pixel values before learned feature extraction. Some frameworks store tensors as channels-first rather than channels-last.

Processing every individual pixel as a Transformer token can be computationally expensive. This is why many Vision Transformers divide images into patches.

## 4. Image Patches

A text tokenizer divides a sentence into tokens. A Vision Transformer follows a similar idea by dividing an image into smaller spatial regions called **patches**.

Suppose:

- Image size: 224 × 224 pixels.
- Patch size: 16 × 16 pixels.
- Color channels: 3 (RGB).

### Number of patches

$$
\frac{224}{16} \times \frac{224}{16} = 14 \times 14 = 196
$$

### Values within each patch

$$
16 \times 16 \times 3 = 768
$$

Therefore, this image is divided into **196 patches**, each containing **768 numerical channel values**.

| Text processing | Image processing |
| --- | --- |
| Sentence | Image |
| Text token | Image patch |
| Token sequence | Patch sequence |
| Token embedding | Patch embedding |
| Token position | Spatial patch position |

Unlike a text token, an image patch is not necessarily a meaningful object or concept. It is simply a smaller region of the image.

## 5. Patch Embeddings

Each patch is flattened into a vector and mapped through a learned projection to create a patch embedding.

Using one example patch:

- Patch shape: `16 × 16 × 3`.
- Flattened shape: `768`.
- Example raw pixel vector: `[125, 200, 145, 231, ...]`.
- Example patch embedding: `[0.21, -0.52, 0.81, ...]`.

The following numerical values illustrate the difference between raw pixel inputs and learned features; they are not measured outputs from a particular model.

A learned linear patch embedding can be written as:

$$
E_{patch} = X_{patch} W_{patch} + b_{patch}
$$

where:

- $X_{patch}$ is the flattened, preprocessed patch vector.
- $W_{patch}$ is a learned projection matrix.
- $b_{patch}$ is a learned bias vector.
- $E_{patch}$ is the resulting patch embedding.

If the model has an embedding size of 768, each of the 196 patches produces a 768-dimensional embedding:

$$
196 \times 768
$$

The raw vector and patch embedding may have the same dimensionality, but their meanings differ.

- **Raw pixel vector:** represents color intensities.
- **Patch embedding:** represents features in a learned vector space.

For text, an initial token embedding is typically obtained by using a token ID to look up a vector in a learned embedding matrix. For images, patch embeddings are computed from pixel values using learned weights.

> Some implementations use a convolution with kernel size and stride equal to the patch size instead of explicitly flattening each patch. The operation can be equivalent to a linear patch projection.

---

## 6. Vision Encoder (Vision Transformer)

A **vision encoder** is a neural network responsible for converting an image into useful numerical representations. One popular architecture is the **Vision Transformer (ViT)**, introduced in [An Image is Worth 16x16 Words](https://arxiv.org/abs/2010.11929).

The image processing branch in the main diagram contains:

1. Input image.
2. Patch extraction.
3. Flattening and learned patch projection.
4. Positional information.
5. Vision Transformer encoder layers.
6. Contextual visual embeddings.

### 6.1 Positional information

Imagine shuffling all the patches of a picture. Each individual patch retains its colors and shapes, but the original spatial relationships are lost.

Positional information helps the Transformer distinguish where patches belong in the image. In a simple ViT, a learned positional embedding can be added to each patch embedding:

$$
Z_0 = E_{patches} + E_{position}
$$

The example shape remains $196 \times 768$ when no extra tokens are included.

### 6.2 How attention works on images

Suppose an image contains a dog. Different patches may contain its ears, eyes, nose, legs, and tail.

Through self-attention, each patch representation can incorporate information from other relevant patches. Early layers may capture local features, and deeper representations can incorporate broader relationships across the image.

The underlying attention mechanism is the familiar scaled dot-product attention:

$$
\operatorname{Attention}(Q,K,V)
=\operatorname{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

- **Query (Q):** information a patch uses to attend to other representations.
- **Key (K):** information used to compute its relevance to a query.
- **Value (V):** information combined using the attention weights.
- **$d_k$:** dimensionality of the query and key vectors per attention head.

These matrices are calculated from the patch sequence using learned projection weights.

The fundamental difference from the initial text Transformer input is that the sequence is made up of image patch representations instead of text token representations.

### 6.3 Transformer encoder layers

A typical Vision Transformer encoder repeatedly applies:

- Multi-head self-attention.
- Feed-forward layers.
- Residual connections.
- Normalization.

Its output consists of **contextual visual embeddings**, representing image features after interactions between patches. In our example, their shape is still $196 \times 768$.

> A vision encoder is not necessarily a ViT. Other architectures can use convolutional networks, hybrid models, or different visual tokenization strategies.

## 7. Text Embeddings vs. Visual Embeddings

| Feature | Text embedding | Visual embedding |
| --- | --- | --- |
| Input | Text | Image |
| Initial processing unit | Text token | Image patch |
| Model | Text embedding layer or text encoder | Vision encoder |
| Captures | Linguistic and semantic features | Visual and spatial features |
| Example | Representation of the word "dog" | Representation of visual features of a dog |
| Output | Numerical vectors | Numerical vectors |

Both are vector representations, but they are not automatically compatible or directly comparable.

### How does AI associate an image of a dog with the word "dog"?

Through training on image-text pairs.

For example, [CLIP (Contrastive Language–Image Pre-training)](https://arxiv.org/abs/2103.00020) learns a shared representation space by training image and text encoders to produce higher similarity scores for matching pairs and lower scores for mismatched pairs.

For instance:

| Image | Text | Desired relationship after training |
| --- | --- | --- |
| Dog photograph | "A dog" | Higher similarity |
| Cat photograph | "A cat" | Higher similarity |
| Car photograph | "A dog" | Lower similarity |

The image and text representations may be compared using cosine similarity when they have been trained in a compatible shared space.

This is particularly useful for multimodal semantic search and RAG.

**Important distinction:** a pooled CLIP image embedding used for search is not necessarily the same representation as the sequence of visual patch embeddings passed to a generative multimodal LLM.

---

## 8. Projection / Adapter Layer

This is one of the most important components of the projection-based multimodal LLM architecture.

Suppose a vision encoder outputs visual features with 768 dimensions, but the LLM expects input embeddings with 4,096 dimensions.

The visual embeddings cannot be concatenated directly with the text embeddings because their dimensions differ. A learned projection layer (also called a vision-language adapter or connector) transforms the visual representations into a space the LLM can process.

### Example tensor transformations

| Component | Shape |
| --- | --- |
| Vision encoder output | `196 × 768` |
| Linear projection matrix | `768 × 4096` |
| LLM-compatible visual embeddings | `196 × 4096` |

Mathematically:

$$
H_{visual} = Z_{visual} W + b
$$

$$
(196 \times 768)(768 \times 4096)
= 196 \times 4096
$$

The adapter does more than change dimensionality: its weights are learned to make visual information usable by the language model.

**There are two distinct learned projections in our architecture:**

| Transformation | Purpose |
| --- | --- |
| Patch projection | Converts flattened RGB values into the vision encoder's input embeddings |
| Vision-to-LLM adapter | Converts contextual vision features into the LLM's input representation |

[LLaVA (Large Language and Vision Assistant)](https://arxiv.org/abs/2304.08485) is an example of a multimodal architecture connecting a vision encoder and an LLM through a learned projection.

Not every multimodal model uses this exact structure. Some employ cross-attention, MLP adapters, token resampling, or other integration techniques.

## 9. How text and images are processed together

Suppose the user uploads an image of a golden retriever and asks:

> What animal is shown in this image?

Refer to the unified architecture at the top of the notes for the complete flow.

### 9.1 Image path

| Step | Operation | Output shape |
| --- | --- | --- |
| 1 | Decode and resize RGB image | `224 × 224 × 3` |
| 2 | Extract 16 × 16 patches | `196 × 16 × 16 × 3` |
| 3 | Flatten patches and normalize pixel values | `196 × 768` |
| 4 | Learned patch projection | `196 × 768` |
| 5 | Add spatial positional information | `196 × 768` |
| 6 | Vision Transformer encoder | `196 × 768` |
| 7 | Vision-to-LLM projection / adapter | `196 × 4096` |

### 9.2 Text path

The user prompt is processed separately:

1. The tokenizer splits the prompt into subword tokens.
2. Each token is mapped to a vocabulary ID.
3. The LLM's embedding matrix looks up a learned vector for each ID.
4. The resulting token embedding sequence has shape $N \times 4096$, where $N$ is the number of text tokens.

For a vocabulary of size $V$, the LLM's token embedding matrix has illustrative shape:

$$
E_{text} \in \mathbb{R}^{V \times 4096}
$$

### 9.3 Combined multimodal sequence

In this example, both visual and text embeddings now have the same embedding dimension:

$$
H_{visual} \in \mathbb{R}^{196 \times 4096}
$$

$$
H_{text} \in \mathbb{R}^{N \times 4096}
$$

They can be integrated into the LLM's ordered input sequence:

$$
H_{combined} \in \mathbb{R}^{(196+N) \times 4096}
$$

The actual order follows the model's prompt format and image placeholders. Real implementations may include additional system tokens, image delimiters, padding, or special visual tokens.

### 9.4 Large language model inference

The LLM processes this combined multimodal context with its Transformer layers. In a decoder-only architecture, causal attention allows generated response tokens to attend to preceding visual and text representations.

The model predicts the next token, selects a token according to its decoding strategy, and repeats the process autoregressively until the response is complete. Generated token IDs are decoded into text.

Example response:

> The image shows a golden retriever.

**The image does not necessarily need to be translated into a textual description before the LLM processes it.** In this architecture, visual embeddings themselves become part of the LLM's input.

---

## 10. OCR vs. Multimodal LLMs

OCR stands for **Optical Character Recognition**. Its primary purpose is to extract text from images.

Consider a screenshot showing:

```text
Payment failed
Error: Insufficient funds
Transaction amount: $250.00
Try again
```

OCR could return the displayed text. A multimodal LLM, when asked why the payment failed, could interpret the message and explain:

> The transaction appears to have failed because the available funds are insufficient for the $250 payment.

| Capability | OCR | Multimodal LLM |
| --- | --- | --- |
| Extract text | Yes | Yes |
| Recognize general objects | Generally no | Yes |
| Understand visual context | Limited | Yes |
| Interpret charts | Limited | Yes |
| Answer questions | No, by itself | Yes |
| Reason about an image | No, by itself | Yes |

OCR can still be preferable for precise and systematic text extraction. Multimodal LLMs can misread small text, numerical values, or complex layouts, so important results should be checked against the original source. OCR can also be used alongside multimodal LLMs.

## 11. How does a multimodal model learn?

A simplified training pipeline consists of three stages:

| Stage | Purpose |
| --- | --- |
| Vision encoder training | Learn useful visual features from image datasets, potentially with image-text supervision |
| Vision-language alignment | Learn to make visual representations usable alongside language, often using image-caption pairs |
| Multimodal instruction tuning | Learn to follow instructions and answer questions involving images |

For example, during instruction tuning, a training sample may consist of an image of a dog, the question "What animal is this?", and the expected answer "A dog."

The exact training strategy depends on the architecture. Some models freeze their pretrained vision encoder or LLM while training an adapter; other models fine-tune multiple components jointly.

---

## 12. Building a Multimodal Chat Application

As an AI engineer, you typically do not need to implement the vision encoder, projection layer, or attention mechanism yourself when using a multimodal model API.

### Application architecture

```text
React Frontend (text input + image upload)
                |
                | HTTP request
                v
FastAPI Backend (validation + conversation history)
                |
                | Text + image
                v
Multimodal Model API (vision processing + LLM inference)
                |
                v
Generated response
```

Your application responsibilities include:

- Accepting text and image uploads.
- Validating image formats and sizes.
- Sending text and images to the multimodal model API.
- Maintaining conversation history and relevant image references.
- Handling errors and responses.
- Rendering the generated answer.

The model provider handles the internal neural network operations.

### Maintaining conversation history

If an API is stateless, the application needs to preserve the relevant conversation messages and image references so the model can use them in follow-up questions.

Conceptual Python example:

```python
conversation_history = [
    {
        "role": "user",
        "content": [
            {"type": "image", "data": image_reference},
            {"type": "text", "text": "What animal is this?"}
        ]
    },
    {
        "role": "assistant",
        "content": "It is a dog."
    },
    {
        "role": "user",
        "content": "What breed is it?"
    }
]
```

This is a conceptual representation, not an exact provider-specific API request. Define `image_reference` and adapt the message schema to the selected API. Depending on the provider, images might be supplied as uploaded file references, URLs, or encoded image data. Stateful APIs may manage part of the conversation for you.

## 13. Multimodal AI vs. Multimodal RAG

This connects directly with embeddings, vector databases, semantic search, and retrieval-augmented generation (RAG).

| Multimodal AI | Multimodal RAG |
| --- | --- |
| Image + question | User query |
| Process the supplied inputs with a multimodal LLM | Embed query and retrieve relevant content |
| Generate an answer from the input and model knowledge | Supply retrieved images and/or text to a multimodal LLM |
| Retrieval is not required | Generate an answer grounded in retrieved evidence |

### RAG embeddings vs. internal multimodal LLM embeddings

| RAG embeddings | Internal multimodal LLM embeddings |
| --- | --- |
| Used for information retrieval | Used for model inference |
| Can be stored in a vector database | Usually computed during inference |
| Used for similarity comparison | Used for attention and generation |
| Help find relevant content | Help understand supplied content |
| May use one pooled vector per image or chunk | May use a sequence of visual and text token vectors |

For example, in **Cerebrum**, multimodal RAG could allow users to store screenshots, architecture diagrams, documents, and photographs, then retrieve relevant information using natural language queries.

A model such as CLIP could support text-to-image retrieval using compatible embeddings. The retrieved original images and relevant text could then be supplied to a multimodal LLM to answer the user's question.

**The retrieval embedding and the LLM's internal embedding serve different purposes.** An application generally sends the retrieved source content or supported image references to the model, rather than arbitrary vector-database embeddings.

---

## 14. Final Summary

| Component | Responsibility |
| --- | --- |
| Pixel | Represents color information |
| Image patch | Divides an image into smaller regions |
| Flattening | Converts the spatial RGB patch into a numerical vector |
| Patch embedding | Converts raw patch values into learned vectors |
| Positional information | Preserves spatial relationships |
| Vision encoder | Extracts contextual visual features |
| Visual embeddings | Numerically represent image information |
| Projection / adapter layer | Adapts visual representations for the LLM |
| Text tokenizer | Splits text into tokens and maps them to vocabulary IDs |
| Token embedding matrix | Converts text token IDs into learned vectors |
| Combined sequence | Integrates visual and text embeddings |
| Multimodal LLM | Processes both modalities through Transformer layers |
| Output decoding | Converts generated token IDs into text |

**Key takeaway:** Just as an LLM processes text by converting tokens into embeddings, a projection-based multimodal LLM can process images by converting visual content into learned embeddings, aligning those embeddings with its language-model inputs, integrating them with text representations, and using Transformer mechanisms to generate a response.

## References

- Coder Army — [How AI Understands Images? Build a Multimodal AI App | FDE Full Course #16](https://www.youtube.com/watch?v=Ab36pXiE6IQ).
- Dosovitskiy et al. — [An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale](https://arxiv.org/abs/2010.11929) (ViT, 2020).
- Radford et al. — [Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020) (CLIP, 2021).
- Liu et al. — [Visual Instruction Tuning](https://arxiv.org/abs/2304.08485) (LLaVA, 2023).
