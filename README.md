# Awesome-Repository-MCP-Server

# Top Repository MCP Server Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Model Context Protocol Servers for GitHub, GitLab, Git Repos, Issues, PRs & Code Navigation*  
**Last updated: December 2026**

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Repository-MCP-Server/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Repository-MCP-Server?style=flat-square&logo=github" alt="Stars" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Repository-MCP-Server/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Repository-MCP-Server?style=flat-square&logo=github" alt="Forks" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Repository-MCP-Server/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Repository-MCP-Server?style=flat-square" alt="License" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Repository-MCP-Server/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Repository-MCP-Server?style=flat-square" alt="Issues" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Repository-MCP-Server/pulls"><img src="https://img.shields.io/github/issues-pr/ishandutta2007/Awesome-Repository-MCP-Server?style=flat-square" alt="Pull Requests" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

![Awesome Repository MCP Server Banner](assets/banner.svg)

This repository tracks notable **SaaS platforms** and **open-source projects** for **Repository MCP Servers**. These servers let AI assistants read repositories, manage issues and pull requests, search code, and automate developer workflows through the Model Context Protocol (MCP).

**Examples** include gitmcp.io, GitHub MCP Server, GitLab MCP Server, Smithery, Composio, Glama, mcp.so, PulseMCP, Pipedream MCP, and Zapier MCP.

**Open-source emphasis**: Repository MCP is one of the strongest open areas in the protocol ecosystem. **GitHub's official MCP server**, **reference Git servers**, **GitLab community servers**, **GitMCP-style remote servers**, and **FastMCP** give agents first-class access to source control. This section is heavily expanded.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Support](#support)
- [Disclaimer](#disclaimer)
- [Star History](#star-history)

## Sector Overview & Market Dynamics

The **Repository MCP Server** sector sits at the intersection of **AI agent tooling** (~$50B+ TAM by 2030) and **developer infrastructure** (~$100B+ DevOps market). As LLMs become default coding assistants, grounding them in live source control via MCP is emerging as critical infrastructure. The market is **moderately fragmented** — no single winner-take-all dynamic yet. GitHub/GitLab's native integrations anchor the enterprise tier, while open registries (Glama, mcp.so, Smithery) and integration platforms (Zapier, Pipedream, Composio) compete on breadth, ease of adoption, and auth management. Open-source reference implementations (GitHub, MCP spec, FastMCP) set interoperability standards, preventing lock-in. Expect consolidation around 2–3 major registries and 1–2 dominant self-hosted frameworks within 2–3 years.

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

> 📊 **Sorted by GitHub stars (descending)** — Each entry includes a live star badge linking to the stargazers page.

### Official & Reference Repository Servers

- **[Model Context Protocol Reference Servers](https://github.com/modelcontextprotocol/servers)**  ![Stars](https://img.shields.io/github/stars/modelcontextprotocol/servers?style=social&color=white)  
  Official MCP reference implementations—includes the **Git** server for reading/searching/manipulating local Git repositories, plus historical GitHub/GitLab references and the broader protocol examples. (⭐ 92,798)

- **[awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)**  ![Stars](https://img.shields.io/github/stars/punkpeye/awesome-mcp-servers?style=social&color=white)  
  Widely used curated list of MCP servers—including Git, GitHub, GitLab, and related developer tools. (⭐ 99,115)

- **[GitHub MCP Server (official)](https://github.com/github/github-mcp-server)**  ![Stars](https://img.shields.io/github/stars/github/github-mcp-server?style=social&color=white)  
  GitHub's official open-source MCP server—repositories, issues, pull requests, Actions, security alerts, and more; local binary/Docker or remote endpoint (MIT). (⭐ 35,233)

- **[mcp-server-git](https://github.com/modelcontextprotocol/servers/tree/main/src/git)**  ![Stars](https://img.shields.io/github/stars/modelcontextprotocol/servers?style=social&color=white)  
  Reference MCP server for Git—tools to read, search, and manipulate Git repositories programmatically for LLMs. (Part of modelcontextprotocol/servers ⭐ 92,798)

- **[MCP Inspector / debugging tools](https://github.com/modelcontextprotocol)**  ![Stars](https://img.shields.io/github/stars/modelcontextprotocol?style=social&color=white)  
  Open tooling to inspect, test, and debug MCP servers during development of repository connectors.

### Frameworks for Building Repository MCP Servers

- **[FastMCP (Python)](https://github.com/PrefectHQ/fastmcp)**  ![Stars](https://img.shields.io/github/stars/PrefectHQ/fastmcp?style=social&color=white)  
  Leading open Python framework for building MCP servers and clients—decorate functions as tools, generate schemas, and ship custom repo connectors quickly (Apache-2.0). (⭐ 28,964)

- **[Model Context Protocol Python SDK](https://github.com/modelcontextprotocol/python-sdk)**  ![Stars](https://img.shields.io/github/stars/modelcontextprotocol/python-sdk?style=social&color=white)  
  Official Python SDK for building MCP servers and clients—core primitives, transports, and utilities. (⭐ 25,139)

- **[Model Context Protocol TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk)**  ![Stars](https://img.shields.io/github/stars/modelcontextprotocol/typescript-sdk?style=social&color=white)  
  Official TypeScript SDK for building MCP servers and clients—type-safe, modern API. (⭐ 13,906)

- **[FastMCP (TypeScript) and other SDK-based builders](https://github.com/punkpeye/fastmcp)**  ![Stars](https://img.shields.io/github/stars/punkpeye/fastmcp?style=social&color=white)  
  High-level TypeScript tooling for MCP servers—useful for custom GitHub/GitLab/Bitbucket bridges. (⭐ 3,293)

- **[mcp-agent](https://github.com/lastmile-ai/mcp-agent)**  ![Stars](https://img.shields.io/github/stars/lastmile-ai/mcp-agent?style=social&color=white)  
  Framework for building composable MCP agents with workflows, evals, and multi-agent orchestration. (⭐ 8,605)

- **[mcp-go](https://github.com/mark3labs/mcp-go)**  ![Stars](https://img.shields.io/github/stars/mark3labs/mcp-go?style=social&color=white)  
  Go implementation of MCP protocol—servers, clients, and utilities for building GitHub/GitLab MCP integrations. (⭐ 9,290)

### GitHub-Focused Community Servers

- **[zereight/gitlab-mcp](https://github.com/zereight/gitlab-mcp)**  ![Stars](https://img.shields.io/github/stars/zereight/gitlab-mcp?style=social&color=white)  
  Open GitLab MCP servers—projects, merge requests, issues, pipelines, and CI/CD control for GitLab.com and self-hosted instances. (⭐ 2,151)

- **[GitMCP / git-mcp style remote servers](https://github.com/search?q=gitmcp+OR+git-mcp+mcp+server)**  ![Stars](https://img.shields.io/github/stars/search?q=gitmcp+OR+git-mcp+mcp+server?style=social&color=white)  
  Open remote MCP servers that expose any public (or authorized) GitHub project as tools—aimed at reducing code hallucinations by grounding agents in live repo content.

- **[Community GitHub MCP servers](https://github.com/search?q=github+mcp+server)**  ![Stars](https://img.shields.io/github/stars/search?q=github+mcp+server?style=social&color=white)  
  Production-oriented community implementations—LLM-friendly tools, rate-limit awareness, pruned responses, issues/PR/file operations (various languages and licenses).

### GitLab-Focused Servers

- **[mcp-gitlab and Go/TypeScript GitLab MCP implementations](https://github.com/search?q=mcp-gitlab)**  ![Stars](https://img.shields.io/github/stars/search?q=mcp-gitlab?style=social&color=white)  
  Feature-rich open servers with dozens of tools, read-only modes, and support for self-managed GitLab.

### Aggregators & Discovery (Open Lists)

- **[Other community awesome-MCP collections](https://github.com/search?q=awesome+mcp+servers)**  ![Stars](https://img.shields.io/github/stars/search?q=awesome+mcp+servers?style=social&color=white)  
  Additional ranked and categorized indexes of repository and code-related MCP servers.

### Additional Strong Open-Source Options

- **Best starting point for GitHub**: official **github/github-mcp-server** (local or hosted). ⭐ 35,233
- **Local Git repos (no cloud API)**: reference **Git** server from modelcontextprotocol/servers. ⭐ 92,798
- **GitLab self-hosted or .com**: community GitLab MCP servers (zereight and others). ⭐ 2,151
- **Any public repo as context**: GitMCP-style remote servers.
- **Custom org tooling**: FastMCP + GitHub/GitLab REST or GraphQL APIs. ⭐ 28,964 (Python) / ⭐ 3,293 (TypeScript)
- Commercial registries (Smithery, Composio, Glama, etc.) still lead for one-click discovery, auth proxies, and multi-tool catalogs.

**Frameworks for building custom systems**:  
**github-mcp-server** or a GitLab community server for platform APIs; **mcp-server-git** for local clones; **FastMCP** to wrap internal Git forges or monorepo tooling; combine with filesystem MCP for working-tree access.  
Fully open repository MCP stacks are production-ready for agents that need grounded code and issue context.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS/hosted or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

## Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new entries
- 📢 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and maintained for the community. Thank you! 🙏

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Repository MCP servers often require personal access tokens or OAuth with broad scopes—use least-privilege tokens, prefer read-only modes when possible, and never expose write-capable servers to untrusted prompts. Self-hosted servers must be network-isolated and audited.
- Open-source servers give full control over tools and data paths. Hosted MCP hubs shift auth, rate limits, and uptime to the provider. Neither replaces secure secret management or review of agent-initiated writes (PRs, issues, pushes).

---

**Made for AI engineers, developer-tool builders, and teams wiring agents into real source control.**  
Let's expand open repository MCP servers while recognizing the convenience of official hosted endpoints and commercial MCP registries.

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Repository-MCP-Server&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Repository-MCP-Server&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Repository-MCP-Server&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Repository-MCP-Server&type=date&legend=top-left)# Awesome-Repository-MCP-Server

# Top Repository MCP Server Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Repository Context, MCP Registries & AI Tool Connectivity*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Repository MCP Servers**. These tools expose code repositories, documentation, and development workflows to AI assistants through the Model Context Protocol (MCP)—letting Claude, Cursor, and other clients understand codebases, query issues, and perform repository actions without manual copy-pasting.

**Examples** include GitMCP, GitHub MCP Server, GitLab MCP Server, Smithery, Composio, Glama, mcp.so, PulseMCP, Pipedream MCP, Zapier MCP, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source foundation** because MCP itself is an open protocol. **GitMCP** is fully open-source and self-hostable, turning any GitHub repo into a documentation hub with zero setup . **GitHub MCP Server** is the official open-source implementation from GitHub . **GitLab MCP Server** is built into GitLab (Free tier, GA) and can be self-managed . The registries (Smithery, Glama, mcp.so, PulseMCP) are primarily hosted platforms, though some offer CLI tooling and open-source components. The gap versus SaaS is discoverability and managed infrastructure—registries aggregate servers but don't host the underlying code understanding.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Smithery](https://smithery.ai/)**  
  Platform connecting MCP servers with users; allows developers to publish servers and users to discover them. Provides CLI (`smithery mcp search`, `smithery mcp add`) for searching and connecting servers to Claude Desktop and other clients. Hosts both local (STDIO) and remote (HTTP) servers .

- **[Composio](https://composio.dev/)**  
  Integration platform connecting AI agents to 1,000+ apps with managed OAuth. Its MCP server provides a single URL for accessing multiple toolkits, with dynamic just-in-time tool loading (20,000+ tools) to avoid context overload. Supports programmatic tool calling and large response handling outside LLM context .

- **[Glama](https://glama.ai/)**  
  MCP server registry and gateway indexing **114,947 servers** and **39,439 connectors**, with quality scores, security audits, and tool schemas. Offers one-click hosting for open-source servers, browser-based testing via MCP Inspector, and a gateway for call logs, per-tool access control, and managed OAuth credentials .

- **[mcp.so](https://mcp.so/)**  
  Independent community directory listing **21,153 MCP servers** (1,812 remote/hosted), 398 clients, and 279 agent skills. Each server page includes tools, ready-to-copy configs for Claude/Cursor/VS Code, and source links. Not the official registry—community-driven with daily additions .

- **[PulseMCP](https://www.pulsemcp.com/)**  
  MCP server directory with **22,300+** listings, updated daily. Supports filtering by classification (Anthropic references, official providers) and integration type. Features both official servers (Microsoft, Google, Stripe, Appwrite) and community projects .

- **[Pipedream MCP](https://pipedream.com/docs/connect/mcp)**  
  Hosted MCP servers for **3,000+ apps** with **10,000+ pre-built tools**. Manages OAuth and credential storage—credentials never exposed to AI models. Free for personal use; paid for embedding in your own app. Dedicated servers per app (Slack, GitHub, Google Sheets) .

- **[Zapier MCP](https://mcp.zapier.com/)**  
  Connects MCP clients to Zapier's **10,000+ apps** and **40,000+ actions**. Handles app connections, credentials, and rate limits. Requires Streamable HTTP (no SSE support). One server per client; sharing requires Team/Enterprise plan .

## Open-Source GitHub Projects

- **[GitMCP (idosal/git-mcp)](https://github.com/idosal/git-mcp)**  
  Free, open-source remote MCP server that transforms **any GitHub project** into a documentation hub. Replace `github.com` with `gitmcp.io` in any repo URL to get instant AI context. Prioritizes `llms.txt`, then AI-optimized docs, then `README.md`. Supports specific repositories (`gitmcp.io/{owner}/{repo}`) or a generic server (`gitmcp.io/docs`) for flexible switching. **Zero setup** for hosted use; can be self-hosted .

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**  
  Official GitHub MCP server (listed in awesome-mcp-servers as "official"). Exposes GitHub repository data—issues, pull requests, code search—to MCP clients. The canonical implementation for GitHub-specific AI workflows .

- **[GitLab MCP Server](https://docs.gitlab.com/user/model_context_protocol/mcp_server/)**  
  Official GitLab MCP server (**GA**, Free tier as of GitLab 19.2). Connects AI tools to GitLab instances via OAuth 2.0 Dynamic Client Registration. Provides access to project info, issues, merge requests, and GitLab APIs. Supports HTTP transport (recommended). Available on GitLab.com, Self-Managed, and Dedicated .

### Additional Strong Open-Source Options

- **tonydzi/awesome-mcp-abordage** — Curated MCP list auto-updated daily with GitHub API metrics. Includes repository-focused servers like `oraios/serena` (semantic code retrieval, 31k+ stars) and `zilliztech/claude-context` (code search for Claude Code, 12k+ stars) .
- **happy520ai/awesome-mcp-servers-yuze** — Community-curated list with ~6,000 entries, including official servers (GitHub, Notion, Cloudflare) and database-specific servers (Redis, Couchbase) .

**Frameworks for building custom systems**: For **repository-specific context without infrastructure**, **GitMCP** is the simplest option—just swap the domain and point your AI client at it . For **GitHub-native workflows** (issues, PRs, code search), use the **GitHub MCP Server** . For **GitLab environments**, the **GitLab MCP Server** is built-in and supports self-managed instances . For **discovering servers** across the ecosystem, **Glama** (114k+ servers, quality scores) or **mcp.so** (21k+ servers, ready-to-copy configs) are the most comprehensive registries .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Registries are not servers**: Smithery, Glama, mcp.so, and PulseMCP are discovery platforms. The actual MCP servers they list are built by third parties—quality and security vary. Glama explicitly scores and audits servers; mcp.so and PulseMCP are community-driven with less vetting .
- **GitMCP prioritizes `llms.txt`**: If a repository has an `llms.txt` file, GitMCP uses it before `README.md`. Repositories without `llms.txt` get less optimized context .
- **Credential handling differs**: Pipedream and Zapier manage OAuth for you but act as intermediaries—credentials pass through their servers . Self-hosted servers like GitMCP and GitLab MCP (self-managed) keep credentials on your infrastructure.
- **Pricing and limits vary**: Pipedream MCP is free for personal use but paid for embedding . Zapier MCP requires Streamable HTTP and one server per client, with sharing gated behind Team/Enterprise . GitLab MCP is free on GitLab Free tier as of 19.2 .

---

**Made for developers, AI engineers, and platform teams building repository-aware AI workflows.**  
Let's make repository context more open, discoverable, and honestly scoped.
