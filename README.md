# Smart Reader Skill

Multi-granularity article summarizer with one-click anchor-back to original text.

## What it does

Smart Reader turns long articles into layered summaries with **four granularity levels**:

| Level | What you get |
|-------|-------------|
| **Glance** (一句话概览) | A single sentence capturing the core message |
| **Outline** (要点提炼) | 3-7 key points, each 1-2 sentences |
| **Deep** (要点+原文) | Key points with verbatim original passages quoted |
| **Full** (渐进式全景) | All three levels stacked — read top-down, stop whenever you're satisfied |

Every key point includes a **Text Fragment anchor link** — click it and your browser scrolls to and highlights the exact passage in the original article.

## Key features

- **Adjustable granularity** — from one-liner to deep analysis with original quotes
- **Anchor-back links** — every point links to the exact source text via [Text Fragment URLs](https://developer.chrome.com/docs/web-platform/text-fragments)
- **Interactive HTML output** — collapsible sections, dark mode, clean reading experience
- **3-level fallback** for content access — direct fetch → web search → ask user
- **Verbatim quotes** — Deep level always uses the author's exact words, never translations or paraphrases
- **Chinese & English** — handles both languages natively

## How to install

### For Cowork / Claude Desktop

Download `smart-reader.skill` from the [Releases](../../releases) page, then drag it into your skills folder.

### Manual installation

Copy the `SKILL.md` file into your skills directory:

```bash
# For Cowork
cp SKILL.md ~/Documents/Claude/Skills/smart-reader/SKILL.md

# For Claude Code
cp SKILL.md .claude/skills/smart-reader/SKILL.md
```

## Usage examples

```
帮我总结一下这篇文章 https://example.com/long-article
```

```
太长了，给我要点就行 https://example.com/article
```

```
summarize this, I want key points with original text so I can verify
https://example.com/research-paper
```

```
帮我读一下这个 PDF（上传文件）
```

## Compatibility

Works with any environment that has browser or web access:

- Cowork (Claude in Chrome)
- Claude Code
- OpenClaw
- Any LLM agent with web browsing capability

## License

MIT
