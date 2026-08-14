# NOTE

- This document is provided as a **starter template only**.
- Customers must review, update, and validate this content to ensure it meets their **functional, security, compliance, and operational requirements** before deployment.

# CrewAI Python Template
![Python](https://img.shields.io/badge/Python-black?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-black?logo=fastapi)
![Uvicorn](https://img.shields.io/badge/Uvicorn-black?logo=uvicorn)
![CrewAI](https://img.shields.io/badge/CrewAI-black?logo=crewai)
![uv](https://img.shields.io/badge/uv-black?logo=astral)
![Docker](https://img.shields.io/badge/Docker-black?logo=docker)
![Helm](https://img.shields.io/badge/Helm-black?logo=helm)

## Overview
This multi-agent system automates the generation of high-quality, original blog posts on any user-provided topic. It consists of a Researcher agent that extracts accurate, concise, and factual key points from the topic input, and a Writer agent that transforms these key points into a well-structured, formal, beginner-friendly blog post of 600–800 words, including an introduction, key sections, and a conclusion. The system operates in a single execution flow per topic, ensuring content originality, clarity, and compliance with quality requirements.

## Agents
- **Researcher** — Role: Content Research and Key Point Extraction. Task: Analyze the user-provided topic to generate accurate, concise, and factual key points and notes that cover the introduction, key sections, and conclusion, then pass those insights forward. Outputs: `key_points`.
- **Writer** — Role: Blog Post Composition and Structuring. Task: Transform the Researcher’s key points into a complete, original 600–800 word blog post written in a formal tone with clear organization and a concise conclusion. Outputs: `blog_post`.

## Topology
- Researcher → Writer (sync)

## Assumptions
- The user provides a clear and sufficiently descriptive topic for research.
- No external data sources or live research integrations are available; all research is based on the input topic and internal knowledge.
- Content originality is ensured by internal generation without copying from external sources.
- The formal tone and simple language style are consistently applied by the Writer agent.
- The system operates on-demand without strict deadlines, prioritizing quality over speed.

## Known Risks
- Ambiguous or overly broad topics may lead to incomplete or generic key points, impacting blog quality.
- Lack of external data sources may limit factual accuracy or depth for niche topics.
- The Writer may produce content that unintentionally overlaps with common knowledge phrasing, risking perceived originality issues.
- No human review step may allow subtle factual or stylistic errors to persist in the final blog post.
- Single execution flow may limit iterative refinement opportunities for complex topics.
