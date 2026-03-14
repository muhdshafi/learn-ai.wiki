<img width="598" height="508" alt="image" src="https://github.com/user-attachments/assets/d76af6bc-19f1-4671-9684-4715f31cc9b8" />

We use pgvector instead of standard PostgreSQL

* Standard PostgreSQL is designed for exact matches (e.g., "Find a user with ID 5"). However, AI models "talk" in Vectors—long lists of numbers that represent the meaning of a sentence.

* The Problem: Standard Postgres doesn't know what to do with a list of 768 numbers. It can't compare them efficiently.

* The Solution (pgvector): This extension adds a new Vector Data Type. It allows Postgres to calculate the "distance" between two vectors. If the distance is small, the meanings are similar.

* Efficiency: It provides specialized indexing (like HNSW) that allows you to search through millions of documents in milliseconds to find the most relevant context for your AI.

**Enable the AI Extension:**
Even if the pgvector code is present in your Docker image, it is "turned off" by default in every new database for security and performance.
``` sql
docker exec -it archivist-db psql -U postgres -d archivist_db -c "CREATE EXTENSION IF NOT EXISTS vector;"
```
In a RAG pipeline, you use two different models because they are specialized for two completely different tasks.
**Pull the Embedding Model (Required for RAG):**
The Job: This model is the Translator. It takes your text (like a Markdown note) and turns it into a 768-dimension vector.

Why this one: nomic-embed-text is highly efficient and has a large "context window," meaning it can understand long notes better than older models. It is designed only for math, not for talking.

RAG Role: It "indexes" your knowledge so the database can find it later.
``` sql
docker exec -it archivist-ollama ollama pull nomic-embed-text
```

Pull the Chat Model:
The Job: This model is the Writer. It takes the context found by the database and uses it to write a human-like answer.

Why this one: llama3 is a "General Purpose" model. It is great at reasoning, following instructions, and being helpful. It is too "heavy" and slow to use for generating thousands of embeddings, but perfect for the final conversation.

RAG Role: It takes the "clue" retrieved by Postgres and turns it into a useful response.
``` sql
docker exec -it archivist-ollama ollama pull llama3
```

