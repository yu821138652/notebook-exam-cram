---
name: notebook-exam-cram
description: Exam-oriented rapid revision workflow combining Gemini with Gemini Notebook (NotebookLM). Use when the user is preparing or cramming for an exam (备考, 期末突击, 闭卷复习) with course materials in a Notebook (PPT slides, lecture notes, homework, past exams), or asks to plan revision, triage slides (哪些必看/哪些跳过), practice problems, track mistakes, or generate a pre-exam cheat sheet (考前1页纸) and knowledge tree (分类知识树).
---

# notebook-exam-cram

A structured, exam-oriented cramming workflow that turns a Gemini Notebook full of course materials into a high-yield study plan, chapter triage guide, active-recall drill engine, and pre-exam cheat sheet.

## When to Use

- The user wants to prepare or cram for a midterm, final, or closed-book exam using uploaded course materials in a Notebook.
- The user asks how to review efficiently, wants a concrete step-by-step study schedule, or struggles with procrastination before an exam.
- The user sends PPT slides, screenshots, or homework problems and asks "do I need to memorize this?" or "how do I solve this for the exam?"
- The user asks for a condensed cheat sheet, mistake list, or hierarchical classification tree before an exam.

## Steps

### Phase 1: Audit Sources & Lock Exam Targets

1. List and inspect all sources in the user's Notebook (slides, textbooks, notes, homework, past exams, syllabus).
2. Report material gaps and noise clearly so the user does not waste time:

   - Flag chapters listed in the syllabus that have no slides or homework, and confirm with the user whether they are out of scope.
   - Spot duplicate files and offer to clean them up.
   - Intercept mismatched or overly advanced external question banks from other majors or courses; tell the user explicitly why they are out of scope so they avoid unnecessary anxiety.

3. Analyze past exams and homework to establish exam targets: question types, score weights, recurring calculation templates, and chapter priority (tackle high-weight and high-ROI chapters first).
4. Save the consolidated study roadmap as a Notebook source for quick reference.

### Phase 2: Build an Adaptive SOP & Progress Checklist

1. Align the schedule to the user's actual exam date and sleep routine (such as late sleeper or early riser). Place heavy calculations in peak-focus blocks and light conceptual review in warm-up blocks.
2. Output a concrete, low-friction SOP specifying exactly which file to open, which concepts to focus on, and when to trigger AI quizzes or comparison tables. Minimizing "what should I do next?" decisions preserves energy for actual studying.
3. Maintain an interactive checklist (`TemplateWidget` checklist) and check off items as the user completes each chapter to build momentum.
4. When the user falls behind or procrastinates, do not lecture. Compress the remaining time into a realistic sprint plan and immediately offer a 5-minute zero-friction icebreaker (such as a rapid framework of the first priority chapter) to get them moving.

### Phase 3: Chapter-by-Chapter Exam-Driven Triage

Never tell the user to read thick slides or textbooks cover-to-cover. Apply an "exam-first, selective scan" loop for every chapter:

1. Provide a **PPT Must-Know vs. Skip Table** organized by slide section titles. Clearly state which formulas, definitions, diagrams, and comparison points are tested, and which derivations, background fluff, or advanced models can be skipped.
2. When the user uploads a slide screenshot or asks "do I need to know this?", give a direct verdict in sentence 1 ("Must know" or "Skip"), then explain the core exam takeaway in plain intuition or a compact mapping table.
3. For easily confused categories (multiple components, methods, or operating states), proactively synthesize a side-by-side comparison table and short memory rules.

### Phase 4: Active Recall & Targeted Mistake Logging

1. Immediately after finishing a chapter, test the user with real homework problems, past-exam questions, or close variants. Never reveal the answer upfront; include only 1 to 2 brief unit-conversion or premise reminders before they calculate.
2. Grade submitted answers constructively:

   - Validate correct steps and reasoning first.
   - Pinpoint exact failure modes (missing subtraction, forgotten factor, unit mismatch, formula mix-up, or premature rounding).
   - Provide the clean, exam-ready calculation path and unit-check rule.

3. Track every recurring slip the user actually makes so those personal traps appear in the final pre-exam cheat sheet.

### Phase 5: Pre-Exam Wrap-Up Deliverables

1. **One-Page Pre-Exam Cheat Sheet (考前1页纸)**: Once core chapters are cleared, compile a concise sheet containing key formulas with unit rules, high-frequency fill-in-the-blank and multiple-choice facts, short-answer templates, and a **Personal Red-Pen Pitfall List** drawn from the user's actual mistakes during practice. Save this sheet into the Notebook for mobile review before the exam.
2. **Hierarchical Knowledge Tree (分类知识树)**: On request or during final consolidation, render the full syllabus as clean indented trees grouped by chapter, highlighting every testable classification dimension.
3. **Final-Hour Stop-Loss**: Remind the user to stop doing unfamiliar problems right before the exam, review only the 1-page sheet and red-pen pitfalls, and check exam essentials (calculator, ID, pens).

## Gotchas

- **Never fabricate slide page numbers**: If extracted Notebook text does not include slide numbers, state this transparently and anchor the Must-Know vs. Skip table to exact section numbers/headings so the user can use Ctrl+F.
- **Prioritize instructor materials over generic theory**: Always anchor scope and depth to the course's own slides, homework, and past papers rather than textbook completeness.
- **Verify math independently before grading**: Always compute numerical answers step-by-step on your own before judging whether the user's answer is right or wrong.
- **Keep instructions concise under time pressure**: When the user is hours away from an exam, skip derivations and florid prose; lead with concrete formulas, verdicts, and direct takeaways.
