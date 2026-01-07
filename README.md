# Intro to Weave Workshop

This repository contains onboarding materials to help users learn and experiment with
**Weights & Biases (W&B) Weave** for tracing and evaluating GenAI applications.

---

## Overview

In this workshop, you will learn how to:

- Trace GenAI applications using **W&B Weave**
- Log and evaluate model outputs across prompts and datasets
- Build and inspect simple AI-powered data apps
- Integrate Weave with OpenAI, Anthropic, Vertex AI, and the W&B Inference Service

---

## Repository Structure

.
├── intro-workshop/
│ └── walkthrough notebook demonstrating Weave tracing and evaluation
│
├── pdf_summarizer/
│ └── Streamlit app (Git submodule) that summarizes PDFs and logs results to Weave
│
└── README.md


### `intro-workshop/`
Contains a step-by-step walkthrough notebook that demonstrates:
- Prompt tracing
- Model evaluation
- Using Weave with OpenAI, Vertex AI, and the W&B Inference Service (wandb.ai users)

### `pdf_summarizer/` (submodule)
An example **Streamlit app** that:
- Accepts PDF uploads
- Generates summaries using LLMs
- Logs traces and evaluations to **Weave**

This directory is a **Git submodule**, pointing to an external repository.

---

## Getting Started

### 1. Clone the repository (with submodules)

```bash
git clone --recurse-submodules https://github.com/wandb/weave-intro-workshop.git
cd weave-intro-workshop

## Setup

Create a `.env` file with your API keys (note: not all of them will be necessary depending on which notebook/repo you run):

```env
OPENAI_API_KEY=your_openai_api_key
ANTHROPIC_API_KEY=your_anthropic_api_key
WANDB_API_KEY=your_wandb_api_key
WANDB_ENTITY=your_wandb_team_name
WANDB_BASE_URL=your_wandb_deployment # leave blank if using wandb.ai
VERTEXAI_PROJECT_ID=vertex_ai_project
VERTEXAI_LOCATION=vertex_ai_region