## mcp-remote

Almost all MCP client desktops (such as Claude Desktop) do not support SSE; therefore, `mcp-remote` acts like a reverse proxy should be a solution.

https://www.npmjs.com/package/mcp-remote

## mcpo

Link: https://github.com/open-webui/mcpo

```sh
uvx mcpo --port 8000 -- uvx mcp-server-time --local-timezone=America/New_York

Installed 29 packages in 2.90s
Starting MCP OpenAPI Proxy on 0.0.0.0:8000 with command: uvx mcp-server-time --local-timezone=America/New_York
INFO:     Started server process [38332]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

Then, open up the browser: localhost:8000/docs