# Style Guide

## Tone

Write like an internal product operations trainer:

- Concrete, short, and task-oriented.
- "先做什么，再看什么，最后确认什么."
- Mention side effects clearly: cost, model call, permission, generated draft, actual publish/start point.

Avoid:

- Marketing adjectives.
- Long conceptual introductions.
- Vague instructions such as "按需配置" without saying which fields matter.

## Section Blocks

Use these recurring blocks:

### Scenario Cards

Use 2-4 cards to help the reader choose the right entry:

```html
<div class="grid-3">
  <div class="choice"><b>只有基础信息</b><span>用入口 A。它负责...</span></div>
  <div class="choice"><b>已有素材/文件</b><span>用入口 B。它负责...</span></div>
  <div class="choice"><b>已有表格</b><span>直接去任务页上传，不需要...</span></div>
</div>
```

### Callouts

Use warning callouts for boundaries:

```html
<div class="callout warn"><b>费用边界</b>点击“生成预览”会调用模型；保存模板不会。</div>
```

Use ok callouts for rules:

```html
<div class="callout ok"><b>核心逻辑</b>变量负责插入已有信息，AI 补全只在开关打开后生效。</div>
```

### Steps

Every step should contain a verb and result:

```html
<ol class="steps">
  <li><b>填写批次名</b><span>用于后续在任务列表中检索。</span></li>
  <li><b>点击生成预览</b><span>系统会生成可编辑表格，此时还不会提交任务。</span></li>
</ol>
```

### Field Tables

Use columns like:

- 字段/变量
- 填什么/替换成什么
- 适合用途/注意事项

## Screenshot Checklist

Before delivering:

- Screenshot path works.
- All numbered marks match legend items.
- No duplicate numbers within one screenshot.
- Important buttons and toggles are marked.
- Mark boxes do not obscure the exact text they refer to.
- Captions describe the relationship between areas, not just the image title.

## Final Checklist Examples

Use a final section like:

```html
<section id="check">
  <h2>六、提交前只检查 5 件事</h2>
  <ol class="steps">
    <li><b>入口是否选对</b><span>有参考图走垫图流程，没有参考图走提示词流程。</span></li>
    <li><b>必填字段是否完整</b><span>批次名、目标库、数量、模型、尺寸都要确认。</span></li>
    <li><b>预览是否逐行看过</b><span>删除空行、重复行、明显跑题的内容。</span></li>
  </ol>
</section>
```
