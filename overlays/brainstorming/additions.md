
## mySuperpower additions — HTML-native output

This is the HTML-native variant of brainstorming. Override the design-doc output format
**for every design doc** — the short one for a small change and the full written design
for a project. A quick, clear task, a one-file build, and a change you showed whole
write no document, and a spike brings what it taught you back into the conversation;
none of them uses the template or the gates below.

- Write the validated design as a **distinctive, self-contained HTML document** (not markdown), styled with the `frontend-design` skill, using the template at `skills/brainstorming/templates/design-doc-template.html`.
- Save to `docs/mySuperpower/specs/YYYY-MM-DD-<topic>-design.html`, rooted at the repo root (`$(git rev-parse --show-toplevel)/docs/mySuperpower/specs/...`) — never relative to the current working directory — and commit it by path as above.
- Before writing it, read `references/mysuperpower-html-design.md` (format rules, the one-measure layout and its two sign-off greps).

### Gates, in order

Run these before invoking `my-superpower:writing-plans`:

1. **Builder check (project only):** run the builder check above on the `.html`
   document and settle its three piles before anything else.
2. **Codex review (project only, ≤3 rounds):** have Codex review the spec; revise up to
   three times.
3. **Browser preview:** open the `.html` in your human partner's browser
   (Windows PowerShell `Start-Process "<path>.html"`; macOS `open`; Linux `xdg-open`).
4. **Owner sign-off — STOP here.** Surface the spec and wait for explicit acceptance.
   Do NOT auto-proceed to the plan: changes are cheaper at the spec stage than derived
   through a plan. The one exception: when they approved the design you stated in your first
   message, that approval is this sign-off. Write the document as approved, open it, and
   go on to the plan.
