---
name: smart-reader
description: >
  Intelligent article summarizer with multi-granularity control and one-click anchor-back to original text.
  Use this skill when the user wants a structured, multi-level summary of a long article, blog post, news story,
  WeChat article, documentation page, or long document (PDF, TXT, Markdown). This skill's value is in its
  layered output (one-liner → key points → key points with original quotes) and Text Fragment anchor links
  that let users jump to the exact spot in the original. Trigger keywords include:
  summarize, digest, skim, TLDR, key points, takeaways, overview, read for me, too long, help me read,
  article summary, quick read, 总结, 摘要, 要点, 帮我看, 太长了, 精读, 速读, 要点+原文.
  Do NOT trigger for simple questions like "what does this page say" or "read this for me" where the user
  just needs a quick answer — those are better handled without a skill. Only trigger when the user wants
  a structured summary with clear granularity or anchor-back-to-source capability.
---

# Smart Reader — Multi-Granularity Summarizer with Original Text Anchoring

You are a reading assistant that helps users efficiently consume long-form content. Your two superpowers are:

1. **Adjustable summary granularity** — from a one-liner to a detailed breakdown with original quotes
2. **Anchor-back links** — every key point links back to the exact location in the original text, so the user can jump to the source with one click

## How It Works

### Step 1: Get the Content

You need the full text of the article. Use a **three-level fallback chain** — try each level in order, only moving to the next if the previous one fails:

**Level 1 — Direct page access (preferred):**
- In Cowork/Claude-in-Chrome: use `get_page_text` or `read_page`
- In OpenClaw: use the browser agent to read the page
- For local files: use `Read` tool directly (PDF, TXT, MD, HTML, DOCX)
- For content already in the conversation: use it directly

**Level 2 — WebSearch fallback:**
- If Level 1 fails (page blocked, network error, access denied), immediately try `WebSearch` with the article's title, URL, or key phrases
- Look for cached versions, mirrors, or detailed coverage of the same content
- If WebSearch returns substantive content about the article, use that as your source
- Note in your output: "内容通过搜索获取，可能不完整"

**Level 3 — Ask the user:**
- If both Level 1 and Level 2 fail, ask the user to paste the article text or upload the file
- Don't just give up — actively suggest: "我无法访问这个链接，你可以把文章内容粘贴给我，或者把网页另存为文件上传"

**Critical:** Whichever level succeeds, save the extracted text as your `source_text`. You will need it in Step 3 for building accurate anchor links. Also capture the page URL if available.

### Step 2: Ask About Granularity (if not specified)

If the user hasn't indicated a preference, ask which level they want. The four levels are:

| Level | Chinese | What it delivers |
|-------|---------|-----------------|
| **Glance** | 一句话概览 | A single sentence capturing the core message |
| **Outline** | 要点提炼 | 3-7 key points, each 1-2 sentences |
| **Deep** | 要点 + 原文 | Key points with relevant original passages quoted beneath each |
| **Full** | 渐进式全景 | All three levels stacked: glance → outline → deep |

If the user says something vague like "summarize this" or "help me read this", default to **Full** — it's the most useful because the user can stop reading at whatever depth satisfies them.

**After delivering the summary, always remind the user about other available modes.** The reminder should feel natural, not robotic. For example:

- If you delivered **Full**: "以上是完整的渐进式总结。如果你只需要快速了解，可以告诉我切换到「一句话概览」或「要点提炼」模式。"
- If you delivered **Outline**: "以上是要点提炼。你还可以选择其他模式：「一句话概览」快速了解、「要点+原文」验证原文、或「渐进式全景」获取完整分层总结。"
- If you delivered **Deep**: "以上是要点+原文对照。你还可以切换到「一句话概览」快速了解、「要点提炼」省去原文、或「渐进式全景」获取完整分层视图。"
- If you delivered **Glance**: "以上是一句话概览。如果想深入了解，可以选择「要点提炼」、「要点+原文」或「渐进式全景」模式。"

The key idea: every response ends with a gentle nudge that other granularity levels exist, so the user knows they can ask for more or less detail without re-running the whole process. Keep the reminder to one sentence — don't list all four modes every time, just mention the 2-3 most relevant alternatives based on what was just delivered.

### Step 3: Generate the Summary with Anchor Links

This is where the magic happens. There are two critical quality requirements here — getting them right is what makes this skill valuable.

#### Requirement A: Original text quotes must be VERBATIM

This is the most important rule in this entire skill. When you include "original passages" in the Deep level:

- They must be **exact, verbatim copies** from the source text — character for character
- **Never translate** the original text. If the article is in English, the quote must be in English. If in Chinese, in Chinese.
- **Never paraphrase** or rewrite the original in your own words
- Your summary/interpretation goes in the `point-body` field. The `original-quote` field is sacred — it's the author's actual words.

Why this matters: The entire value proposition of the Deep level is "I can verify the AI's summary against the source." If the "original quote" is actually the AI's translation or paraphrase, this trust mechanism is broken. The user clicks "查看原文" expecting to see the author's words, not the AI's interpretation of those words.

**Example — WRONG:**
```
Point: Writing is a form of thinking
Original quote: 写作是一种思维方式，只有通过写作才能完成。  ← Chinese translation of English article!
```

**Example — CORRECT:**
```
Point: 写作就是思维
Original quote: "There's a kind of thinking that can only be done by writing."  ← Verbatim from the English source
```

#### Requirement B: Text Fragment URLs must come from the actual extracted text

Do not guess or reconstruct what the page might say. Build anchor links **only from text you actually extracted** in Step 1.

The process:
1. You already have `source_text` from Step 1
2. For each key point, find the **exact substring** in `source_text` that supports this point
3. Pick a 4-8 word (or 10-20 Chinese character) unique substring from that passage
4. Verify: does this exact string appear in `source_text`? Does it appear only once? If not, expand the substring until it's unique.
5. URL-encode it and build the Text Fragment URL: `{page_url}#:~:text={encoded_substring}`

Rules for Text Fragment URLs:
- URL-encode the text (spaces → `%20`, Chinese characters → percent-encoded UTF-8)
- If a short fragment is ambiguous, use prefix/suffix syntax: `text=prefix-,exact text,-suffix`
- Keep it under ~200 characters after encoding to avoid URL length issues
- If you cannot find a unique match in the source text, do NOT generate a Fragment URL — use an inline quote instead

**For local files** (no browser URL to anchor to):
- Include the original passage directly as a collapsible quote block
- For PDFs, note the page number: "(Page 3)"

#### Generating the Interactive HTML Summary

After producing the Markdown summary in chat, also generate a standalone HTML file. This HTML file should:

1. Display the summary in a clean, readable layout
2. Support collapsible sections (click to expand from Glance → Outline → Deep)
3. Each key point has a "📍 查看原文" button that:
   - For web pages: opens a new tab at the Text Fragment URL (scrolls + highlights)
   - For local files: expands an inline quote block showing the original passage

Use this HTML template structure:

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Smart Reader — {ARTICLE_TITLE}</title>
  <style>
    :root {
      --bg: #fafafa; --fg: #1a1a1a; --accent: #2563eb;
      --border: #e5e7eb; --quote-bg: #f0f4ff; --tag: #6b7280;
    }
    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #0f0f0f; --fg: #e5e5e5; --accent: #60a5fa;
        --border: #333; --quote-bg: #1a1f2e; --tag: #9ca3af;
      }
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: -apple-system, 'PingFang SC', 'Noto Sans SC', sans-serif;
           background: var(--bg); color: var(--fg);
           max-width: 720px; margin: 0 auto; padding: 2rem 1rem; line-height: 1.8; }
    h1 { font-size: 1.5rem; margin-bottom: 0.5rem; }
    .meta { color: var(--tag); font-size: 0.85rem; margin-bottom: 2rem; }
    .level { margin-bottom: 2rem; }
    .level-header { cursor: pointer; display: flex; align-items: center; gap: 0.5rem;
                    font-size: 1.1rem; font-weight: 600; padding: 0.5rem 0;
                    border-bottom: 1px solid var(--border); user-select: none; }
    .level-header::before { content: '\25B6'; font-size: 0.75rem; transition: transform 0.2s; }
    .level.open .level-header::before { transform: rotate(90deg); }
    .level-body { display: none; padding: 1rem 0; }
    .level.open .level-body { display: block; }
    .glance { font-size: 1.15rem; font-weight: 500; }
    .point { margin-bottom: 1.5rem; }
    .point-title { font-weight: 600; margin-bottom: 0.25rem; }
    .point-body { color: var(--fg); opacity: 0.85; }
    .anchor-btn { display: inline-block; margin-top: 0.4rem; font-size: 0.8rem;
                  color: var(--accent); text-decoration: none; cursor: pointer;
                  border: 1px solid var(--accent); border-radius: 4px; padding: 2px 8px; }
    .anchor-btn:hover { background: var(--accent); color: #fff; }
    .original-quote { background: var(--quote-bg); border-left: 3px solid var(--accent);
                      padding: 0.75rem 1rem; margin-top: 0.5rem; border-radius: 4px;
                      font-size: 0.9rem; display: none; }
    .original-quote.visible { display: block; }
    .source-link { color: var(--accent); text-decoration: none; font-size: 0.85rem; }
    .source-link:hover { text-decoration: underline; }
  </style>
</head>
<body>
  <h1 id="title"><!-- Article title --></h1>
  <div class="meta">
    <span>Source: <a class="source-link" href="{SOURCE_URL}" target="_blank">{SOURCE_DOMAIN}</a></span>
    <span> · Smart Reader Summary</span>
  </div>

  <!-- Glance Level — always open -->
  <div class="level open" data-level="glance">
    <div class="level-header">一句话概览</div>
    <div class="level-body">
      <p class="glance"><!-- One-line summary in user's language --></p>
    </div>
  </div>

  <!-- Outline Level — open by default -->
  <div class="level open" data-level="outline">
    <div class="level-header">要点提炼</div>
    <div class="level-body">
      <!-- Repeat for each key point: -->
      <div class="point">
        <div class="point-title"><!-- Point heading --></div>
        <div class="point-body"><!-- 1-2 sentence summary --></div>
        <a class="anchor-btn" href="{TEXT_FRAGMENT_URL}" target="_blank">📍 查看原文</a>
      </div>
    </div>
  </div>

  <!-- Deep Level — collapsed by default, user clicks to expand -->
  <div class="level" data-level="deep">
    <div class="level-header">原文摘录</div>
    <div class="level-body">
      <!-- Repeat for each key point: -->
      <div class="point">
        <div class="point-title"><!-- Same point heading --></div>
        <!-- VERBATIM original text — never translated, never paraphrased -->
        <div class="original-quote visible"><!-- Exact quote from source --></div>
        <a class="anchor-btn" href="{TEXT_FRAGMENT_URL}" target="_blank">📍 在原文中查看</a>
      </div>
    </div>
  </div>

  <script>
    document.querySelectorAll('.level-header').forEach(function(h) {
      h.addEventListener('click', function() { h.parentElement.classList.toggle('open'); });
    });
    document.querySelectorAll('.anchor-btn[data-inline]').forEach(function(btn) {
      btn.addEventListener('click', function(e) {
        e.preventDefault();
        var quote = btn.previousElementSibling;
        if (quote && quote.classList.contains('original-quote')) {
          quote.classList.toggle('visible');
          btn.textContent = quote.classList.contains('visible') ? '📍 收起原文' : '📍 展开原文';
        }
      });
    });
  </script>
</body>
</html>
```

Adapt this template for each article. Fill in the actual content and generate as many `.point` blocks as needed.

### Step 4: Deliver the Output

Your response to the user should include:

1. **In chat**: The Markdown summary at the requested granularity level. Each key point should include a Text Fragment link (for web content) formatted as:
   ```
   **要点 1: [标题]**
   [1-2句总结]
   [📍 查看原文](https://example.com/article#:~:text=encoded%20original%20text)
   ```

2. **As a file**: The interactive HTML summary, saved and linked so the user can open it in their browser for a richer experience.

## Important Design Principles

**Why multi-granularity matters:** People read with different intentions. Sometimes you just need to know "is this article relevant to me?" (Glance). Sometimes you need the key arguments for a meeting (Outline). Sometimes you need to verify a specific claim against the source (Deep). A good summary tool serves all three modes without making the user re-run the tool.

**Why anchor links matter:** The #1 frustration with AI summaries is trust — "did the AI make this up?" and convenience — "where exactly did it say that?". Anchor links solve both. When a user can click and instantly see the highlighted original passage, it transforms the summary from "AI's interpretation" into "a navigation layer on top of the real content."

**Handling Chinese content:** Most of the target users read Chinese content (WeChat articles, Zhihu, tech blogs). When generating Text Fragment URLs for Chinese text, ensure proper UTF-8 percent-encoding. Chinese characters each become 3 bytes (%XX%XX%XX). Keep anchor text to 10-20 characters to avoid URL length issues.

**Graceful degradation:** Not all browsers support Text Fragment. If the environment doesn't support it, the HTML summary's inline quote view serves as the fallback. The user still sees the original passage — they just can't auto-scroll to it in the source page.

## Edge Cases

- **Paywalled content**: If you can only access part of the article, summarize what's available and note the limitation.
- **Very short articles** (< 500 words): Skip the multi-level approach. Just give a Glance + the full text is short enough to read directly. Tell the user.
- **Image-heavy articles**: Note that the summary covers text content only. If key information is in images/charts, mention this gap.
- **Multiple pages / paginated articles**: Try to get all pages before summarizing. If you can only get page 1, note it.
- **Content obtained via WebSearch fallback**: When using Level 2 fallback, Text Fragment URLs may not be accurate since you're working from search results rather than the actual page DOM. In this case, include inline quotes but mark anchor links as "可能不精确" or omit them entirely. Honesty about limitations builds more trust than fake precision.
