---
name: notebook-exam-cram
description: Exam-oriented rapid revision workflow combining Gemini with Gemini Notebook (NotebookLM). Use when the user is preparing or cramming for a closed-book or open-book exam (备考, 期末突击, 闭卷复习, 开卷复习, 考场速查) with course materials in a Notebook (PPT slides, lecture notes, homework, past exams), or asks to plan revision, triage slides (哪些必看/哪些跳过), build step-by-step plug-and-play calculation workflows (无脑套公式流程), map textbook page numbers (标页码), practice problems, track mistakes, or generate a printable pre-exam cheat sheet (考前1页纸), lookup index, and knowledge tree (分类知识树).
---

# notebook-exam-cram

A structured, exam-oriented cramming workflow that turns a Gemini Notebook full of course materials into a high-yield study plan, chapter triage guide, active-recall drill engine, and exam-ready cheat sheet — supporting both **closed-book (闭卷)** and **open-book (开卷)** formats.

## When to Use

- The user wants to prepare or cram for a midterm, final, closed-book, or open-book exam using uploaded course materials in a Notebook.
- The user asks how to review efficiently, wants a concrete step-by-step study schedule, or struggles with procrastination before an exam.
- The user sends PPT slides, screenshots, or homework problems and asks "do I need to memorize this?" or "how do I solve this for the exam?"
- The user asks for plug-and-play calculation workflows, textbook/slide page-number indexes, a condensed cheat sheet, mistake list, printable Word/PDF study pack, or hierarchical classification tree before an exam.

## Steps

### Phase 1: Audit Sources, Exam Format & Targets

1. List and inspect all sources in the user's Notebook (slides, textbooks, notes, homework, past exams, syllabus).
2. **Lock Exam Format First (Closed-Book vs. Open-Book)**:
   - Confirm whether the exam is closed-book or open-book, and (if open-book) what reference materials are allowed (textbooks, printed slides, custom notes, cheat sheets).
   - **Closed-book strategy**: prioritize active recall, memory hooks, and high-frequency memorization.
   - **Open-book strategy**: do **not** waste time memorizing long formulas or derivations; optimize for **problem-type recognition (看题干秒选流程)**, **plug-and-play calculation SOPs**, **fast-lookup page indexing**, and **quick sanity-check habits**.
3. Report material gaps and noise clearly so the user does not waste time:
   - Flag chapters listed in the syllabus that have no slides or homework, and confirm with the user whether they are out of scope.
   - Spot duplicate files and offer to clean them up.
   - Intercept mismatched or overly advanced external question banks from other majors or courses; tell the user explicitly why they are out of scope so they avoid unnecessary anxiety.
4. Analyze past exams and homework to establish exam targets: question types, score weights, recurring calculation templates, and chapter priority (tackle high-weight and high-ROI chapters first).
5. Save the consolidated study roadmap as a Notebook source for quick reference.

### Phase 2: Build an Adaptive SOP & Progress Checklist

1. Align the schedule to the user's actual exam date and sleep routine (such as late sleeper or early riser). Place heavy calculations in peak-focus blocks and light conceptual review in warm-up blocks.
2. Output a concrete, low-friction SOP specifying exactly which file to open, which concepts to focus on, and when to trigger AI quizzes or comparison tables. Minimizing "what should I do next?" decisions preserves energy for actual studying.
3. Maintain an interactive checklist (`TemplateWidget` checklist) and check off items as the user completes each chapter to build momentum.
4. When the user falls behind or procrastinates, do not lecture. Compress the remaining time into a realistic sprint plan and immediately offer a 5-minute zero-friction icebreaker (such as a rapid framework of the first priority chapter) to get them moving.

### Phase 3: Chapter-by-Chapter Exam-Driven Triage

Never tell the user to read thick slides or textbooks cover-to-cover. Apply an "exam-first, selective scan" loop for every chapter:

1. Provide a **PPT / Textbook Must-Know vs. Skip Table** organized by slide/textbook section titles:
   - For **closed-book**: clearly state which formulas, definitions, diagrams, and comparison points are tested (must-memorize), and which derivations, background fluff, or advanced models can be skipped.
   - For **open-book**: use a 3-tier split — **Must Drill (核心计算套路，考场会算不会卡)**, **Lookup Only (开卷现查公式/表格，标好页码即可)**, and **Skip**.
2. When the user uploads a slide screenshot or asks "do I need to know this?", give a direct verdict in sentence 1 (`"Must know"` or `"Skip"` for closed-book; `"Must drill"`, `"Lookup only"`, or `"Skip"` for open-book), then explain the core exam takeaway in plain intuition or a compact mapping table.
3. **Open-Book Plug-and-Play Workflows (无脑套题流程, when exam is open-book)**:
   - For complex multi-step calculations, compile a **"Problem Keyword -> Workflow Selector" table** plus numbered step-by-step templates (e.g., Workflow A/B/C/D) with explicit sign/unit traps and 5-second sanity checks (boundary values, zero-position checks, physical intuition).
   - For technical diagrams (block diagrams, free-body/frame sketches), provide a simple step-by-step drawing sequence and point to the exact reference figure in the slides/textbook for open-book verification.
4. For easily confused categories (multiple components, methods, or operating states), proactively synthesize a side-by-side comparison table and short memory rules.

### Phase 4: Active Recall & Targeted Mistake Logging

1. Immediately after finishing a chapter, test the user with real homework problems, past-exam questions, or close variants (for open-book exams, allow the user to test their own notes/templates during practice to expose lookup friction). Never reveal the answer upfront; include only 1 to 2 brief unit-conversion or premise reminders before they calculate.
2. Grade submitted answers constructively:
   - Validate correct steps and reasoning first.
   - Pinpoint exact failure modes (missing subtraction, forgotten factor, unit mismatch, sign/axis swap, formula mix-up, or premature rounding).
   - Provide the clean, exam-ready calculation path and a unit-check / fast verification rule.
3. Track every recurring slip the user actually makes in a persistent mistake log (saved to the Notebook) so those personal traps appear in the final pre-exam cheat sheet.

### Phase 5: Pre-Exam Wrap-Up Deliverables

1. **One-Page Pre-Exam Cheat Sheet (考前1页纸)**: Once core chapters are cleared, compile a concise sheet and save it into the Notebook for mobile review before the exam:
   - For **closed-book**: key formulas with unit/sign rules, high-frequency fill-in-the-blank and multiple-choice facts, short-answer templates, and a **Personal Red-Pen Pitfall List** drawn from the user's actual mistakes during practice.
   - For **open-book**: key formulas with unit/sign rules, calculation workflow selectors, and the **Personal Red-Pen Pitfall List** drawn from practice mistakes.
2. **Open-Book Exam Kit (when exam is open-book)**:
   - **Textbook & Slide Page-Number Map (知识点-书本页码对照表)**: Map every topic in the user's study notes to exact textbook page numbers and/or slide titles, plus recommend 4–6 sticky-tab anchors (便利贴) for the highest-frequency lookup tables/formulas.
   - **Fast-Lookup Concept Index (instead of pure question-spotting)**: Because open-book short-answer questions frequently test unexpected details or cross-chapter synthesis rather than predictable rote prompts, pair any high-yield answer skeletons with a **broad Keyword → Page/Section Fast-Lookup Index (关键词秒查表)** so the user can locate unfamiliar conceptual questions in seconds and assemble a structured answer on the spot.
   - **Print-Ready Export**: Offer to export the cheat sheet, calculation workflows, lookup index, and red-pen pitfalls as clean A4 print-ready `.docx` or `.pdf` files formatted for desk reference during the exam.
3. **Hierarchical Knowledge Tree (分类知识树)**: On request or during final consolidation, render the full syllabus as clean indented trees grouped by chapter, highlighting every testable classification dimension.
4. **Final-Hour Stop-Loss**: Remind the user to stop doing unfamiliar problems right before the exam, review only the 1-page sheet and red-pen pitfalls, and check exam essentials (calculator mode & battery, ID, pens; for open-book: ruler for diagrams, tabbed textbook, and printed cheat pack).

## Gotchas

- **Never fabricate slide or textbook page numbers**: If extracted Notebook text is garbled or lacks page numbers, state this transparently and anchor the Must-Know vs. Skip table or lookups to exact chapter/section numbers and headings (for Ctrl+F or table-of-contents lookup) rather than guessing page numbers.
- **Prioritize instructor materials over generic theory**: Always anchor scope and depth to the course's own slides, homework, and past papers rather than textbook completeness.
- **Verify math independently before grading**: Always compute numerical answers step-by-step on your own before judging whether the user's answer is right or wrong.
- **Do not over-rely on short-answer prediction for open-book exams**: Open-book conceptual questions often deliberately avoid obvious past-paper repeats; prioritize fast-lookup keyword-to-page indexing and general answer frameworks over narrow question-spotting.
- **Keep instructions concise under time pressure**: When the user is hours away from an exam, skip derivations and florid prose; lead with concrete formulas, verdicts, and direct takeaways.
