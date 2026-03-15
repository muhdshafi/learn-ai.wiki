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
### Implementation with Metadata filter, Strict rules and Chat Memory
``` java
@Service
public class ArchivistAiService {

    private final ChatClient chatClient;
    private final VectorStore vectorStore;

    public ArchivistAiService(ChatClient.Builder builder, VectorStore vectorStore, ChatMemory chatMemory) {

        this.vectorStore = vectorStore;
        this.chatClient = builder
                .defaultSystem("""
                        You are a specialized Knowledge Retrieval Assistant.
                        Your ONLY source of truth is the provided context from the user's notes.

                        RULES:
                        1. If the answer is not found in the context, say: "I don't have any notes on that topic."
                        2. Do NOT use your internal knowledge about programming, history, or science.
                        3. If the context is empty, do NOT try to be helpful; simply state you don't have the notes.
                        4. Keep your answers concise and based strictly on the text provided.
                        """)
                .defaultAdvisors(new MessageChatMemoryAdvisor(chatMemory))
                .build();
    }

    public String chatWithNotes(String message, Long folderId) {

        String filter = "folder_id == " + folderId;

        SearchRequest searchRequest = SearchRequest.builder()
                .topK(4)
                .similarityThreshold(0.5)
                .filterExpression(filter)
                .build();

        return chatClient.prompt()
                .user(message)
                .advisors(new QuestionAnswerAdvisor(vectorStore, searchRequest))
                .advisors(a -> a.param(AbstractChatMemoryAdvisor.CHAT_MEMORY_CONVERSATION_ID_KEY, "user_session_" + folderId))
                .call()
                .content();
    }
}

```
### PROMT sample from log
``` 
--- PROMPT ---
System: You are a specialized Knowledge Retrieval Assistant.
Your ONLY source of truth is the provided context from the user's notes.

RULES:
1. If the answer is not found in the context, say: "I don't have any notes on that topic."
2. Do NOT use your internal knowledge about programming, history, or science.
3. If the context is empty, do NOT try to be helpful; simply state you don't have the notes.
4. Keep your answers concise and based strictly on the text provided.

User: Stream API

Context information is below, surrounded by ---------------------

---------------------
{question_answer_context}
---------------------

Given the context and provided history information and not prior knowledge,
reply to the user comment. If the answer is not in the context, inform
the user that you can't answer the question.

Context: {chat_memory_conversation_id=user_session_2, qa_retrieved_documents=[Document{id='6512bd43-d9ca-36e0-ac99-0b0a82652dca', text='Our current project, 'Archivist', is migrating to Spring Boot 3.4. We plan to use Virtual Threads for our background indexing service to improve performance.', media='null', metadata={title=project plan, folder_id=2, distance=0.35871112, doc_id=11}, score=0.6412888765335083}, Document{id='c9f0f895-fb98-3b91-99f5-1fd0297e236d', text='**Java** is a widely used programming language in the field of **Information Technology (IT)**, and it has several advantages and disadvantages. One of the main advantages of Java is its **platform independence**. Java programs run on the **Java Virtual Machine (JVM)**, which allows the same program to run on different operating systems without modification. This “write once, run anywhere” feature makes Java highly portable and popular for enterprise applications. Another advantage is its **strong security features**, such as bytecode verification, automatic memory management, and a built-in security manager. Java also supports **object-oriented programming**, which helps developers create modular, reusable, and maintainable code. Additionally, Java has a **large community and extensive libraries**, making it easier for developers to find resources, frameworks, and support. It is widely used in web development, Android applications, enterprise systems, and cloud-based services. However, Java also has some disadvantages. One major drawback is that Java programs can be **slower compared to languages like C or C++** because they run through the JVM rather than directly on the hardware. Java applications may also **consume more memory**, which can affect performance in some systems. Another disadvantage is that Java code can be **more verbose**, meaning developers often need to write more lines of code to accomplish tasks compared to some modern languages. Furthermore, building graphical user interfaces in Java can sometimes be complex and less visually appealing compared to newer technologies. Despite these limitations, Java remains one of the most reliable and widely used programming languages in the IT industry due to its stability, scalability, security, and strong ecosystem of tools and frameworks.
', media='null', metadata={title=Java, folder_id=2, distance=0.4057927, doc_id=8}, score=0.5942072868347168}, Document{id='45c48cce-2e2d-3fbd-aa1a-fc51c7c6ad26', text='**Functional Programming in Java** is a programming style that focuses on using **functions as first-class elements** and avoiding changes in state or mutable data. It became more prominent in Java after the release of **Java 8**, which introduced several features that support functional programming concepts.

One of the key features enabling functional programming in Java is **lambda expressions**. Lambda expressions allow developers to write anonymous functions in a shorter and cleaner way. Instead of creating a full class or anonymous class, developers can define behavior in a single line of code. This makes the code more readable and concise.

Another important concept is the **functional interface**. A functional interface is an interface that contains only **one abstract method**. Examples include `Runnable`, `Comparator`, and interfaces in the `java.util.function` package such as `Predicate`, `Function`, `Supplier`, and `Consumer`. These interfaces work well with lambda expressions and help developers pass behavior as parameters.

The **Stream API** is also a major part of functional programming in Java. Streams allow developers to process collections of data in a declarative way using operations like `filter()`, `map()`, `reduce()`, and `forEach()`. This helps write code that is shorter, clearer, and easier to maintain.

Functional programming in Java also encourages **immutability**, meaning data should not change once created. This reduces bugs and makes programs safer when running in parallel environments.

Overall, functional programming in Java improves **code readability, modularity, and maintainability**. By combining lambda expressions, functional interfaces, and the Stream API, Java developers can write more efficient and expressive programs while still benefiting from Java’s object-oriented foundation.
', media='null', metadata={title=Functional Programming in Java, folder_id=2, distance=0.40584946, doc_id=9}, score=0.5941505432128906}, Document{id='d3d94468-02a4-3259-b55d-38e6d163e820', text='Java 21 introduced Virtual Threads as a stable feature. They are lightweight threads that reduce the effort of writing, maintaining, and observing high-throughput concurrent applications.', media='null', metadata={title=java 21, folder_id=2, distance=0.48978993, doc_id=10}, score=0.5102100670337677}]}
--- RESPONSE ---
Based on the provided context, it appears that the Stream API is a major part of functional programming in Java, allowing developers to process collections of data in a declarative way using operations like `filter()`, `map()`, `reduce()`, and `forEach()`. This helps write code that is shorter, clearer, and easier to maintain.
----------------

```
### Using Retreival Augmentation Advice
``` java
@Service
public class ArchivistAiService {

    private final ChatClient chatClient;
    private final VectorStore vectorStore;
    private final ChatClient.Builder chatClientBuilder;

    public ArchivistAiService(ChatClient.Builder builder, VectorStore vectorStore, ChatMemory chatMemory) {
        this.vectorStore = vectorStore;
        this.chatClientBuilder = builder; // We need the builder for the transformer

        this.chatClient = builder
                .defaultSystem("""
                        You are a specialized Knowledge Retrieval Assistant.
                        Your ONLY source of truth is the provided context from the user's notes.

                        RULES:
                        1. If the answer is not found in the context, say: "I don't have any notes on that topic."
                        2. Do NOT use your internal knowledge about programming, history, or science.
                        3. If the context is empty, do NOT try to be helpful; simply state you don't have the notes.
                        4. Keep your answers concise and based strictly on the text provided.
                        """)
                .defaultAdvisors(new MessageChatMemoryAdvisor(chatMemory))
                .build();
    }

    public String chatWithNotes(String message, Long folderId) {
        
        // 1. THE TRANSFORMER: This turns "Tell me more" into "Tell me more about Java Virtual Threads"
        // by looking at the ChatMemory history.
        var queryTransformer = CompressionQueryTransformer.builder()
                .chatClientBuilder(chatClientBuilder) 
                .build();

        // 2. THE RETRIEVER: Encapsulates your VectorStore and the Folder Filter
        String filterString = "folder_id == " + folderId;
        var expression = new FilterExpressionTextParser().parse(filterString);
        var retriever = VectorStoreDocumentRetriever.builder()
                .vectorStore(vectorStore)
                .similarityThreshold(0.5)
                .topK(4)
                .filterExpression(expression)
                .build();

        // 3. THE RAG ADVISOR: Orchestrates the transformation and the search
        var ragAdvisor = RetrievalAugmentationAdvisor.builder()
                .queryTransformers(queryTransformer) 
                .documentRetriever(retriever)
                .build();

        return chatClient.prompt()
                .user(message)
                // We use the RAG Advisor instead of QuestionAnswerAdvisor
                .advisors(ragAdvisor, new LoggingAdvisor())
                // Set the session ID so the Transformer knows which history to use
                .advisors(spec -> spec.param(AbstractChatMemoryAdvisor.CHAT_MEMORY_CONVERSATION_ID_KEY, "user_session_" + folderId))
                .call()
                .content();
    }
}
```

