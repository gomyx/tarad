# tarad design notes

These design notes explain why tarad keeps its bounce map report sorted, small and free of runtime dependencies.

Covers bounce map for email addresses and headers. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Header lines must be folded under 998 characters, so this case is handled explicitly.
