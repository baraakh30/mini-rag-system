# RAG System Implementation

## Overview

This project implements a Retrieval-Augmented Generation (RAG) system from scratch, combining embedding models for information retrieval with question-answering models for answer generation.

## Project Description

The RAG system consists of two main components:

1. **Retriever**: Uses sentence embeddings to find the most relevant information from a knowledge base
2. **Generator**: Extracts precise answers from the retrieved context using a question-answering model

## Technical Stack

- **Embedding Model**: `all-MiniLM-L6-v2` (SentenceTransformers)
- **Question-Answering Model**: `distilbert-base-cased-distilled-squad` (Transformers)
- **Libraries**: PyTorch, Sentence-Transformers, Transformers

## Installation

```bash
pip install sentence-transformers transformers torch
```

## System Architecture

### Retrieval Phase
- Encodes questions and knowledge base documents into embeddings
- Calculates cosine similarity between query and documents
- Retrieves the most relevant context

### Generation Phase
- Takes the retrieved context and original question
- Extracts the specific answer using a fine-tuned QA model

## Implementation Tasks

### Task 1: Initial System Setup
Execute the base RAG system with a predefined knowledge base covering:
- Geographic facts (France, Mount Everest, Great Wall of China)
- Natural phenomena (Amazon rainforest, Photosynthesis)

### Task 2: System Validation
Test the system with four questions to validate retrieval and generation accuracy:
- Mountain identification
- City recognition
- Scientific process understanding
- Geographic measurements

### Task 3: Knowledge Base Extension
Expand the system by:
- Adding new factual information to the knowledge base
- Re-encoding the updated knowledge
- Testing retrieval and generation on new information

## Evaluation Metrics

The system evaluates performance on two dimensions:
- **Retrieval Accuracy**: Correct document identification
- **Generation Accuracy**: Correct answer extraction

Each test question receives 2 points (1 for retrieval, 1 for generation).

## Results

The system demonstrates:
- Effective semantic search capabilities
- Accurate answer extraction from context
- Scalability with knowledge base expansion

## Usage

Run the Jupyter notebook `Model_3_Section_1_Homework.ipynb` sequentially to:
1. Load and configure models
2. Execute the base assessment
3. Test with additional questions
4. Validate extended knowledge base