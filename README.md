<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Emirhan Güven · Full Stack Developer · .NET & React" src="assets/header-light.svg" width="100%">
</picture>

<p>
  <a href="https://eguven.dev"><img alt="eguven.dev" src="https://img.shields.io/badge/eguven.dev-111?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/eguvendev/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:contact@eguven.dev"><img alt="contact@eguven.dev" src="https://img.shields.io/badge/contact@eguven.dev-ff7b54?style=flat-square&logo=maildotru&logoColor=white"></a>
  <img alt="Istanbul · on-site, hybrid or remote" src="https://img.shields.io/badge/Istanbul-on--site_·_hybrid_·_remote-30363d?style=flat-square">
</p>

I take products from the database schema to the deployment and then keep them running.
C# / .NET and React since 2018. Today I build and run two products of my own,
**Pinlyx** and **Combup**, on servers I administer myself. I use AI coding agents every day
and own the architecture, the code review and production.

<br>

## Products

<a href="https://pinlyx.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-pinlyx-dark.svg"><img alt="Pinlyx" src="assets/card-pinlyx-light.svg" width="48%"></picture></a> <a href="https://combup.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-combup-dark.svg"><img alt="Combup" src="assets/card-combup-light.svg" width="48%"></picture></a>

**Pinlyx** · ASP.NET Core (.NET 8), EF Core, PostgreSQL, Redis and SignalR behind a Next.js / React 19 panel,
with React Native, Electron and Chrome extension clients. Public REST API, a .NET SDK and an MCP server on npm.
~790 NUnit tests, shipped with Docker, Traefik and GitHub Actions. First paying customers.

**Combup** · Python (FastAPI) and PostgreSQL crawling hundreds of fashion stores, an assistant on the
Claude Agent SDK, virtual try-on and price history, in a React Native (Expo) app. 500+ installs on Android.

<details>
<summary><b>Engineering note:</b> a 1.79M-row business search, from 277 s to 15 ms</summary>
<br>

Pinlyx searches 1.79 million companies in Türkiye built from Overture Maps. Querying the remote
parquet on S3 directly did not stream: 2.5 GB of RAM and zero rows after fifteen minutes. Importing a
country extract into PostgreSQL with DuckDB, joined province by province, brought the same query from
**277 seconds to 15 milliseconds**. Two surprises on the way: Overture ships 109 province rows for
Türkiye instead of 81, and real company names contain lone surrogates that abort an Npgsql binary
`COPY` unless they are sanitised first. The data is open:
[turkey-business-digital-data](https://github.com/Pinlyx/turkey-business-digital-data).

</details>

<br>

## Open source

<a href="https://github.com/azorkai/glint"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-glint-dark.svg"><img alt="glint" src="assets/card-glint-light.svg" width="48%"></picture></a> <a href="https://github.com/azorkai/hush"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-hush-dark.svg"><img alt="hush" src="assets/card-hush-light.svg" width="48%"></picture></a>

<a href="https://github.com/azorkai/modstead"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-modstead-dark.svg"><img alt="modstead" src="assets/card-modstead-light.svg" width="48%"></picture></a> <a href="https://github.com/Pinlyx/pinlyx-mcp"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-pinlyx-mcp-dark.svg"><img alt="pinlyx-mcp" src="assets/card-pinlyx-mcp-light.svg" width="48%"></picture></a>

<a href="https://github.com/azorkai/huawei-matebook-m1080-linux-audio"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-matebook-audio-dark.svg"><img alt="huawei-matebook-m1080-linux-audio" src="assets/card-matebook-audio-light.svg" width="48%"></picture></a> <a href="https://github.com/azorkai/windows-token-leak"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-windows-token-leak-dark.svg"><img alt="windows-token-leak" src="assets/card-windows-token-leak-light.svg" width="48%"></picture></a>

Also: [pinlyx-dotnet](https://github.com/Pinlyx/pinlyx-dotnet) (.NET SDK) ·
[smm-panel-price-index](https://github.com/azorkai/smm-panel-price-index) (open price data, 140+ panels) ·
[cachy-doctor](https://github.com/azorkai/cachy-doctor) (CachyOS health check) ·
[claude-code-office](https://github.com/azorkai/claude-code-office) (Claude Code session dashboard)

<br>

## Stack

<p>
  <img alt="C#, .NET, PostgreSQL, Redis" src="https://skillicons.dev/icons?i=cs,dotnet,postgres,redis,py,fastapi&theme=dark" height="40">
  &nbsp;
  <img alt="TypeScript, React, Next.js, Tailwind" src="https://skillicons.dev/icons?i=ts,react,nextjs,tailwind,electron,rust&theme=dark" height="40">
  &nbsp;
  <img alt="Docker, Linux, GitHub Actions, Nginx" src="https://skillicons.dev/icons?i=docker,linux,githubactions,nginx&theme=dark" height="40">
</p>

| Area | Tools |
| :-- | :-- |
| **Backend** | C#, .NET 8, ASP.NET Core, EF Core, SignalR, Node.js, Python (FastAPI) |
| **Frontend** | TypeScript, React 19, Next.js, Tailwind CSS, React Native (Expo), Electron |
| **Data** | PostgreSQL, Redis, MySQL, DuckDB |
| **Infra** | Docker, Traefik, GitHub Actions, Linux (Hetzner) |
| **AI** | Anthropic API, Claude Agent SDK, OpenAI API, MCP servers |
| **Testing** | NUnit, pytest, Vitest, Playwright |

<br>

<sub>Most of my day-to-day work lives in private product repositories. Open to full stack and backend roles.</sub>
