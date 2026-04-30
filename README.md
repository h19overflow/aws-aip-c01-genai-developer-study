# AWS Certified AI Practitioner / Generative AI Developer Study Resources

Student-friendly notes and diagrams for learning AWS generative AI services, patterns, and exam-relevant architecture decisions.

## How To Use This Repository

1. Start with the notes in `notes/`.
2. Use the diagrams in `assets/images/` to review each topic visually.
3. Revisit weak areas by service domain: AI, compute, storage, OpenSearch, and performance optimization.

## Contents

- `notes/performance-optimization.md` - guided study path for latency, retrieval performance, tuning, resilience, and cross-region inference.
- `assets/images/ai/` - AgentCore and integration pattern diagrams.
- `assets/images/compute/` - ECS and Fargate diagrams.
- `assets/images/storage/` - S3, database storage, replication, and infrastructure diagrams.
- `assets/images/Amazon-OpenSearch-Service/` - OpenSearch indexing, shards, and managed service diagrams.
- `assets/images/chapter-performance-optimization/` - performance optimization diagrams used by the notes.

## Local-Only Files

PDF course material is intentionally ignored by git. Keep any official or licensed PDFs local and do not redistribute them from this repository.

## Suggested Study Flow

1. Learn the core AWS generative AI service map.
2. Study Bedrock invocation, model access, IAM boundaries, and integration patterns.
3. Review RAG components: embeddings, vector stores, chunking, metadata, and retrieval evaluation.
4. Compare storage and database choices for AI workloads.
5. Practice performance tradeoffs around latency, caching, routing, retries, and regional inference.
