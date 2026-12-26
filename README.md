# ElevenLabs local MCP connector

This repository publishes an OAuth Client ID Metadata Document (CIMD) for
`mcp-remote`, a third-party local connector to the hosted ElevenLabs MCP server.
It is a workaround, not a modification to Copilot's native OAuth implementation.

GitHub Pages serves `client-metadata.json` over HTTPS. The document declares only
`http://localhost:15847/oauth/callback` and contains no credentials.
OAuth tokens remain in the local `mcp-remote` credential store.

## Sign in before starting Copilot's MCP client

With Node.js and npm installed, run:

```sh
npx --yes --package mcp-remote@0.19.1 mcp-remote-client \
  https://api.elevenlabs.io/v1/mcp 15847 \
  --host localhost --transport http-only \
  --client-metadata-url https://garfiaslopez.github.io/elevenlabs-mcp-client/client-metadata.json \
  --auth-timeout 600
```

Approve the requested permissions in the browser. This command lists tools and
resources; it does not invoke generation tools. Do not start another connector
on port 15847 while authorization is in progress.

Once connected, configure Copilot to run `npx` with these arguments:

```json
[
  "-y",
  "mcp-remote@0.19.1",
  "https://api.elevenlabs.io/v1/mcp",
  "15847",
  "--host",
  "localhost",
  "--transport",
  "http-only",
  "--client-metadata-url",
  "https://garfiaslopez.github.io/elevenlabs-mcp-client/client-metadata.json"
]
```

Use the same server URL, callback host, port, metadata URL, and local credential
store for the sign-in command and the Copilot connector. Reload the MCP server
after sign-in. Review requested permissions; generations can spend workspace
credits.
