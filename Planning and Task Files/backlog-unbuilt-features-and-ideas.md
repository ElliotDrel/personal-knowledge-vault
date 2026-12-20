# Unbuilt Features, Bugs and Ideas

PKV is closed. Its successor is GBrain. This file keeps the 24 open PKV items from Akiflow's Someday list, moved here on 2026-12-20 so they aren't lost when the project is archived. Wording is kept close to the originals, with typos fixed. Nothing here is planned.

## Product direction

1. **Fully finish one platform, then add others.** Order:
   - Transcript.
   - UI: a proper notes section with live Markdown, and a reworked resource page (ask Lovable for iterations).
   - Templatize.
   - AI.
2. **Create a templated system for new resources** so new resource types are easy to add.
3. **List all the AI features to add** and write an implementation plan.

## AI features

4. **AI suggestions based on my notes (the first AI feature to add).**
   - Push the user to take their own notes first, then run AI analysis.
   - The AI comments on which other notes to add and how to polish them (spelling, clarity).
   - A button runs the AI review and outputs comments.
   - Feed current unresolved comments into context so the AI doesn't repeat itself.
5. **Rework the AI comment prompt to focus on actionable insights.**
   - Bad example: "Capture the main thesis: Author evaluated 200 books on finance; only ~8 significantly impacted their financial life. Note the filtering criteria."
6. **Convert comment creation into a tool call.**
7. **AI categorization, sub-categorization and tag creation**, both on command and automatic.
   - Categories such as education and motivational; subcategories/tags such as business and love.
   - Support manual choices too.
8. **AI title generation**, both on command and automatic.
9. **Book suggestions** based on the challenge I'm currently facing, drawn from my current list, with an offer to look outside it.

## Resources and processing

10. **Add a quotes resource type.**
11. **Make short-form video its own resource type**, separate from regular videos.
12. **Rework the processing flow.**
    - After the user enters a URL, detect whether it can be auto-processed.
    - If it can, go to a processing page that shows status.
    - If it can't, say so and offer two options: create a manual resource with this URL (pre-filled as metadata) or try a new URL.
13. **Fine-tune resource storage.** Review all the data stored from videos and keep only what matters; views, for example, don't.
14. **YouTube file naming.** Check whether long-form and short-form YouTube use the same URL processing. If they don't, keep separate files; if they do, consolidate.

## Notes and comments

15. **Version history for notes.** Reference: the ChatGPT chat "Version history best practices".
16. **Bug: live note edits don't update the database**; changes only save when Save is clicked.
17. **Bug: comment text tracking.**
    - When the content is edited, a comment's selection jumps onto the new text in that area instead of following the original content (e.g. after deleting a big chunk).
    - Save the originally selected text, and decide whether a comment is stale by comparing against that original, not the updated text.

## UI and UX

18. **Rework the home page around URL input.** Put a big "Insert URL" box at the top, with "Add Manual Resource" underneath.
19. **Rework what the cards on the resource page show.**
20. **Bug: the description should be on the resource information card.** Show only the first N characters when it's long, but store the full text.
21. **Bug: the resources page reloads** every time a resource is opened in a new tab.
22. **Bug: the video URL in the page URL and in the text box are coupled.** Intended behavior:
    1. When the text box has a URL and "Process Video" is clicked, the URL is added to the page URL and processing starts.
    2. When the page URL has a URL, it fills the text box, the box is locked, and processing starts immediately.

## Engineering

23. **Switch from the CLI to MCP** and update `CLAUDE.md`.
24. **Review Codex's suggestions and make the changes.** Codex task: https://chatgpt.com/codex/tasks/task_e_68f226fb6ef0832a9fa1057db86dd3d1
