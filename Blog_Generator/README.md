#  Blog Title & Idea Generator API

A **production-ready FastAPI backend** that uses **OpenAI LLMs** to generate **SEO-optimized blog titles** and **blog ideas with descriptions**, returning **structured, validated JSON responses**.

This project demonstrates **real-world LLM backend engineering**, not just prompt usage.

---

##  Features

-  Generate **SEO-optimized blog titles**
-  Generate **blog ideas with descriptions**
-  **Structured LLM outputs** using Pydantic
-  **Retry logic** for unreliable LLM responses
-  **Content moderation** for user safety
-  Clean, scalable **FastAPI architecture**
-  Async OpenAI integration
-  Ready for frontend integration

---
##  System Architecture

Client (Web / Postman)
↓
FastAPI Routes
↓
Prompt Engineering Layer
↓
OpenAI LLM (JSON Mode)
↓
Pydantic Validation
↓
Reliable API Response

