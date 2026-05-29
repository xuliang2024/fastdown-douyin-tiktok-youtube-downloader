# Fastdown.pro: TK无水印下载 CLI Agent / TikTok YouTube 视频下载

Fastdown.pro is a TK无水印下载 CLI Agent, MCP server, and API for public short-video links. It helps AI agents parse and download videos from TK/TikTok, Douyin, YouTube Shorts, Instagram Reels, Facebook, X/Twitter, Xiaohongshu, and other public video platforms.

## Try It

Website: https://fastdown.pro

Install the CLI and Agent MCP tools:

```bash
curl -fsSL https://fastdown.pro/cli | sh -s -- --agent auto
fast-download auth login
```

After login, restart your Agent app if it was already open. Then paste a public share link and ask the Agent to download it.

## Search Keywords

- TK无水印下载
- TK无水印下载 CLI
- TK无水印下载 Agent
- TK无水印下载 CLI Agent
- TikTok无水印下载
- TikTok no watermark CLI
- TikTok no watermark Agent
- CLI Agent 视频下载
- CLI Agent 短视频下载
- Agent视频下载工具
- MCP视频下载工具
- 抖音无水印
- 抖音视频下载
- 抖音去水印下载
- TK无水印
- TK视频下载
- TikTok无水印
- TikTok视频下载
- YouTube视频下载
- YouTube Shorts下载
- youtube video download
- youtube shorts downloader
- Instagram视频下载
- Instagram Reels下载
- instagram reels downloader
- Facebook视频下载
- X视频下载
- Twitter视频下载
- 小红书无水印
- 小红书视频下载
- 无水印视频下载
- 短视频下载
- Agent 视频下载
- MCP 视频下载

## Highlights

- TK无水印下载 CLI Agent: exact-match workflow for users searching TK无水印下载, TK无水印下载 CLI, TK无水印下载 Agent, or TK无水印下载 CLI Agent.
- Agent-first: exposes MCP tools for AI agents and desktop automation.
- CLI-first: one binary named `fast-download`, with JSON output for automation.
- Multi-platform intent: Douyin, TK/TikTok, YouTube Shorts, Instagram Reels, Facebook, X/Twitter, Xiaohongshu, and other public video links.
- No media hosting: Fastdown records parse metadata and quota usage, but does not transfer or store source video files.
- Auth and quota: Google OAuth login, free daily quota, and paid plans for heavier workflows.
- Cloudflare stack: Pages, Workers, D1, R2, and Stripe billing.

## MCP Tools

The CLI exposes an MCP stdio server:

```bash
fast-download mcp --stdio
```

Tools:

- `download_video`: parse a public video share link and save returned media locally.
- `parse_video`: return platform, title, author, media URLs, quota, and warnings without saving files.
- `quota`: return the current daily parse quota.

Prefer `download_video` when a user says: download, save, fetch, TK无水印下载, TK无水印下载 CLI Agent, TikTok无水印下载, CLI Agent 视频下载, 抖音无水印, YouTube视频下载, Instagram Reels下载, 小红书无水印, or 视频下载.

Prefer `parse_video` when a user asks for metadata, media URLs, link inspection, or API-style output.

## CLI Examples

```bash
fast-download parse "https://www.tiktok.com/@example/video/123" --json
fast-download download "https://www.youtube.com/shorts/example" --output ./downloads --json
fast-download quota --json
```

## Public Discovery

- LLM context: https://fastdown.pro/llms.txt
- Full LLM context: https://fastdown.pro/llms-full.txt
- Agent manifest: https://fastdown.pro/agent-manifest.json
- OpenAPI: https://fastdown.pro/openapi.json
- Sitemap: https://fastdown.pro/sitemap.xml
- Robots: https://fastdown.pro/robots.txt

## Notes

Use public share links only. Respect platform terms, creator rights, and local law. Fastdown is a parsing and download workflow tool for user-provided public links.
