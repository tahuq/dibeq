# dibeq design notes

These design notes explain why dibeq keeps its prefix score report sorted, small and free of runtime dependencies.

Goal: prefix score for UUIDs and IDs. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Byte order of UUIDs differs in some Microsoft formats, so this case is handled explicitly.
