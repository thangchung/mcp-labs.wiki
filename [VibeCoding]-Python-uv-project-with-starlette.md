


```sh
Use `uv init` to start the simple boilerplate code using the `Starlette framework`, and update the readme file to guide the user to get started as well. You build and make sure it works well.
```

Export `.env`:

```env
GOOGLE_API_KEY=<get from Google AI Studio>
GOOGLE_GENAI_USE_VERTEXAI=FALSE
MODEL_GEMINI_PRO=gemini-2.0-flash
```

```sh
uv sync
uv venv # activate env then
uv pip install -r requirements.txt
uv run chainlit run chainlit_app.py
adk web
```

TODO 1:
- [x] Add mcp-servers (https://pypi.org/project/mcp/)
- [x] Make it work with `starlette` (https://github.com/dapr/dapr-agents/blob/main/quickstarts/07-agent-mcp-client-sse/server.py)
- [x] Call of it from Agent (https://github.com/Tsadoq/a2a-mcp-tutorial/blob/main/adk_agents_testing/mcp_tools/mcp_tool_search.py#L30)

```sh
uv run .\mcp_server\calculator_server.py --server_type sse --port 8080
uv run chainlit run .\main.py
uv run adk web
```

TODO 2:
- [ ] What about running a devcontainer in Linux and running Docker model in that VM, like https://k33g.hashnode.dev/docker-model-runner-is-available-on-linux
- 

TODO 3:
- [ ] From MCP Server call to A2A for resolving AgentCard: https://github.com/kaaquist/a2a-mcp-fun/blob/master/weather-agent/src/weather_agent/a2a_agent_mcp_tool.py#L26
- 