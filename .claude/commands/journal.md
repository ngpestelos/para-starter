# Journal

Quick daily journaling with automatic area routing.

## Usage

```
/journal [content]              # Routes to 1 Areas/Self/YYYYMMDD.md
/journal spouse [content]       # Routes to 1 Areas/Spouse/YYYYMMDD.md
/journal work [content]         # Routes to 1 Areas/Work/YYYYMMDD.md
/journal household [content]    # Routes to 1 Areas/Household/YYYYMMDD.md
```

## Instructions

1. Parse the first word to determine area routing (see CLAUDE.md Capture Routing table)
2. Generate today's filename: `YYYYMMDD.md`
3. Determine the target path from the routing table
4. If file exists, append with `---` separator and timestamp
5. If file doesn't exist, create it with timestamped entry
6. Format: `[HH:MM] [content]`

## Example

Input: `/journal spouse Had a great dinner tonight`

Creates or appends to `1 Areas/Spouse/20260319.md`:
```
[19:30] Had a great dinner tonight
```
