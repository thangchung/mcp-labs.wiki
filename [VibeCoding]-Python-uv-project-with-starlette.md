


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
- Add mcp-servers (https://pypi.org/project/mcp/)
- Make it work with `starlette` (https://github.com/dapr/dapr-agents/blob/main/quickstarts/07-agent-mcp-client-sse/server.py)
- Call of it from Agent (https://github.com/dapr/dapr-agents/blob/main/quickstarts/07-agent-mcp-client-sse/server.py)
- 

TODO 2:
- what about run devcontainer in Linux and run docker model in that VM like https://k33g.hashnode.dev/docker-model-runner-is-available-on-linux
- 