<img src="assets/logo.png" width="72" height="72" alt="TastyEscort">

# TastyEscort MCP server

Remote [MCP](https://modelcontextprotocol.io) server for [TastyEscort](https://www.tastyescort.com/en/), a directory of verified adult escorts in Germany. AI assistants can search the directory by city, weekday, language, age and rate and get live data with a link to every profile.

[![TastyEscort MCP connector](https://glama.ai/mcp/connectors/com.tastyescort/escort-search/badges/score.svg)](https://glama.ai/mcp/connectors/com.tastyescort/escort-search)

| | |
| --- | --- |
| Endpoint | `https://www.tastyescort.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | none |
| Access | read-only |
| MCP Registry | `com.tastyescort/escort-search` |

The server is hosted, there is nothing to install. This repository holds the documentation, the registry entry and an agent skill.

## Tools

| Tool | What it does |
| --- | --- |
| `search_escorts` | Searches profiles. All filters are optional and can be combined. |
| `get_escort` | Returns the current data of one profile by its slug. |
| `list_cities` | Lists all cities with coordinates and number of profiles. |

### Filters of `search_escorts`

| Filter | Values |
| --- | --- |
| `city` | slug or name, e.g. `berlin`, `muenchen`, `Munich` |
| `lat`, `lon`, `radius_km` | radius search, 25 km by default, 300 km at most |
| `day` | `mo`, `di`, `mi`, `do`, `fr`, `sa`, `so` (Monday to Sunday) |
| `lang` | `de`, `en`, `fr`, `es`, `it`, `pl`, `ru` |
| `min_age`, `max_age` | 18 or older |
| `max_rate` | highest rate for 2 hours in EUR |
| `audience` | `men`, `women`, `couples` |
| `service` | `companionship`, `gfe`, `erotic_massage`, `duo` |
| `incall`, `outcall` | `true` |
| `q` | free text, German or English |
| `include_away` | `true` also returns profiles that are currently away |
| `limit`, `page` | 20 results per page by default, 50 at most |

Results include age, city, languages, weekdays, rates for 2 hours, 4 hours and overnight, and the profile page in German (`url`) and English (`urlEn`).

## Setup

### ChatGPT

Custom MCP servers are available on the web for Business, Enterprise and Edu workspaces.

1. Open [chatgpt.com/plugins](https://chatgpt.com/plugins), press the plus button and choose **Add custom MCP server**.
2. Enter the name `TastyEscort` and the URL `https://www.tastyescort.com/mcp`, without authentication.
3. In a new chat, type `@` and select TastyEscort.

### Codex

In `~/.codex/config.toml`:

```toml
[mcp_servers.tastyescort]
url = "https://www.tastyescort.com/mcp"
```

### Gemini CLI

In `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "tastyescort": {
      "httpUrl": "https://www.tastyescort.com/mcp"
    }
  }
}
```

### VS Code

Run **MCP: Add Server** from the Command Palette, choose **HTTP** and enter `https://www.tastyescort.com/mcp`.

### Other clients

Most clients take a configuration like this:

```json
{
  "mcpServers": {
    "tastyescort": {
      "type": "http",
      "url": "https://www.tastyescort.com/mcp"
    }
  }
}
```

## Example

"Who is available in Berlin on Friday and speaks English?" becomes:

```json
{
  "name": "search_escorts",
  "arguments": { "city": "berlin", "day": "fr", "lang": "en" }
}
```

## Agent skill

The skill explains the search to agents that work without MCP. It uses the public REST API.

```sh
npx skills add tastyescort/tastyescort-mcp
```

## REST API

The same data is available over HTTP, without a key and with up to 1200 requests per minute per IP address:

```sh
curl "https://www.tastyescort.com/api/v1/escorts?city=berlin&day=fr&lang=en"
```

- [OpenAPI description](https://www.tastyescort.com/openapi.json)
- [A2A agent card](https://www.tastyescort.com/.well-known/agent-card.json)
- [llms.txt](https://www.tastyescort.com/llms.txt)

## About the data

- All listed persons are adult women, and every profile is verified by TastyEscort.
- TastyEscort is a directory. It does not arrange meetings or take bookings; contact is direct, through the website given in the profile.
- Searching needs no account. See the [privacy policy](https://www.tastyescort.com/en/privacy/).

More about searching with AI: [tastyescort.com/en/ai-escort-search](https://www.tastyescort.com/en/ai-escort-search/)

## License

[MIT](LICENSE) for the documentation and the skill. Name and logo are not covered.
