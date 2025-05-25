# Context

I walked through the repo this morning at https://github.com/georg-jung/HyDE-with-Phi3-talk, and found out the slides in German at https://github.com/georg-jung/HyDE-with-Phi3-talk/blob/master/slides.pdf, then I couldn't read them. And I think whether I can use Google AI Studio (Gemini 2.5 Flash Preview 04-17) to help me on translate it to English so that I can learn.

I prompt it like "Convert the German content of PDF at https://github.com/georg-jung/HyDE-with-Phi3-talk/blob/master/slides.pdf to markdown format, then translate it to English. If you cannot translate it, then just keep the original context (mean German)."

<details>
  <summary>Then the output is cool >> Click to expand</summary>

```markdown
I've accessed the PDF and converted its content to Markdown, translating the German parts to English. If there were any words I couldn't translate, I would have kept them in their original German, but in this case, all German phrases were translatable.

Here is the converted and translated content:

---

# HyDE with Phi-3 Talk

A talk by Georg Jung
March 2024
https://georg-jung.de
CC BY-SA 4.0

---

## About Me

*   Georg Jung
*   AI Enthusiast & Freelancer
*   Programmer since 2004
*   Former Software Engineering Lecturer
*   Currently: Bachelor in Applied Computer Science
*   Own podcast on the topic of AI and software development

---

## Agenda

*   What is HyDE?
*   How does HyDE work?
*   HyDE and Retrieval-Augmented Generation (RAG)
*   HyDE and Phi-3
*   Demo
*   Conclusion and Outlook

---

## What is HyDE?

### HyDE stands for "Hypothetical Document Embedding"

*   An approach introduced by Google in May 2023.
*   Goal: Improve the quality of searching for relevant documents.
*   How? By using Large Language Models (LLMs) to generate hypothetical answers.

---

## Classic Search vs. HyDE

*   Classic Search: Keywords or short phrases -> direct matching with documents.
    *   Problems: Synonyms, complex queries, different phrasings.

*   HyDE: Uses LLMs to generate a preliminary (hypothetical) answer to a user query.
    *   This hypothetical answer is then used as an anchor point for the search.

---

## How does HyDE work?

HyDE uses a three-step process:

1.  **Step 1: Generate Hypothetical Answer**
    *   A User Query is fed into an LLM.
    *   The LLM generates a Hypothetical Answer based on the query.

2.  **Step 2: Embedding of the Hypothetical Answer**
    *   The Hypothetical Answer is processed by an Embedding Model.
    *   This creates an Embedding of the Hypothetical Answer (a vector representation).

3.  **Step 3: Search for Similar Documents**
    *   The embedding of the hypothetical answer is used to search a Vector Database.
    *   The database returns Similar Documents that are semantically close to the hypothetical answer.

---

## HyDE and RAG

*   HyDE and Retrieval-Augmented Generation (RAG) complement each other perfectly.
*   RAG: Improves LLM responses by retrieving relevant information from a knowledge base.
*   HyDE: Can improve the retrieval part of RAG by providing more precise embeddings for the search.

---

## HyDE and Phi-3

*   Microsoft's Phi-3: A family of smaller, but powerful LLMs.

*   Why Phi-3 for HyDE?
    *   Costs (API costs)
    *   Speed
    *   Resource-efficient (Locally executable)
    *   Performance (despite small size)

---

## Demo

The code is available on GitHub:
https://github.com/georg-jung/HyDE-with-Phi3-talk-demo

---

## Conclusion and Outlook

*   HyDE is a promising approach to improve document search.
*   Ideal for RAG systems to provide more precise context information.
*   Small LLMs like Phi-3 are well-suited for HyDE and save costs/resources.
*   Possible further development: Combination of HyDE with different retrieval methods.
*   Focus on the quality of the generated hypothetical answers.

---

## Thank you very much!

Questions?

Georg Jung
kontakt@georg-jung.de

---

```

</details>

## Prerequisites

- `VSCode Insider` with `Agent mode` and `devcontainer extensions` installed
- LLM model: `Claude Sonnet 4`

## Implement it in HyDE search C#/.NET

prompt:

```
Implement HyDE search C#/.NET 9
```

```
Add a devcontainer with docker-in-docker:2 feature for .NET environment
```

Ref:
 
- https://github.com/thangchung/sk-hybrid-search/commit/4945f5bdcc79ada5ff4d7ca2499dd494d5115d6a
- https://github.com/thangchung/sk-hybrid-search/tree/4945f5bdcc79ada5ff4d7ca2499dd494d5115d6a

Test:

```powershell
Invoke-RestMethod -Uri "http://localhost:5000/api/search/quick?query=machine%20learning" -Method GET
```

```powershell
$body = @{ query = "machine learning"; maxResults = 3 } | ConvertTo-Json; Invoke-RestMethod -Uri "http://localhost:5000/api/search" -Method POST -Body $body -ContentType "application/json"
```


## Convert to Web project

```
Convert this project to a web `Microsoft.NET.Sdk.Web` target and minimal API style, make sure you build, run, and test it to work well.
```

Ref: 

- https://github.com/thangchung/sk-hybrid-search/commit/4db84c57f53fe4eda3adee8a87c54e97f840257a
- https://github.com/thangchung/sk-hybrid-search/tree/4db84c57f53fe4eda3adee8a87c54e97f840257a

## Add .NET Aspire Host and components

```
Add .NET Aspire Host and components, make sure that you build, run, and make sure it works correctly.
```

=> not working well, still use .NET Aspire 8 => I will do it manually.

## C4 model

```
Show me the structure of the project in the C4 component model in Mermaid format
```

```mermaid
graph TB
    %% External Systems
    User[👤 User<br/>Web Client]
    OpenAI[🤖 OpenAI API<br/>External System]
    
    %% Web API Container
    subgraph WebAPI [HyDE Search Web API Container]
        %% API Layer
        Controller[🌐 Web API Controllers<br/>Component]
        Swagger[📚 Swagger/OpenAPI<br/>Component]
        
        %% Core Business Logic
        HydeService[🔍 HyDE Search Service<br/>Component<br/>---<br/>Main orchestration service<br/>Combines traditional & HyDE search]
        
        %% Supporting Services
        EmbeddingService[🧠 Embedding Service<br/>Component<br/>---<br/>Text to vector embeddings<br/>OpenAI API integration]
        
        HypoDocGen[📝 Hypothetical Document Generator<br/>Component<br/>---<br/>Generates hypothetical docs<br/>Uses LLM completion API]
        
        VectorSim[📊 Vector Similarity Service<br/>Component<br/>---<br/>High-performance calculations<br/>Cosine similarity, dot product]
        
        DocStore[💾 Document Store<br/>Component<br/>---<br/>In-memory document storage<br/>CRUD operations]
        
        %% Mock Services (Alternative implementations)
        MockEmbed[🎭 Mock Embedding Service<br/>Component<br/>---<br/>Testing without API keys<br/>Deterministic embeddings]
        
        MockHypo[🎭 Mock Hypothetical Generator<br/>Component<br/>---<br/>Testing without API keys<br/>Simple text generation]
    end
    
    %% Data Models
    subgraph Models [Domain Models]
        Document[📄 Document<br/>Data Model<br/>---<br/>Id, Title, Content<br/>Embedding, Metadata]
        
        SearchResult[🎯 Search Result<br/>Data Model<br/>---<br/>Document, Similarities<br/>Hypothetical Document]
        
        Config[⚙️ Configuration<br/>Data Model<br/>---<br/>OpenAI settings<br/>HyDE parameters]
    end
    
    %% External System Relationships
    User -->|HTTP Requests| Controller
    Controller -->|API Docs| Swagger
    EmbeddingService -->|Embedding API| OpenAI
    HypoDocGen -->|Completion API| OpenAI
    
    %% Internal Component Relationships
    Controller -->|Orchestrates Search| HydeService
    Controller -->|Document Management| DocStore
    
    HydeService -->|Generate Embeddings| EmbeddingService
    HydeService -->|Generate Hypothetical Docs| HypoDocGen
    HydeService -->|Calculate Similarities| VectorSim
    HydeService -->|Store/Retrieve Docs| DocStore
    
    %% Alternative Mock Implementation (dotted lines)
    HydeService -.->|Alternative Implementation| MockEmbed
    HydeService -.->|Alternative Implementation| MockHypo
    
    %% Data Model Usage
    HydeService -->|Uses| Document
    HydeService -->|Returns| SearchResult
    EmbeddingService -->|Configured by| Config
    HypoDocGen -->|Configured by| Config
    
    %% Styling
    classDef externalSystem fill:#ff6b6b,stroke:#333,stroke-width:2px,color:#fff
    classDef webComponent fill:#4ecdc4,stroke:#333,stroke-width:2px,color:#fff
    classDef businessComponent fill:#45b7d1,stroke:#333,stroke-width:2px,color:#fff
    classDef dataComponent fill:#96ceb4,stroke:#333,stroke-width:2px,color:#fff
    classDef mockComponent fill:#ffeaa7,stroke:#333,stroke-width:2px,color:#333
    
    class User,OpenAI externalSystem
    class Controller,Swagger webComponent
    class HydeService,EmbeddingService,HypoDocGen,VectorSim,DocStore businessComponent
    class Document,SearchResult,Config dataComponent
    class MockEmbed,MockHypo mockComponent
```

## Convert it to use `Microsoft.Extensions.AI` (Semantic Kernel)
TODO

## Keep the same code and libraries used, then review, refactor, and convert code to Hybrid Search (ElasticSearch - BM25, Semantic Search - HyDe)

![image](https://github.com/user-attachments/assets/c061aea0-e8db-49e8-bd27-b55de992d489)

Reference the hybrid search above.

TODO

## References
- https://www.trieve.ai/blog/firecrawl-and-trieve
- HyDE: https://arxiv.org/abs/2212.10496
  - https://github.com/NirDiamant/RAG_Techniques/blob/main/all_rag_techniques/HyDe_Hypothetical_Document_Embedding.ipynb
  - https://medium.com/@danushidk507/rag-series-v-hypothetical-document-embeddings-hyde-e974d35ed688
- https://github.com/georg-jung/HyDE-with-Phi3-talk
- https://medium.com/etoai/hybrid-search-combining-bm25-and-semantic-search-for-better-results-with-lan-1358038fe7e6
 
