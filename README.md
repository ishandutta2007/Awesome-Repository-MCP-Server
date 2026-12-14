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

