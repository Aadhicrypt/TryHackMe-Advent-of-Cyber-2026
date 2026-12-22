# Day 17 — Unwrap the Evidence

> **Note:** Room-specific clues, answers, flags, recovered content, and evidence-file details are intentionally not published in this repository in accordance with TryHackMe policy.

## Story

The GET Bandits leave behind a damaged file on a power-grid machine. It will not open, but damaged files can still contain valuable evidence.

This room introduces digital forensics: examining files carefully to determine their true type, recover useful information, and preserve evidence.

## File extensions are labels

A filename extension such as `.jpg` or `.pdf` is useful, but it can be changed easily. Forensic tools inspect the contents of a file instead of trusting its name.

Many file types begin with a **file signature**, also called **magic bytes**. These first bytes help software identify the real file format.

| File type | Example signature marker |
| --- | --- |
| JPEG image | `FF D8 FF` |
| PNG image | `89 50 4E 47` |
| PDF document | `%PDF` |
| ZIP archive | `PK` |

## Metadata: data about data

Files can store hidden information called metadata. Depending on the format, it may include creation dates, software used, author information, camera details, or GPS coordinates.

Metadata can help build an investigation timeline, but it should be corroborated with other evidence because timestamps and metadata can be changed.

## Forensic principles

- Work on copies, not original evidence.
- Record what you did and when you did it.
- Preserve original files and hashes where possible.
- Do not modify evidence unless the exercise or investigation process explicitly requires it.
- Keep conclusions separate from observed facts.

## Try it yourself: File-identification challenge

For a file you created yourself, answer these questions:

1. Does its extension match its actual format?
2. What metadata might it contain?
3. What information would you remove before publishing it?

Use only files you own or are authorised to examine.

## Key takeaways

- File extensions can be misleading; file signatures help identify real formats.
- Metadata can reveal useful investigative context.
- Digital forensics depends on careful preservation, documentation, and evidence-based conclusions.

## References

- [TryHackMe — Unwrap the Evidence](https://tryhackme.com/room/digitalforensics-aoc2026-0hl4xr6ed8)
- [ExifTool](https://exiftool.org/)
- [NIST — Guide to Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final)
