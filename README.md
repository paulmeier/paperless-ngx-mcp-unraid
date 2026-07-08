# paperless-ngx-mcp-unraid

<p align="center">
  <img src="icons/paperless-ngx-mcp.png" alt="Paperless-NGX MCP" width="200" />
</p>

[![Lint](https://github.com/paulmeier/paperless-ngx-mcp-unraid/actions/workflows/lint.yml/badge.svg)](https://github.com/paulmeier/paperless-ngx-mcp-unraid/actions/workflows/lint.yml)
[![Release Please](https://github.com/paulmeier/paperless-ngx-mcp-unraid/actions/workflows/release-please.yml/badge.svg)](https://github.com/paulmeier/paperless-ngx-mcp-unraid/actions/workflows/release-please.yml)
[![Release](https://img.shields.io/github/v/release/paulmeier/paperless-ngx-mcp-unraid)](https://github.com/paulmeier/paperless-ngx-mcp-unraid/releases)

Unraid Community Applications template for the **Paperless-NGX MCP server** — a [Model Context Protocol](https://modelcontextprotocol.io) server that connects AI assistants and other MCP clients (such as Claude) to your [Paperless-NGX](https://docs.paperless-ngx.com/) document archive, so they can search documents, read content and metadata, and manage tags, correspondents, and document types through scoped tools.

It installs the prebuilt container image from [**paperless-ngx-mcp-container**](https://github.com/paulmeier/paperless-ngx-mcp-container), which packages the upstream [**paperless-ngx-mcp**](https://github.com/cubinet-code/paperless-ngx-mcp) project.

## Template

- **Container image**: `ghcr.io/paulmeier/paperless-ngx-mcp-container:latest` (multi-arch: amd64, arm64)
- **Image repo**: https://github.com/paulmeier/paperless-ngx-mcp-container
- **Upstream server**: https://github.com/cubinet-code/paperless-ngx-mcp

The container runs in **streamable HTTP transport mode on port 3000** and serves the MCP endpoint at **`POST /mcp`**. This is a **headless server — there is no web UI**.

## Requirements

> [!IMPORTANT]
> You need a **reachable Paperless-NGX instance** and a **Paperless-NGX API token**. The MCP server is a client of your Paperless-NGX — it does not bundle one. Create the token *before* starting the container. See [Set up an API token](#1-set-up-a-paperless-ngx-api-token) below.

## Installation

### 1. Set up a Paperless-NGX API token

1. In Paperless-NGX, open **Settings** and go to the **user menu → API Token** (or **My Profile**, depending on version).
2. **Create or copy** the token. The token inherits the permissions of the Paperless user that owns it.
3. For least privilege, generate the token from a Paperless user scoped to only what you want the MCP server to be able to do.

### 2. Install the template

#### Via Community Applications (recommended)

Search for **Paperless-NGX-MCP** in the Unraid **Apps** tab.

To add this repository as a template source manually:

1. In Unraid, open the **Apps** tab and go to **Settings**.
2. Under **Template Repositories**, add:
   ```
   https://github.com/paulmeier/paperless-ngx-mcp-unraid
   ```
3. Click **Check for Updates**, then search for **Paperless-NGX-MCP**.

#### Manual installation

1. In Unraid, go to **Docker** → **Add Container**.
2. Click **Load template from URL** and paste:
   ```
   https://raw.githubusercontent.com/paulmeier/paperless-ngx-mcp-unraid/main/templates/paperless-ngx-mcp.xml
   ```
3. Click **Load**.

### 3. Configure and start

Fill in the two required fields, then **Apply**:

| Field | What to enter |
| ----- | ------------- |
| **Paperless URL** | Full base URL of your Paperless-NGX, e.g. `http://192.168.1.10:8000`. See the note below about `localhost`. |
| **Paperless API Token** | The token from step 1. Stored masked. |

> [!WARNING]
> **Do not use `localhost` or `127.0.0.1` in the Paperless URL.** Inside the container those point back at the MCP server itself, not your Paperless-NGX. If Paperless-NGX is another Docker container on the same Unraid host, use the **Unraid host LAN IP** with Paperless's published port (e.g. `http://192.168.1.10:8000`), or put both containers on the same **custom Docker network** and use the **Paperless container name** as the host.

## Connecting an MCP client

The server speaks the **streamable HTTP** transport on port 3000. Point your MCP client at:

```
http://<UNRAID-IP>:3000/mcp
```

There is no browsable interface, so the container has **no WebUI button** — to confirm it is up, watch the container log or connect a client.

**Claude Code:**

```bash
claude mcp add --transport http paperless http://192.168.1.10:3000/mcp
```

**Generic `mcpServers` config:**

```json
{
  "mcpServers": {
    "paperless": {
      "type": "http",
      "url": "http://192.168.1.10:3000/mcp"
    }
  }
}
```

### stdio transport

The image also supports a **stdio** transport for clients that spawn the server per-session (e.g. Claude Desktop). That mode is not useful for a long-running Unraid container — it publishes no port — so this template runs the HTTP transport. If you want stdio, run the image directly with `MCP_TRANSPORT=stdio`; see the [container repo README](https://github.com/paulmeier/paperless-ngx-mcp-container#stdio-transport).

## Configuration

Settings are passed as environment variables. The template exposes the common ones; add the rest with **Add another Path, Port, Variable, Label or Device** in the Docker editor.

| Variable | Purpose |
| -------- | ------- |
| `PAPERLESS_URL` | Base URL of your Paperless-NGX instance (**required**). |
| `PAPERLESS_API_KEY` | Paperless-NGX API token for auth (**required**). Stored masked. |
| `PAPERLESS_PUBLIC_URL` | Public-facing URL used when building shareable document links. Defaults to `PAPERLESS_URL`. |
| `MCP_TRANSPORT` | `http` (default, used by this template) or `stdio`. |
| `MCP_HTTP_PORT` | Port the HTTP transport binds inside the container (default `3000`). Change the **host** side of the port mapping instead if 3000 is taken. |
| `TZ` | Container timezone for log timestamps. |

See the [paperless-ngx-mcp documentation](https://github.com/cubinet-code/paperless-ngx-mcp) for the full server details.

> [!CAUTION]
> The MCP server can do anything the API token allows. **Give the token an owning Paperless user scoped to least privilege**, and because the MCP endpoint has no authentication of its own, keep it on your LAN or behind Tailscale rather than exposing it directly to the internet.

## Tailscale

This template supports Unraid's built-in (Unraid 7+) Tailscale Docker integration, so the Paperless-NGX MCP container can join your tailnet as its own device — reach it privately from anywhere (e.g. Claude Desktop on a laptop) with no port forwarding.

**Enable it:**

1. Open the **Paperless-NGX-MCP** container in **Docker** and switch to **Advanced View**.
2. Toggle **Use Tailscale** on, set a unique **Tailscale hostname**, and configure any extras as needed.
3. **Apply**.
4. Open the container log and click the **authentication link** to approve the container on your tailnet.

**How it persists:** the MCP server is stateless, so this template maps a small **Appdata** volume for the sole purpose of holding Tailscale state, and declares:

```xml
<TailscaleStateDir>/appdata/.tailscale_state</TailscaleStateDir>
```

Because that path is inside a mapped persistent volume, Tailscale's machine key and node identity survive container recreation and image updates — and you avoid the common Unraid error:

```
ERROR: Couldn't detect persistent Docker directory for .tailscale_state!
```

The upstream image already ships `ca-certificates`, which the Unraid Tailscale hook needs to download the Tailscale binary — so the injection works without any changes to the image.

> [!TIP]
> Once on your tailnet, point your MCP client at the Tailscale hostname instead of the LAN IP, e.g. `http://paperless-mcp.<your-tailnet>.ts.net:3000/mcp`.

## How this repo is built

- **`templates/paperless-ngx-mcp.xml`** — the Community Applications template.
- **`scripts/validate_unraid_ca_templates.py`** — heuristic CA-policy validator. It checks for shell-injection characters, HTML in `Overview`/`Description`, affiliate links, and that `<TailscaleStateDir>` is declared inside a mapped volume. Run locally with `python3 scripts/validate_unraid_ca_templates.py`.
- **`.github/workflows/lint.yml`** — runs the validator on every push and PR.
- **`.github/workflows/release-please.yml`** — opens a release PR on conventional-commit `feat:`/`fix:` and cuts a tagged GitHub Release when merged.

The Docker image itself is built, scanned, and published from the separate [paperless-ngx-mcp-container](https://github.com/paulmeier/paperless-ngx-mcp-container) repo, which auto-rebuilds on every upstream release. This repo ships only the Unraid template.

## Support

Open an issue: https://github.com/paulmeier/paperless-ngx-mcp-unraid/issues

This project is not affiliated with the Paperless-NGX project.
