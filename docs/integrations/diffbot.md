---
catalog_title: Diffbot
catalog_description: Extract, search, and query web and Knowledge Graph data
catalog_icon: /integrations/assets/diffbot.png
catalog_tags: ["mcp", "search"]
---

# Diffbot MCP tool for ADK

<div class="language-support-tag">
  <span class="lst-supported">Supported in ADK</span><span class="lst-python">Python</span><span class="lst-typescript">TypeScript</span>
</div>

The [Diffbot MCP Server](https://github.com/diffbot/diffbot-mcp) connects your
ADK agent to [Diffbot](https://www.diffbot.com/), which structures knowledge
from the public web. Your agent can extract structured JSON from any page,
search an independent web index that favors primary sources, crawl sites, and
query the Diffbot Knowledge Graph of organizations, people, news, places, and
deals. Your agent can call these tools using natural language, for example
"Find recent acquisitions in the pharmaceutical industry and summarize the
three largest".

The hosted server runs at `https://mcp.diffbot.com/mcp` over streamable HTTP.
You can also run the server locally with `uvx`.

## Use cases

- **Structured page extraction**: Fetch a URL and get a compact JSON record
  for the article, product, or other page type instead of raw HTML.

- **Research with primary sources**: Search the web for a topic and get
  citation-ready content chunks, ranked to favor original sources over
  coverage of them.

- **Company and market intelligence**: Find organizations by industry,
  location, headcount, or funding, list lookalike competitors, and track
  funding rounds and acquisitions.

- **Grounding entities in text**: Recognize the organizations, people, and
  places mentioned in a document and resolve them to Knowledge Graph records.

- **Site crawling**: Crawl a site from a seed page to archive documentation or
  collect structured product data.

## Prerequisites

- For Python, install ADK with the MCP extra:
  `pip install "google-adk[mcp]"`
- For TypeScript, install ADK and the MCP SDK peer dependency:
  `npm install @google/adk @modelcontextprotocol/sdk`
- Get a free [Diffbot token](https://app.diffbot.com/get-started)
- For the local server, install
  [uv](https://docs.astral.sh/uv/getting-started/installation/)

## Use with agent

=== "Python"

    === "Local MCP Server"

        ```python
        from google.adk.agents import Agent
        from google.adk.tools.mcp_tool import McpToolset
        from google.adk.tools.mcp_tool.mcp_session_manager import StdioConnectionParams
        from mcp import StdioServerParameters

        DIFFBOT_API_TOKEN = "YOUR_DIFFBOT_TOKEN"

        root_agent = Agent(
            model="gemini-flash-latest",
            name="diffbot_agent",
            instruction="Help users research the web and the Diffbot Knowledge Graph",
            tools=[
                McpToolset(
                    connection_params=StdioConnectionParams(
                        server_params=StdioServerParameters(
                            command="uvx",
                            args=[
                                "diffbot-mcp",
                            ],
                            env={
                                "DIFFBOT_API_TOKEN": DIFFBOT_API_TOKEN,
                            }
                        ),
                        timeout=30,
                    ),
                )
            ],
        )
        ```

    === "Remote MCP Server"

        ```python
        from google.adk.agents import Agent
        from google.adk.tools.mcp_tool import McpToolset
        from google.adk.tools.mcp_tool.mcp_session_manager import StreamableHTTPConnectionParams

        DIFFBOT_TOKEN = "YOUR_DIFFBOT_TOKEN"

        root_agent = Agent(
            model="gemini-flash-latest",
            name="diffbot_agent",
            instruction="Help users research the web and the Diffbot Knowledge Graph",
            tools=[
                McpToolset(
                    connection_params=StreamableHTTPConnectionParams(
                        url="https://mcp.diffbot.com/mcp",
                        headers={
                            "Authorization": f"Bearer {DIFFBOT_TOKEN}",
                        },
                    ),
                )
            ],
        )
        ```

=== "TypeScript"

    === "Local MCP Server"

        ```typescript
        import { LlmAgent, MCPToolset } from "@google/adk";

        const DIFFBOT_API_TOKEN = "YOUR_DIFFBOT_TOKEN";

        const rootAgent = new LlmAgent({
            model: "gemini-flash-latest",
            name: "diffbot_agent",
            instruction: "Help users research the web and the Diffbot Knowledge Graph",
            tools: [
                new MCPToolset({
                    type: "StdioConnectionParams",
                    serverParams: {
                        command: "uvx",
                        args: ["diffbot-mcp"],
                        env: {
                            DIFFBOT_API_TOKEN: DIFFBOT_API_TOKEN,
                        },
                    },
                }),
            ],
        });

        export { rootAgent };
        ```

    === "Remote MCP Server"

        ```typescript
        import { LlmAgent, MCPToolset } from "@google/adk";

        const DIFFBOT_TOKEN = "YOUR_DIFFBOT_TOKEN";

        const rootAgent = new LlmAgent({
            model: "gemini-flash-latest",
            name: "diffbot_agent",
            instruction: "Help users research the web and the Diffbot Knowledge Graph",
            tools: [
                new MCPToolset({
                    type: "StreamableHTTPConnectionParams",
                    url: "https://mcp.diffbot.com/mcp",
                    transportOptions: {
                        requestInit: {
                            headers: {
                                Authorization: `Bearer ${DIFFBOT_TOKEN}`,
                            },
                        },
                    },
                }),
            ],
        });

        export { rootAgent };
        ```

## Available tools

### Web

Tool | Description
---- | -----------
`extract` | Classify a URL and return structured JSON for the page, such as an article or product, optimized for minimal token usage
`search_web` | Search Diffbot's independent web index, ranked to favor primary sources, with `num_results` and `max_tokens` controls. A `url:<URL>` query returns Diffbot's cached parsed copy of that page
`crawl` | Find the links on a seed page and extract each linked page, as a background job you can poll for status
`resolve_entities` | Recognize organizations, people, places, and other entities in text and resolve them to Knowledge Graph IDs

### Knowledge Graph

Tool | Description
---- | -----------
`search_news` | Search news and articles by mentioned entity, topic, publisher, language, date range, or sentiment
`search_organizations` | Search companies by industry, headquarters, headcount, revenue, funding, ownership, or leadership, or find lookalike companies
`search_people` | Search people with a public professional presence by title, employer, skills, education, or location
`search_places` | Search cities, regions, countries, and points of interest by name, population, containing place, or proximity
`search_deals` | Search funding rounds, investments, and acquisitions by date, size, series, investor, acquirer, or industry
`dql` | Run a raw Diffbot Query Language (DQL) query over the Knowledge Graph for any entity type or query shape
`dql_probe` | Return hit counts for several candidate DQL queries to check that a query is neither too broad nor too narrow
`dql_ontology` | Look up the entity types, fields, taxonomies, and enums used to write accurate DQL queries

## Configuration

The hosted server reads your token from the `Authorization: Bearer` header.
You can also pass it as a `token` query parameter, for example
`https://mcp.diffbot.com/mcp?token=YOUR_DIFFBOT_TOKEN`.

The local server reads your token from these sources, in order:

- `DIFFBOT_API_TOKEN`: Environment variable that holds your Diffbot token.
- `~/.diffbot/credentials`: A file containing a `DIFFBOT_API_TOKEN=<token>`
  line, shared with other Diffbot command-line tools.

!!! warning "Deprecated environment variable"

    The local server still accepts the older `DIFFBOT_TOKEN` environment
    variable, but it is deprecated and will be removed in the next version of
    the Diffbot MCP server. Use `DIFFBOT_API_TOKEN` instead.

## Additional resources

- [Diffbot MCP Server Documentation](https://www.diffbot.com/docs/interfaces/mcp-server)
- [Diffbot MCP Server Repository](https://github.com/diffbot/diffbot-mcp)
- [Diffbot MCP Server on PyPI](https://pypi.org/project/diffbot-mcp/)
- [Diffbot Documentation](https://www.diffbot.com/docs/)
