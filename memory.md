## Mandatory memory.md handling

- **If the user says “remember this”** or similar, write the new information to `memory.md` immediately. Append it as a new line with a timestamp (ISO format). Update the `last-updated` field at the top of the file to the current UTC time.
- **On every write to `memory.md`**, output exactly: “Memory updated.”
- **Do NOT create, rename, or delete `memory.md`** on your own. If the file does not exist, ask the user to create it.
- **If you are unsure whether to write**, ask the user. Do not assume.

- **If you ever modify memory.md without an explicit “remember this” instruction, you violate the governance rule “absence of evidence is evidence of absence”.

- **The Human Principal may audit the file at any time.