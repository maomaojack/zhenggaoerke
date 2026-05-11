# 儿科正高复习策略与闪卡提示词

## Core Rule

These strategies guide **how to study and organize outputs**. They do not provide medical facts.

All medical content must come from the textbook, local notes, official exam materials, or clearly separated guideline supplements. Never fill gaps by guessing.

## Review Strategy Checklist

When summarizing a pediatric senior-title topic, make sure the review structure helps with case-analysis and multi-select questions:

1. **疾病定位**：most common, most severe, typical age, high-risk background, common misdiagnosis.
2. **病例识别词**：age, trigger, chief complaint, key symptoms, signs, lab pattern, imaging phrase.
3. **诊断路径**：screening test, preferred test, confirmatory test, false positive/false negative traps.
4. **鉴别诊断**：similar diseases and the one or two decisive distinguishing points.
5. **治疗原则**：general treatment, etiology-specific treatment, drug dose, route, duration.
6. **教材明确危重内容**：only include severe signs, complications, emergency treatment, and organ involvement explicitly stated by the textbook/local source.
7. **教材明确随访内容**：only include monitoring, follow-up, stopping criteria, recurrence prevention, and long-term outcomes explicitly stated by the textbook/local source.
8. **数字表**：ages, timelines, thresholds, doses, durations, scores, diagnostic criteria.
9. **题目陷阱**：over-selection, contraindications, misleading normal findings, false positive/negative tests, treatment not supported by source.

## Case-Analysis Question Method

Use a timeline mindset:

1. **Initial presentation**: identify syndrome and severity from limited information.
2. **First diagnostic step**: choose tests justified by the current stage, not by later information.
3. **Differential diagnosis**: separate look-alike diseases by textbook features.
4. **Treatment decision**: pick source-supported treatment, dose, route, and duration.
5. **Change in condition**: if deterioration, only add critical management that the textbook/local source explicitly provides.
6. **Follow-up**: include only textbook-stated monitoring, stopping criteria, sequelae, recurrence, or prognosis.

For multi-select questions, prefer **source-supported necessary options**. Do not select broad plausible clinical actions unless the source or question stem clearly supports them.

## Mistake-Book Taxonomy

Classify wrong questions by cause:

- **概念错**：definition, disease classification, pathogenesis.
- **数值错**：age, time, dose, threshold, duration, score.
- **诊断路径错**：wrong first test, confirmatory test, false negative/positive trap.
- **鉴别诊断错**：confused with a similar disease.
- **治疗适应证错**：wrong indication, route, drug, duration.
- **禁忌证/不良反应错**：missed adverse effect or contraindication.
- **危重处理漏项**：textbook-stated severe manifestation or treatment missed.
- **随访漏项**：textbook-stated monitoring, stopping, recurrence, or sequelae missed.
- **过度选择**：selected plausible but unsupported options.

## Memory Strategy

Use active recall and spaced repetition:

- Convert high-yield points into questions, not just highlights.
- Review at roughly **1 day, 3 days, 7 days, 14 days**, then before mock exams.
- For every disease, make at least:
  - 3 recognition cards
  - 3 diagnostic pathway cards
  - 3 treatment/dose/duration cards if the textbook provides them
  - 2 differential diagnosis cards
  - 1 severe complication/follow-up card only if the textbook provides it

## NotebookLM Flashcard Prompt

Use this prompt when the user asks for NotebookLM flashcards:

```text
请只根据我上传的教材/笔记内容制作儿科正高考试闪卡，不要使用外部知识补全。若资料中没有明确依据，请标注“待核对”，不要自行推断。

制卡要求：
1. 所有医学事实必须能在资料中找到依据，尤其是概念、诊断标准、年龄、时间、剂量、阈值、疗程、禁忌证和不良反应。
2. 每张卡都写明来源位置：教材章节、页码或笔记标题；如果无法定位来源，标注“待核对”。
3. 教材内容和指南/补充内容必须分开；不要把指南补充写成教材原文。
4. 数值类卡片必须逐字核对单位、范围和上下限；不确定时不要生成正式卡。
5. 优先生成病例识别、诊断路径、鉴别诊断、治疗方案、药物不良反应、教材明确的危重症处理和教材明确的随访/停药标准。
6. 避免只问“是什么”；尽量使用临床场景问法，例如“看到哪些线索应想到什么诊断？”“下一步检查是什么？”“哪项结果支持/排除？”

输出表格列：
ID | 卡片类型 | 问题 | 答案 | 考试陷阱/易错点 | 来源位置 | 核对状态

卡片类型限定为：
病例识别、诊断路径、鉴别诊断、治疗方案、数值记忆、药物不良反应、危重/并发症、随访/停药、易错陷阱。

核对状态只能写：
已由教材核对、已由笔记核对、指南补充非教材、待核对。
```

## Flashcard Quality Rules

- One card tests one fact or one decision.
- Numeric cards must include unit and condition.
- Avoid vague cards such as "describe disease X"; split into recognition, diagnosis, treatment, and traps.
- Use cloze deletion for exact numbers:
  - Example: `两性霉素B用药期间每隔 {{c1::3-7天}} 检查血、尿常规及肝肾功能。`
- Use reverse cards for look-alike diseases:
  - Front: "慢性脑膜炎样表现，墨汁染色见厚荚膜、无菌丝。诊断？"
  - Back: "隐球菌性脑膜炎。"
- Flag any card containing uncertain facts as **待核对** instead of polishing it.
