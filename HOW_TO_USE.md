# How to Use This Template

## Quick Start

1. Click **"Use this template"** on GitHub.
2. Name your new repo after the actual project, not "project-1." Example: `outpatient-wait-time-analysis`.
3. Open `README_TEMPLATE.md`. Each section has a short comment explaining what to write, a placeholder, and a
   filled-in example. Replace the placeholder with your own content, then delete the comment and the example.
4. Rename the file to `README.md`.
5. Delete any folders in the repo you didn't use.

## Sections to Always Keep

Executive Summary, Key Takeaways, Background & Problem, Objectives & Success Metrics, Key Findings,
Recommendations, Data Privacy & Ethical Considerations, Assumptions & Limitations, Conclusion, Author.

These carry the story. Skipping any of them is the fastest way for a strong analysis to read like an
unfinished one.

## Sections You Can Delete If They Don't Apply

- **Data Model / ERD** — only needed for multi-table projects
- **Clinical / Public Health Context** — keep for anything touching patient data, disease surveillance, or
  health system performance; skip for purely financial or administrative healthcare analytics
- **Appendix: Glossary & References** — only needed if your project uses terms a general reader wouldn't know
- **queries/** folder — if you didn't use SQL
- **notebooks/** folder — if you didn't use Jupyter or R Markdown

In `Tools Used`, delete any stage that doesn't apply to your workflow. A Python-only project has no
"Visualization" row unless you built charts in Python too. An Excel-only project has no "Data storage" row
beyond the file itself.

## The Order the Sections Build On Each Other

1. **Key Takeaways** answers "what should I remember?"
2. **Key Findings** answers "what do the headline numbers say?" — this is a KPI snapshot, not individual
   insights. Pick 3–5 KPIs that represent your project's overall performance. A pharmacy project might use
   revenue, margin, and top category. A surveillance project might use case counts and reporting completeness.
   A hospital operations project might use volume, wait time, and occupancy.
3. **Dashboard / Report Walkthrough** answers "why do those numbers look this way?" — this is where individual
   questions and specific visuals belong, not in Key Findings.
4. **Recommendations** answers "what should happen next?"
5. **Conclusion** answers "what did this analysis ultimately tell us?" It closes the story. It should not
   repeat the Executive Summary, which opened it.

## Storytelling Rules for This Template

1. **Every finding leads with a number, not a build-up.** Write "wait time nearly doubled during the morning
   window" before you write "we looked into whether wait time varied by hour."
2. **Every dashboard page opens with the question it answers**, phrased the way a stakeholder would actually
   ask it, not as a chart title.
3. **Only document visuals that carry the story.** A decorative or self-explanatory chart doesn't need a full
   question-evidence-meaning breakdown.
4. **Place each visual next to the claim it supports**, not in a gallery at the end.
5. **Every recommendation traces back to a named finding**, with a suggested owner, not "management."

## Common Mistakes to Avoid

1. Leaving placeholder text like `[Your Name]` in a published README.
2. Turning Key Findings into a list of individual insights instead of a KPI snapshot.
3. Keeping empty folders, or tool rows in the Tools Used table, that don't apply to your project.
4. Skipping Data Privacy & Ethical Considerations because the data is de-identified — de-identified is a status
   worth stating, not a reason to skip the section.
5. Writing a Conclusion that just repeats the Executive Summary word for word.

If this template helped you, consider starring the repository and sharing it with another healthcare analyst
building their portfolio.
