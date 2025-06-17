# Introduction

- Model Context Protocol (MCP) developed by Anthropic
- Agent Communication Protocol (ACP) developed by IBM Research
- Agent2Agent (A2A) Protocol developed by Google

## Articles

- https://chatgpt.com/share/68515b08-cc30-800c-802e-5efd2ef51840

```mermaid
flowchart TD
    %% Containers
    subgraph AgentA_Service["Agent A (Requester)"]
        A1[FastAPI Server]
        A2[Task Initiator]
        A3[ACP Message Builder]
        A4[MCP Client]
    end

    subgraph AgentB_Service["Agent B (Analyzer)"]
        B1[FastAPI Server]
        B2[ACP Message Handler]
        B3[LLM-Based Analyzer]
        B4[MCP Client]
    end

    subgraph MCP_Service["MCP (Model Context Protocol)"]
        M1[Task Context API]
        M2[Memory Update API]
        M3[In-memory Context Store]
    end

    subgraph A2A_Router["A2A Router (Agent-to-Agent Protocol)"]
        R1[HTTP Router]
        R2[Endpoint Registry - optional]
    end

    %% Interactions
    A2 --> A3
    A3 --> R1
    R1 --> B2
    B2 --> B3
    B3 --> B4
    B4 --> M1
    B4 --> M2
    B3 --> B2
    B2 --> R1
    R1 --> A1
    A1 --> A4
    A4 --> M2

    %% Styling
    style AgentA_Service fill:#fce4ec,stroke:#333,stroke-width:1.5px
    style AgentB_Service fill:#e8f5e9,stroke:#333,stroke-width:1.5px
    style MCP_Service fill:#e0f7fa,stroke:#333,stroke-width:1.5px
    style A2A_Router fill:#ede7f6,stroke:#333,stroke-width:1.5px
```

- https://camunda.com/blog/2025/05/mcp-acp-a2a-growing-world-inter-agent-communication/
- https://akka.io/blog/mcp-a2a-acp-what-does-it-all-mean
- https://arxiv.org/html/2505.02279v1

