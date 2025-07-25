## Articles

- https://github.com/ai-boost/awesome-a2a
- **Microsoft OpenAI workshop** (Azure AI Agent Service, Semantic Kernel, and AutoGen / MCP, A2A): https://github.com/microsoft/OpenAIWorkshop/blob/main/SCENARIO.md
   - All kinds of RAG: https://github.com/FareedKhan-dev/all-rag-techniques
   - 
- https://github.com/NirDiamant/agents-towards-production/blob/main/tutorials/a2a/a2a_tutorial.ipynb
- https://quarkus.io/blog/quarkus-and-a2a-java-sdk/ => some explains and diagram
- 

- SAP GenAI Hub:
  - https://community.sap.com/t5/technology-blog-posts-by-sap/building-an-agentic-ai-system-with-sap-generative-ai-hub/ba-p/14078187
  - https://community.sap.com/t5/technology-blog-posts-by-sap/building-an-agentic-ai-system-with-model-context-protocol-mcp-and-sap-btp/ba-p/14090900
  - https://community.sap.com/t5/technology-blog-posts-by-sap/building-an-agentic-ai-system-with-agent2agent-a2a-and-mcp-tools-on-sap-btp/ba-p/14093412
- https://dev.to/heetvekariya/devto-ai-agent-with-a2a-and-mcp-4d43 <= Host Agent -> Devto Agent -> Demo MCP Server
  - https://github.com/HeetVekariya/devto-agent
- https://github.com/chongdashu/adk-made-simple => series of YouTube videos need to check it???

## A2A protocol

- https://github.com/google/adk-samples/tree/main/python/agents
- https://github.com/ksankaran/a2a-langgraph-mcp/tree/main
- 

## MCP acts as A2A

- https://devblogs.microsoft.com/blog/can-you-build-agent2agent-communication-on-mcp-yes
- https://github.com/victordibia/ai-agents-for-beginners/blob/main/11-mcp/code_samples/mcp-agents/

## Demo

Show all latest Gemini models: https://ai.google.dev/gemini-api/docs/models#gemini-2.5-flash

### Troubleshooting with Podman

- https://github.com/containers/podman/issues/14933#issuecomment-2314889696

```sh
podman machine ssh
sudo yum install socat
ip route # get the $ip here
socat TCP-LISTEN:8000,fork TCP:$ip:8000 # port is the port of the app you want to access from `host.containers.internal`

# for example, let's say the app runs at `5000`
socat TCP-LISTEN:5000,fork TCP:$ip:5000

http://host.containers.internal:5000 # now we can access this URL on 5000
```

### Run A2A inspector

```sh
git clone git@github.com:a2aproject/a2a-inspector.git && cd a2a-inspector
podman build -f demo/ui/Containerfile . -t a2a-ui
podman run -p 12000:12000 --network host localhost/a2a-ui:latest
```

## C#/.NET samples

- Official from .NET
  - https://github.com/a2aproject/a2a-dotnet
  - https://deepwiki.com/a2aproject/a2a-dotnet/1.1-getting-started
- A2A protocol implementation, check to see which one is best?
  - https://github.com/azixaka/a2adotnet
  - https://github.com/neuroglia-io/a2a-net
- 

## Python samples

- https://github.com/trung-tlt/weather-agent-ai (***)
   - <= might make the simple sample like this, and Chainlit at https://github.com/dapr/dapr-agents/blob/main/quickstarts/08-data-agent-mcp-chainlit/app.py
- https://github.com/hawaiian-pizza-corp/we-are-legion => `adk-sdk` combined many agents by https://github.com/k33g
- https://github.com/junfanz1/MCP-MultiServer-Interoperable-Agent2Agent-LangGraph-AI-System <= good one includes many scenarios
- https://github.com/Tsadoq/a2a-mcp-tutorial
- https://github.com/google-gemini/gemini-fullstack-langgraph-quickstart
- https://github.dev/huudatscience/Agent-to-agent-ai-trading-vietnam <= base agent <=> (market, portfolio, risk agents): streamlit, gemini
- https://github.com/openai/openai-cs-agents-demo => OpenAI Sdk


## Other projects & samples

- https://github.com/RubensZimbres/A2A_ADK_MCP => flow: Client Request → A2A Server → Judge Agent → SQL Agent → Mask Agent → Client Response
- https://github.com/tuannvm/jira-a2a => Golang, trpc-a2a-go <= (Jira agent, Jira Retrieval agent, information gathering agent). Cool one, at least the idea!!!
- https://github.com/aircodelabs/grasp <= automation flow with Playwright, looks magic!!!
- https://github.com/saigontechnology/AgentCrew <= from SaigonTech
