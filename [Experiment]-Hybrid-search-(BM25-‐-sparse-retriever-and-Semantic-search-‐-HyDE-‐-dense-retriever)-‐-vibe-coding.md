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

```
draw the workflow of HyDE search API in the mermaid format
```

```
draw the workflow of Hybrid search API in the mermaid format (in each component please reference .cs class on the box)
```

Ref: https://github.com/thangchung/sk-hybrid-search/tree/main/docs

## Convert it to use `Microsoft.Extensions.AI` (Semantic Kernel)

```
Convert HyDE search to use Semantic Kernel and use Ollama as an additional AI model provider. Make sure you build and run it as the current working version. If cannot convert it, please let me know, don't try to make it non-working version.
```

=> didn't work well

```
Convert HyDE search to use `Semantic Kernel` and use Ollama as an additional AI model provider. Make sure you build and run it as the current working version. Don't use other libraries instead of `Semantic Kernel`. Keep the implementation simple as possible. If you cannot convert it, please let me know, don't try to make it non-working version.
```

Ref:

- https://github.com/thangchung/sk-hybrid-search/commit/ca5e501404c95a726e3a3416407e6bd7c2b93f3f
- https://github.com/thangchung/sk-hybrid-search/tree/ca5e501404c95a726e3a3416407e6bd7c2b93f3f

## Hybrid search with HyDE and BM25 (in-memory)

```
Now let's review, plan, design and implement (convert if possible) the hybrid search version (In-memory component - BM25 as not implemented yet, Semantic Search - HyDe as current implementation that works well). Notice that you should keep the same code and libraries used as simple as possible. If you cannot convert it, please let me know, don't try to make it non-working version.
```


```
Great! I can see that the hybrid search system initialized successfully:

✅ Successful indexing: Both BM25 and HyDE components indexed 5 documents
✅ BM25 working: BM25 indexed successfully with average document length of 27.8
✅ Initialization complete: "🌐 Hybrid Search API is ready! (BM25 + HyDE)"
```

```
🎉 Implementation Complete!
I have successfully transformed your existing HyDE search system into a full hybrid search solution that combines BM25 keyword search with HyDE semantic search. Here's what was accomplished:

✅ Core Implementation

- BM25Service: Complete TF-IDF keyword search with configurable parameters
- HybridSearchService: Intelligent combination of BM25 + HyDE with score normalization
- Enhanced Configuration: Flexible weight management and component control
- Updated API: New hybrid endpoints with detailed metrics

✅ Verified Working
From the console output, we confirmed:

- Both BM25 and HyDE successfully indexed 5 documents
- Hybrid search service initialized properly
- API is running with Swagger documentation
- Clean build with no compilation errors

✅ Key Features

- Configurable Weights: Default 30% BM25 + 70% HyDE (adjustable)
- Score Normalization: MinMax and ZScore strategies for fair combination
- Comprehensive Metrics: Individual and combined scores for analysis
- Backward Compatibility: All existing endpoints still work
- High Performance: Efficient vector operations and memory management

🚀 Ready to Use

- Aspire Dashboard: [https://localhost:17139](vscode-file://vscode-app/c:/Users/thangchung/AppData/Local/Programs/Microsoft%20VS%20Code%20Insiders/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) (already running)
- Primary Endpoint: POST /api/search/hybrid
- Quick Search: GET /api/search/quick?q={query} (now uses hybrid)
- Documentation: Available at /swagger

The hybrid approach gives you the best of both worlds - BM25 excels at exact keyword matches while HyDE provides semantic understanding. The configurable weights let you optimize for different use cases, and the detailed metrics help you understand how each component contributes to the final results.
```

Ref:

- https://github.com/thangchung/sk-hybrid-search/commit/0b97afa4ee43778932e26356278eeaf4eca0e6a5
- https://github.com/thangchung/sk-hybrid-search/tree/0b97afa4ee43778932e26356278eeaf4eca0e6a5

## Add more BM25 provider for ElasticSearch

```
Currently,  we have an in-memory component - BM25, review and add one more provider for ElasticSearch, make it a configurable option like OpenAI and Ollama in this codebase. Finally, you modify .NET Aspire to add that ElasticSearch component as well. Notice that you make sure you use the simplest implementation possible. If you cannot convert it, please let me know, don't try to make it non-working version.
```

Ref:

- https://github.com/thangchung/sk-hybrid-search/commit/de07ec184a1a327a3fb1b85862b84fff503a380b
- https://github.com/thangchung/sk-hybrid-search/tree/de07ec184a1a327a3fb1b85862b84fff503a380b

![image](https://github.com/user-attachments/assets/c061aea0-e8db-49e8-bd27-b55de992d489)

Reference the hybrid search above.

## References
- https://www.trieve.ai/blog/firecrawl-and-trieve
- HyDE: https://arxiv.org/abs/2212.10496
  - https://github.com/NirDiamant/RAG_Techniques/blob/main/all_rag_techniques/HyDe_Hypothetical_Document_Embedding.ipynb
  - https://medium.com/@danushidk507/rag-series-v-hypothetical-document-embeddings-hyde-e974d35ed688
- https://github.com/georg-jung/HyDE-with-Phi3-talk
- https://medium.com/etoai/hybrid-search-combining-bm25-and-semantic-search-for-better-results-with-lan-1358038fe7e6
 
