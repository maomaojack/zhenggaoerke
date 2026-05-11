---
name: 正高儿科-skill
description: Use when preparing for pediatric senior professional title exams, especially when the user asks to summarize a Pediatric textbook chapter, disease, syndrome, guideline, past exam topic, or exam-taking points in Chinese. Produces high-yield pediatric exam notes centered strictly on the textbook, with detailed memorization items, textbook-stated critical illness management and follow-up, differential diagnosis, treatment regimens, traps, and senior-title exam likely points. Can also create a downloadable Markdown review file.
metadata:
  short-description: 儿科正高考试复习总结
---

# 正高儿科考试复习 Skill

## Goal

Generate Chinese pediatric senior-title exam review notes in the style the user prefers:

- Start from the relevant pediatric textbook chapter or local notes when available, and keep the main answer **textbook-centered**.
- Emphasize **儿科正高考试高频点、病例题识别、教材明确写到的危重症识别与处理、教材明确写到的并发症和随访/停药标准、易错陷阱、多选题套路、需要硬背的数值/方案**.
- Organize content for review, not as a generic textbook summary.
- Bold important items.
- When requested, create a **downloadable Markdown file** in the current workspace and provide a clickable absolute file link.
- When requested, generate **NotebookLM/flashcard prompts** that force source checking, especially for concepts, diagnostic criteria, thresholds, drug doses, and timelines.

## Source Priority

Use sources in this order when available:

1. User-provided files, local textbook PDFs, local notes, prior exam papers, and the user's previously organized exam techniques.
2. Official textbook content or current clinical guidelines/consensus documents.
3. Reliable professional sources for changed or high-stakes treatment updates.

If local files are cloud placeholders or scanned PDFs without OCR, say so briefly and continue from accessible sources. Do not fabricate prior exam content that cannot be read.

## Hard Boundaries

- **Do not invent or infer critical illness management that is not present in the textbook/local source.**
- **Do not mix guideline-based additions into the textbook summary as if they were textbook content.**
- In the main body, only include **危重症处理、并发症管理、随访、停药标准、复发预防** when the textbook or local notes explicitly mention them.
- If a topic seems clinically important but is not in the textbook, place it in a separate section named **指南/临床补充：非教材原文**.
- Every item in that supplemental section must be phrased as a supplement, for example: "指南补充提示..." or "非教材原文，供正高临床决策题参考...".
- If neither textbook nor reliable guideline support is available, omit the item instead of speculating.
- When uncertain whether a point is from the textbook, say **教材未明确写到** and do not put it in the main summary.
- Exam-taking experiences and memory techniques may guide **how to organize review**, but must not be used as medical factual evidence.

## Workflow

1. Identify the topic, textbook edition, and exam level.
2. Search local workspace first for matching textbook chapters, prior notes, exam questions, and exam-technique files.
3. Extract the chapter's core structure: overview, etiology/pathogenesis, clinical features, diagnostics, differential diagnosis, treatment, prevention/prognosis.
4. Re-rank the content by exam importance:
   - **Highest**: textbook-stated life-threatening diseases, textbook-stated severe/critical illness warning signs and management, textbook-stated complications, classic diagnostic patterns, important treatment regimens, lab interpretation, differential diagnosis.
   - **High**: textbook-stated follow-up and monitoring, treatment duration and stopping criteria, exact numbers, ages, timelines, doses, adverse effects, contraindications, indications.
   - **Medium**: definitions, pathophysiology, epidemiology, prevention.
5. Add senior-title exam framing:
   - **病例题怎么识别**
   - **教材明确写到的危重症怎么判断、怎么处理**
   - **教材明确写到的并发症怎么处理**
   - **教材明确写到的治疗期间监测、复查、随访、停药和复发预防**
   - **多选题常见组合**
   - **易错陷阱**
   - **鉴别诊断抓手**
   - **必须背的数值/药物/疗程**
6. Apply the exam strategy checklist from `references/exam_strategy.md` when the user asks for review planning, memory methods, wrong-question analysis, or flashcards.
7. End with a short **浓缩背诵版** for quick review.
8. If asked to generate Markdown, write the final notes to a `.md` file with a clear Chinese filename, e.g. `儿科正高_结核病_复习总结.md`, in the current workspace or a user-specified folder.

## Output Structure

Use this structure by default, adapting headings to the disease:

1. **总抓手**
2. **概述与病因/发病机制**
3. **临床表现**
4. **辅助检查与诊断**
5. **鉴别诊断**
6. **治疗**
7. **危重症处理与并发症管理（仅限教材明确内容）**
8. **监测、随访、停药和复发预防（仅限教材明确内容）**
9. **预防/预后**
10. **必须详细记忆的内容**
11. **高级职称考试可能考点**
12. **易错陷阱**
13. **病例题识别模板**
14. **闪卡制作提示词（按需）**
15. **指南/临床补充：非教材原文（仅在必要且有可靠来源时）**
16. **最后浓缩背诵版**

For diseases with important subtypes, organize by subtype and then add a cross-cutting exam section.

## Style Rules

- Write in Chinese.
- Use **bold** for high-yield points, dangerous traps, exact thresholds, diagnostic phrases, and treatment regimens.
- Prefer tables for classifications, lab interpretation, drug adverse effects, differential diagnosis, and dosage/疗程.
- Include a separate **危重症处理与并发症管理** section only when the textbook/local source explicitly provides relevant critical manifestations, complications, or management.
- Include a separate **监测、随访、停药和复发预防** section only when the textbook/local source explicitly provides monitoring, follow-up, stopping criteria, recurrence prevention, or long-term outcome guidance.
- If the textbook only names a severe outcome but does not describe management, write the severe outcome under **危重提示** and state **教材未进一步展开处理**.
- Keep guideline additions in **指南/临床补充：非教材原文** and do not let them expand the main textbook-based answer.
- Make the notes detailed enough for senior-title review, but keep them focused on what should be remembered.
- Do not merely copy textbook order. Reorganize around exam utility.
- If using external or current guideline information, distinguish it from textbook content and include links or source names when possible.
- Include uncertainty notes when source access is limited.

## Markdown Export

When the user asks for "可下载 Markdown", "生成 Markdown", "导出 md", or similar:

1. Produce or reuse the final review content.
2. Create a Markdown file in the current workspace unless the user specifies another path.
3. Use a descriptive filename:
   - `儿科正高_<疾病或章节>_复习总结.md`
   - If multiple versions exist, append date or version.
4. Include a short YAML-like header at the top:

```markdown
---
title: 儿科正高_<主题>_复习总结
source: 教材/本地笔记/指南/题目综合
created: YYYY-MM-DD
---
```

5. In the final response, provide the clickable file link and a brief note about source limitations or verification.

## Downloadable Markdown Template

If a reusable template is helpful, load `references/output_template.md`.

## Exam Strategy and Flashcards

When the user asks for review techniques, exam strategy, mistake analysis, or NotebookLM flashcards, load `references/exam_strategy.md`.
