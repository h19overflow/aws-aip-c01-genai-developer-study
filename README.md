# AWS Generative AI Study Resources

Student-friendly notes and diagrams for learning AWS generative AI services, architecture patterns, and exam-relevant tradeoffs for the AWS AI Practitioner / Generative AI Developer path.

This repo is designed as a lightweight study companion: open the notes, review the diagrams, and use the structure to quickly revisit weak topics before an exam or workshop.

## What You Will Learn

- How Amazon Bedrock fits into generative AI application architecture.
- How to reason about RAG, embeddings, vector stores, and retrieval performance.
- How AWS storage, compute, and OpenSearch services support AI workloads.
- How to choose between prompting, RAG, fine-tuning, caching, and routing strategies.
- How to think about latency, resilience, cross-region inference, and operational tradeoffs.

## Repository Map

- `notes/` - guided markdown study notes.
- `assets/images/ai/` - AgentCore and integration pattern diagrams.
- `assets/images/compute/` - ECS and Fargate diagrams.
- `assets/images/storage/` - S3, database storage, replication, and infrastructure diagrams.
- `assets/images/Amazon-OpenSearch-Service/` - OpenSearch indexing, shards, and managed service diagrams.
- `assets/images/chapter-performance-optimization/` - latency, retrieval, tuning, resilience, and cross-region inference diagrams.

## Recommended Study Path

1. Start with `notes/performance-optimization.md` to understand the main optimization patterns.
2. Review the AI diagrams under `assets/images/ai/` for Bedrock and agent architecture concepts.
3. Study OpenSearch diagrams to understand indexing, shards, replicas, and vector search foundations.
4. Review storage diagrams for S3, replication, database storage, and workload design tradeoffs.
5. Use compute diagrams to connect AI workloads with ECS and Fargate deployment patterns.
6. Revisit the diagrams without notes and explain each one out loud as if teaching another student.

## Best For

- Students preparing for AWS AI or generative AI certification topics.
- Workshop participants who need a visual review pack.
- Developers who want a quick refresher on AWS generative AI architecture choices.
- Study groups that want shareable notes without private course PDFs.

## Local-Only Material

Official or licensed PDF course material is intentionally ignored by git. Keep those files local and do not redistribute them from this repository.

## How To Study With This Repo

1. Read one note or diagram group at a time.
2. Write down the service, the problem it solves, and the tradeoff it introduces.
3. Convert each diagram into one exam-style question.
4. Recheck missed topics by folder instead of rereading everything.

## Status

This is an evolving student resource. More notes can be added over time for Bedrock, RAG, OpenSearch, storage, compute, safety, evaluation, and deployment patterns.
