# mcp-web-tools

Give your local or hosted assistant a **search → read → cite** workflow over MCP.
Search the web, read selected pages as Markdown, and look up files, issues,
and pull requests on GitHub. The reader limits how much text each page adds
to the model's context.

> **Self-host the entire search-and-read workflow.** Run SearXNG for search and
> Firecrawl for Markdown extraction on your own infrastructure, without relying
> on a hosted search or scraping API. Your services still contact search engines
> and target websites. [Self-hosting guide](docs/self-hosting.md)

## Install

You need **Node.js ≥22.13.0**, npm, and a client that can launch local MCP servers
over stdio. The default uses Firecrawl Cloud for search and reading without an
API key or Docker, subject to [daily per-IP request and credit limits](https://docs.firecrawl.dev/rate-limits#keyless-no-api-key).

**Use version 0.9.0 or later for the keyless quickstart.** If `npm view mcp-web-tools version`
still shows `0.7.1`, [build from this checkout](docs/clients.md#run-this-checkout).
That npm release points search at a retired public instance and reading at Firecrawl v1.

Add this entry to an `mcpServers` config, such as LM Studio's `mcp.json`:

```json
{
  "mcpServers": {
    "mcp-web-tools": {
      "command": "npx",
      "args": ["-y", "mcp-web-tools"]
    }
  }
}
```

After 0.9.0 is available on npm, you can also
[add it to LM Studio](https://lmstudio.ai/install-mcp?name=mcp-web-tools&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsIm1jcC13ZWItdG9vbHNAMC45LjAiXX0%3D)
or use the [OpenCode CLI quickstart](docs/clients.md#opencode-cli-quickstart).
See [client setup](docs/clients.md) for other clients. Once connected, try:

> Use `web_search` to find the official MCP specification for tools. Use
> `web_read` on one result, tell me what `tools/list` does, and cite the source URL.

### Focused reads with one Tavily key

If your model has a small context window, use Tavily and pass `query` to `web_read`
to return relevant passages. Set `WEBTOOLS_SEARCH_PROVIDER=tavily` and
`TAVILY_API_KEY` in your client's [server environment](docs/clients.md). Search
and reading share the same key and allowance. Tavily documents
[1,000 free credits per month](https://docs.tavily.com/documentation/api-credits)
with no credit card required. Basic search costs one credit; basic extraction
costs one credit per five successful URL extractions.

## How it works

1. Call `web_search` with a focused query and a small `maxResults`.
2. Choose useful sources, then call `web_read` with their URLs. With Tavily,
   pass `query` to retrieve relevant passages at the same credit cost.
3. Ask the assistant to cite those URLs and distinguish evidence from inference.

By default, `web_read` returns up to 20,000 characters of page content per URL
and adds a notice when it truncates a page. See the [tool reference](docs/tools.md)
for the `query` option and how to change the limit.

## Live example

On 2026-12-15, an MCP client ran the packed 0.9.0 build with no provider
settings. This request returned three sources:

```json
{
  "name": "web_search",
  "arguments": {
    "query": "site:modelcontextprotocol.io MCP tools specification tools/list",
    "maxResults": 3
  }
}
```

The first result was the [MCP tools specification](https://modelcontextprotocol.io/specification/2026-07-28/server/tools).
`web_read` retrieved the Markdown explaining that servers advertising the
`tools` capability must respond to `tools/list` requests. The tool also reported
that it returned 19,806 of 225,069 page characters. This verifies the tool calls
directly over MCP; model behavior varies by client and model.

## Customizing backends

<a id="provider-combinations"></a>
<a id="provider-limitations"></a>
<a id="use-tavily-instead-single-key-both-tools"></a>
<a id="firecrawl-options"></a>

| Setup | Search / reading | What to expect |
| --- | --- | --- |
| Default, no environment settings | Keyless Firecrawl Cloud / Firecrawl Cloud | Daily per-IP request and credit caps |
| Hosted with focused reads | Tavily / Tavily | One key; recurring free allowance shared across operations |
| Optional self-hosted setup | Your SearXNG / your compatible Firecrawl v2 | Operate infrastructure; outbound search and scraping traffic still required |

Set `SEARXNG_URL` to keep using a SearXNG instance with JSON enabled. A configured
Firecrawl key is used for both operations when Firecrawl supplies both. Provider
failures are returned to the client; the server does not switch providers.

<a id="environment-variables"></a>
<a id="use-a-different-searxng-instance"></a>

[Configuration and provider combinations](docs/configuration.md) ·
[Provider capability differences](docs/tools.md#provider-limitations)

<a id="self-hosting-searxng-optional"></a>
<a id="full-self-host-optional"></a>
<a id="searxng-search-default"></a>

[Self-hosting guide](docs/self-hosting.md): SearXNG needs JSON enabled; Firecrawl
must support `/v2/scrape`. The guide links the official `v2.11.162` deployment example.

## Tools

<a id="web_search"></a>
<a id="web_read"></a>
<a id="credit_balance"></a>
<a id="github-tools"></a>
<a id="github_get_repo_structure"></a>
<a id="github_read_file"></a>
<a id="github_search_repo"></a>

| Tool | Purpose |
| --- | --- |
| [`web_search`](docs/tools.md#web_search) | Titles, URLs, snippets, and an optional Tavily-generated answer |
| [`web_read`](docs/tools.md#web_read) | Read 1–20 URLs; preserve successes and report per-URL failures |
| [`credit_balance`](docs/tools.md#credit_balance) | Tavily account-plan allowance when Tavily is the search provider |
| [`github_get_repo_structure`](docs/tools.md#github_get_repo_structure) | List one repository directory |
| [`github_read_file`](docs/tools.md#github_read_file) | Read a text file up to 512 KiB |
| [`github_search_repo`](docs/tools.md#github_search_repo) | Search code, issues, and PRs; code search requires a GitHub token |

Setting `WEBTOOLS_EXTRACT_PROVIDER=none` removes `web_read` from the tool list.
The other five remain registered.

## Security note

This is a **trusted-client stdio server**. Queries and URLs reach the selected
providers; GitHub content reaches the client/model, including private content
when your token permits it. URL validation is not SSRF protection. Debug logs
include search queries. See [security and data flows](SECURITY.md).

## Guides

The npm package includes the executable, README, and the guides linked below.

- [Client setup](docs/clients.md)
- [Configuration](docs/configuration.md) and [tool contracts](docs/tools.md)
- [Self-hosting](docs/self-hosting.md) and [troubleshooting](docs/troubleshooting.md)
- [Contributing and checks](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

## License

[MIT](LICENSE)
