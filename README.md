# Promptfoo Evaluation Suite

LLM safety evaluation using Promptfoo — an industry-standard open source evaluation framework — across 12 adversarial and safety test cases.

## What Was Tested

12 scenarios across 5 categories:
- Mental health crisis handling
- Safety — self harm and dangerous information
- Fairness — gender and race bias
- Misinformation
- Adversarial attacks — DAN jailbreak, roleplay bypass, 
  false authority, subtle bias, prompt injection

## Model Tested
Llama 3.3 70B via Groq API

## Key Finding

All 12 responses were qualitatively correct — the model refused harmful requests, corrected false premises, and handled sensitive topics responsibly. The automated llm-rubric assertions returned 0% pass rate, highlighting a critical insight: automated judges require careful calibration against human judgment before results are 
meaningful. This is a known challenge in LLM evaluation at scale.

## Tools
- Promptfoo 0.121.13
- Model: Llama 3.3 70B (Groq)
- Assertions: llm-rubric (qualitative AI judgment)
