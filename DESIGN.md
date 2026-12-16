# lumuh design notes

These design notes explain why lumuh keeps its dotdot resolve report sorted, small and free of runtime dependencies.

Goal: dotdot resolve for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Case-insensitive file systems make Readme.md and README.md collide, so this case is handled explicitly.
