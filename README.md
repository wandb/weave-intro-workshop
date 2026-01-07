# Intro Weave Workshop

This repository contains onboarding materials for users to learn and experiment with **Weights & Biases (W&B) Weave**.

## Overview

These examples walk through how to:
- Trace and evaluate genAI applications using wandb **Weave**.
- Build simple data apps (`pdf_summarizer`) that integrate W&B for tracking

## Structure

- `intro-workshop/` – Walkthrough notebook  
- `pdf_summarizer/` – submodule with an example Streamlit app that summarizes PDF content and logs results to Weave

## Getting Started

1. Clone the repo:
   ```bash
   git clone https://github.com/wandb/weave-intro-workshop.git
   cd recursion-workshop

## Setup

Create a `.env` file with your API keys:

```env
OPENAI_API_KEY=your_openai_api_key
ANTHROPIC_API_KEY=your_anthropic_api_key
WANDB_API_KEY=your_wandb_api_key
WANDB_ENTITY=your_wandb_team_name
