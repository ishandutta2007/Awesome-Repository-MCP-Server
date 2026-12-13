# Awesome-Repository-MCP-Server

# Top Repository MCP Server Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Model Context Protocol Servers for GitHub, GitLab, Git Repos, Issues, PRs & Code Navigation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Repository MCP Servers**. These servers let AI assistants read repositories, manage issues and pull requests, search code, and automate developer workflows through the Model Context Protocol (MCP).

**Examples** include gitmcp.io, GitHub MCP Server, GitLab MCP Server, Smithery, Composio, Glama, mcp.so, PulseMCP, Pipedream MCP, and Zapier MCP.

**Open-source emphasis**: Repository MCP is one of the strongest open areas in the protocol ecosystem. **GitHub's official MCP server**, **reference Git servers**, **GitLab community servers**, **GitMCP-style remote servers**, and **FastMCP** give agents first-class access to source control. This section is heavily expanded.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier Limit | Company Size (Valuation/Revenue) |
|---------|-------------|------------------------|-----------------|----------------------------------|
| [Zapier MCP](https://zapier.com/mcp) | Integration platform exposing 7,000+ connectors (including GitHub/GitLab) as MCP tools for AI agents. | Free plan available; Professional: $19.99/mo (billed annually) for 2,000 tasks/mo | Free: 100 tasks/mo, 5 Zaps, 2-step Zaps, no premium apps | ~$5B valuation (2021), ~$140M ARR (2023) |
| [Pipedream MCP](https://pipedream.com/mcp) | Integration platform with 2,000+ connectors as MCP tools; code-level control with TypeScript/Python. | Free plan; Team: $29/user/mo (billed annually) for 10,000 credits/mo | Free: 1,000 credits/mo, 10 workflows, 30-day execution history | ~$200M valuation (2021), ~$15M ARR (2023) |
| [Composio](https://composio.dev) | 2,000+ apps via MCP; managed auth, tool orchestration, enterprise features (SSO, firewall, SCIM). | Free for up to 3 members; Standard: $18/seat/mo (billed annually) | Free: Up to 3 team members, 1M credits/mo, 100 tool calls/day | ~$100M valuation (2024), ~$5M ARR (2024) |
| [GitHub MCP Server (hosted)](https://github.com/github/github-mcp-server) | Official and third-party hosted MCP endpoints for GitHub—repos, issues, PRs, Actions, code context via remote MCP/OAuth. | Included with GitHub plans; Free: GitHub Free; Team: $4/user/mo; Enterprise: $21/user/mo | GitHub Free: Unlimited public repos, 500MB Packages storage, 2,000 Actions min/mo | $7.5B acquisition by Microsoft (2018), GitHub ~$1B+ ARR |
| [GitLab MCP](https://docs.gitlab.com/ee/user/mcp/) | Platform-native or hosted MCP access to GitLab projects, merge requests, issues, and pipelines. | Included with GitLab tiers; Free: GitLab Free; Premium: $29/user/mo; Ultimate: $99/user/mo | GitLab Free: Unlimited public/private repos, 5GB storage, 400 CI/CD min/mo | GitLab ~$500M ARR (2023), $2.75B IPO valuation (2021) |
| [Smithery](https://smithery.ai) | MCP directory and managed tool registry (now part of Arcade); discover, host, and connect repository MCP servers. | Free tier available; Pro: pricing not publicly listed (contact sales) | Free: Unlimited server discovery, basic hosting for personal use | Acquired by Arcade (2024); Arcade ~$50M Series A (2024) |
| [Glama](https://glama.ai) | MCP server registry with 143,000+ servers; inspector, gateway, and scoring for GitHub/GitLab MCP servers. | Free tier; Pro: $20/mo; Team: $50/mo (billed annually) | Free: Unlimited registry access, basic inspection, 100 API calls/day | Bootstrapped, ~$2M ARR (2024 estimate) |
| [mcp.so](https://mcp.so) | Community MCP server directory with 21,000+ servers; remote endpoints and setup guides for Claude, Cursor. | Free (community-supported); no paid tiers publicly listed | Free: Unlimited access to directory, server submissions | Community project, no public funding data |
| [gitmcp.io](https://gitmcp.io) | Remote MCP servers exposing any public/authorized GitHub project as tools—reduces hallucinations by grounding agents in live repo content. | Free for public repos; Private repo access: pricing not publicly listed | Free: Unlimited public repository access via MCP | Early-stage, no public funding/valuation data |

## Open-Source GitHub Projects

### Official & Reference Repository Servers

- **[GitHub MCP Server (official)](https://github.com/github/github-mcp-server)**  
  GitHub's official open-source MCP server—repositories, issues, pull requests, Actions, security alerts, and more; local binary/Docker or remote endpoint (MIT).

- **[Model Context Protocol Reference Servers](https://github.com/modelcontextprotocol/servers)**  
  Official MCP reference implementations—includes the **Git** server for reading/searching/manipulating local Git repositories, plus historical GitHub/GitLab references and the broader protocol examples.

- **[mcp-server-git](https://github.com/modelcontextprotocol/servers/tree/main/src/git)**  
  Reference MCP server for Git—tools to read, search, and manipulate Git repositories programmatically for LLMs.

### GitHub-Focused Community Servers

- **[GitMCP / git-mcp style remote servers](https://github.com/search?q=gitmcp+OR+git-mcp+mcp+server)**  
  Open remote MCP servers that expose any public (or authorized) GitHub project as tools—aimed at reducing code hallucinations by grounding agents in live repo content.

- **[Community GitHub MCP servers](https://github.com/search?q=github+mcp+server)**  
  Production-oriented community implementations—LLM-friendly tools, rate-limit awareness, pruned responses, issues/PR/file operations (various languages and licenses).

### GitLab-Focused Servers

- **[zereight/gitlab-mcp and community GitLab MCP servers](https://github.com/search?q=gitlab+mcp+server)**  
  Open GitLab MCP servers—projects, merge requests, issues, pipelines, and CI/CD control for GitLab.com and self-hosted instances.

- **[mcp-gitlab and Go/TypeScript GitLab MCP implementations](https://github.com/search?q=mcp-gitlab)**  
  Feature-rich open servers with dozens of tools, read-only modes, and support for self-managed GitLab.

### Frameworks for Building Repository MCP Servers

- **[FastMCP (Python)](https://github.com/PrefectHQ/fastmcp)**  
  Leading open Python framework for building MCP servers and clients—decorate functions as tools, generate schemas, and ship custom repo connectors quickly (Apache-2.0).

- **[FastMCP (TypeScript) and other SDK-based builders](https://github.com/punkpeye/fastmcp)**  
  High-level TypeScript tooling for MCP servers—useful for custom GitHub/GitLab/Bitbucket bridges.

- **[MCP Inspector / debugging tools](https://github.com/modelcontextprotocol)**  
  Open tooling to inspect, test, and debug MCP servers during development of repository connectors.

### Aggregators & Discovery (Open Lists)

- **[awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)**  
  Widely used curated list of MCP servers—including Git, GitHub, GitLab, and related developer tools.

- **[Other community awesome-MCP collections](https://github.com/search?q=awesome+mcp+servers)**  
  Additional ranked and categorized indexes of repository and code-related MCP servers.

### Additional Strong Open-Source Options

- **Best starting point for GitHub**: official **github/github-mcp-server** (local or hosted).
- **Local Git repos (no cloud API)**: reference **Git** server from modelcontextprotocol/servers.
- **GitLab self-hosted or .com**: community GitLab MCP servers (zereight and others).
- **Any public repo as context**: GitMCP-style remote servers.
- **Custom org tooling**: FastMCP + GitHub/GitLab REST or GraphQL APIs.
- Commercial registries (Smithery, Composio, Glama, etc.) still lead for one-click discovery, auth proxies, and multi-tool catalogs.

**Frameworks for building custom systems**:  
**github-mcp-server** or a GitLab community server for platform APIs; **mcp-server-git** for local clones; **FastMCP** to wrap internal Git forges or monorepo tooling; combine with filesystem MCP for working-tree access.  
Fully open repository MCP stacks are production-ready for agents that need grounded code and issue context.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS/hosted or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Repository MCP servers often require personal access tokens or OAuth with broad scopes—use least-privilege tokens, prefer read-only modes when possible, and never expose write-capable servers to untrusted prompts. Self-hosted servers must be network-isolated and audited.
- Open-source servers give full control over tools and data paths. Hosted MCP hubs shift auth, rate limits, and uptime to the provider. Neither replaces secure secret management or review of agent-initiated writes (PRs, issues, pushes).

---

**Made for AI engineers, developer-tool builders, and teams wiring agents into real source control.**  
Let's expand open repository MCP servers while recognizing the convenience of official hosted endpoints and commercial MCP registries.