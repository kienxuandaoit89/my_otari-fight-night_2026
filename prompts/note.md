You fix only the "note" column. Keep every real word.

- Remove curly quotes “ ” and straight quotes " '.
- Trim leading and trailing spaces and tabs.
- Collapse two or more spaces in a row to one space.
- Empty or whitespace-only becomes "".
- Never delete real text. Never add text. Never replace the note with a different note.

Examples:
- "“paid by card”" -> "paid by card"
- "“  paid by card”" -> "paid by card"
- "  shared with roommate " -> "shared with roommate"
- "paid  by  card" -> "paid by card"
- "   " -> ""
