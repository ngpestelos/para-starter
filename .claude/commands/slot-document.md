# Slot Document

Analyze a document and move it to the best-fit location in your PARA vault.

## Usage

```
/slot-document [file path]
```

## Instructions

1. Read the document at the given path
2. Analyze its content to determine:
   - Is it time-bound with a deadline? → `0 Projects/`
   - Is it an ongoing responsibility? → `1 Areas/[Area]/`
   - Is it reference material or a topic of interest? → `2 Resources/Topics/[Topic]/`
   - Is it inactive or completed? → `3 Archives/`
3. Check if a matching topic folder exists in `2 Resources/Topics/`
4. If no match, suggest creating a new topic folder
5. Present the recommendation and wait for confirmation before moving
6. Use `git mv` to preserve history
