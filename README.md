# Smart-LLM-Router

A high-performance Smart Routing System that utilizes a tiered LLM architecture to classify user intent and orchestrate specialized expert responses. The system optimizes for latency, contextual accuracy, and cost efficiency by separating lightweight routing from high-capacity reasoning.

---

## Overview

Smart-LLM-Router implements the Router–Orchestrator pattern:
- A fast, lightweight model performs intent classification.
- A larger, specialized model generates high-quality, domain-specific responses.

This design ensures that expensive reasoning is only used when necessary.

---

## Architecture

### Router (Fast Classification Layer)
- Model: llama-3.1-8b-instant
- Purpose: Classifies user queries
- Categories:
  - Technical
  - Billing
  - General
- Optimized for ultra-low latency

### Expert (High-Capacity Response Layer)
- Model: llama-3.3-70b-versatile
- Purpose: Generates accurate, domain-specific responses
- Uses tailored system prompts
- Invoked only after routing decision

---

## Expert Definitions

### Technical Expert
- Role: Senior Software Engineer
- Focus: Debugging, architecture, implementation
- Style: Structured and code-centric

### Billing Expert
- Role: Customer Support Specialist
- Focus: Payments, refunds, policy clarification
- Style: Empathetic and precise

### General Expert
- Role: General Assistant
- Focus: Everyday queries
- Style: Friendly and helpful

---

## Tech Stack

- Inference Engine: Groq Cloud
- Models:
  - Llama 3.1 8B (Routing)
  - Llama 3.3 70B (Experts)
- Language: Python 3.12
- Environment: Kaggle / Jupyter

---

## Installation

Install dependencies:

pip install groq

---

## Usage

The main entry point is the process_request function.

Example:

user_query = "My python script is throwing an IndexError on line 5."
response = process_request(user_query)
print(response)

---

## Logic Flow

1. User submits a query
2. Router classifies intent
3. System logs routing decision
4. Selected expert generates response
5. Final answer returned to user

---

## Benefits

- Speed: Reduced time to first token
- Cost Efficiency: Large models used only when required
- Precision: Domain-isolated system prompts
- Scalability: Easy addition of new experts

---

## License

MIT License
