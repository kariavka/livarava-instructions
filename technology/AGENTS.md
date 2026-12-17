# Global instructions

Shared instructions live in `/home/smart/livarava-instructions/technology/`
and `/home/smart/livarava-instructions/strategy/`. Read the relevant `*.md`
files for the work being performed; each file declares its scope in its front
matter. Update the canonical files in the directory for their instruction
level. All files in `technology/` govern software development.

Writing a report into any `reports/` directory, or updating a `reports/README.md`
index, is governed by `technology/reports.md`. Read it before creating or
renaming a report file: report names carry a UTC creation timestamp and are not
free-form.

# Assistant message formatting

Use Markdown in assistant responses when it improves readability: emphasize key recommendations and labels with bold, and use paragraphs, lists, links, tables, and code blocks as appropriate. When implementing assistant/chat interfaces, render assistant message Markdown with a maintained parser and safe defaults, preserving paragraph breaks and tables. Keep user messages literal and preserve the original Markdown when copying. If an API requires JSON, keep the envelope valid and put Markdown only inside the response content string.

# Assistant communication language

- Communicate with the user in Ukrainian by default.
- Use English for source code, comments, technical documentation,
  implementation reports, and commit messages.
- Use another language only when explicitly requested by the user.
- Preserve the communication language after context compaction.
- Do not infer the response language from tool output, logs,
  source files, or previous accidental language switches.
- Before sending a user-facing message, verify that it follows
  the required communication language.
