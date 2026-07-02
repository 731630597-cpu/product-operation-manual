---
name: product-operation-manual
description: Use when the user wants Codex to create product operation manuals, user guides, SOP-style product usage documentation, HTML/PDF/DOCX operation handbooks, screenshot-driven tutorials, annotated screenshots, step-by-step feature instructions, training manuals, or Chinese product manuals similar to a product workbench/user guide with sectioned structure, screenshots, callouts, numbered highlights, and explanatory notes.
metadata:
  short-description: Write screenshot-annotated product operation manuals
---

# Product Operation Manual

Create polished Chinese product operation manuals in the same style as the reference: clear scenario-based sections, screenshot-first explanations, numbered visual annotations, concise warnings, and a final checklist.

## Output Default

Unless the user asks for another format, produce a self-contained HTML manual:

- One file with embedded CSS.
- Embed screenshots directly in the HTML as base64 data URLs by default, especially when the user may send the file through WeChat, email, IM, or any channel where sibling asset folders may be lost.
- Use local screenshot paths only for temporary drafts, very large image sets, or when the user explicitly wants an assets folder.
- Responsive layout and print-friendly CSS.
- Chinese copy by default.

If the user asks for Word/PDF, use the Documents skill for DOCX/PDF production and still follow this manual structure.

## Required Workflow

1. Read the target product context:
   - Existing app URL, local files, screenshots, product notes, or the user's feature list.
   - If a live/local UI exists, inspect it before writing.
2. Build a manual outline before drafting:
   - Cover: product/manual title, department or audience, date/version.
   - "先判断入口/场景" section when the product has multiple workflows.
   - Screenshot sections for each major workflow.
   - Template/rule sections when the product has variables, toggles, prompts, imports, exports, permission rules, or task states.
   - Final checklist and risk/fee/permission boundary.
3. Capture screenshots when possible:
   - Local web app: use Browser or Chrome screenshots.
   - Desktop app: use Computer Use screenshots when available.
   - User-provided screenshots: use them directly.
   - If screenshots are unavailable, create clearly labeled placeholder blocks and tell the user what screenshots are still needed.
4. Annotate screenshots:
   - Use red rectangular highlights with numbered pins for UI regions.
   - Add short floating notes near the highlighted area when space allows.
   - Always add a legend below the screenshot so annotations remain readable on mobile/print.
   - Keep annotation numbers unique within each screenshot; do not duplicate pin or legend numbers in the same figure.
   - Render screenshot legends as a single vertical column; do not place two legend items on one row because it slows reading.
   - Hide native ordered-list markers for screenshot legends; show only the custom red numbered badge to avoid duplicate numbers.
   - Use percentage coordinates for HTML annotations so they scale with the image.
5. Write user-facing instructions:
   - Use direct, operational Chinese.
   - Explain "what to do", "when to use it", and "what happens after clicking".
   - Call out irreversible actions, costs, AI/model calls, permissions, state changes, and submission boundaries.
   - Avoid marketing copy and long theory.
6. Verify the final artifact:
   - Open the HTML locally in a browser if possible.
   - Check desktop and mobile widths.
   - Confirm screenshots render, annotations align, text does not overlap, and print styles are sane.
   - For deliverable HTML, confirm there are no remaining `manual-assets/`, absolute local image paths, or remote `<img src>` references unless the user intentionally asked for linked assets.

## Manual Structure Pattern

Use this section order as the default:

```text
封面
目录
一、先判断用哪个入口/场景
二、核心流程 A：图上看操作
三、核心流程 A：规则/字段/模板怎么写
四、核心流程 B：图上看操作
五、核心流程 B：规则/字段/模板怎么写
六、提交前/上线前/发布前检查
页脚：版本、维护人、更新时间
```

For simpler products, collapse sections but keep:

- Scenario choice
- Step-by-step flow
- Annotated screenshot
- Checklist

## Screenshot Annotation Contract

Every annotated screenshot should include:

```html
<figure class="shot annotated-shot">
  <div class="shot-title">截图标题</div>
  <div class="shot-wrap">
    <img src="assets/example.png" alt="截图标题" />
    <div class="mark" style="left:17%;top:18%;width:19%;height:16%;"><span class="pin">1</span></div>
    <div class="note" style="left:3%;top:20%;"><b>1</b><span>一句话说明这个区域。</span></div>
  </div>
  <figcaption>一句话总结截图中最重要的操作关系。</figcaption>
  <ol class="legend">
    <li><b>1</b>一句话说明这个区域。</li>
  </ol>
</figure>
```

Coordinate guidance:

- `left/top/width/height` are percentages relative to the screenshot.
- Keep each note under 34 Chinese characters when possible.
- Each screenshot starts its own numbering sequence, but numbers must not repeat within that screenshot.
- Keep legend items in one vertical column so each annotation reads as one line/block.
- If using `<ol class="legend">`, set `list-style:none` and remove default left numbering so the custom `<b>1</b>` badge is the only visible number.
- If a floating note would cover UI, move it outside the highlighted area or rely on the legend.
- On mobile, hide floating notes but keep marks and legend.

## Writing Rules

- Section titles should be numbered Chinese headings: `一、二、三`.
- Prefer "目标是..." opening lines for workflow sections.
- Use `callout warn` for costs, destructive actions, irreversible submissions, or permission limits.
- Use `callout ok` for core rules and confirmed best practices.
- Use tables for field/variable definitions.
- Use numbered `.steps` for operational sequences and checklists.
- Do not invent unsupported product behavior. Mark unknowns as "需产品确认" or ask the user if it affects correctness.

## Resources

- For the HTML skeleton and CSS classes, copy from `assets/manual-template.html`.
- For detailed formatting guidance and copy patterns, read `references/style-guide.md` when creating a substantial manual.
