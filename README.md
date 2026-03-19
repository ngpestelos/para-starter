# PARA Starter for Claude Code

A minimal Obsidian vault with Claude Code configured as your Second Brain's operating system.

Based on Tiago Forte's PARA method and CODE workflow from [Building a Second Brain](https://www.buildingasecondbrain.com/).

## Quick Start

1. Install [Claude Code](https://claude.ai/code)
2. Clone this repo:
   ```bash
   git clone https://github.com/ngpestelos/para-starter.git
   cd para-starter
   ```
3. Open a Claude Code session:
   ```bash
   claude
   ```
4. Try your first command:
   ```
   /journal Had my first Claude Code session today
   ```
   This creates `1 Areas/Self/YYYYMMDD.md` with your timestamped entry.

## What's Included

```
para-starter/
├── CLAUDE.md                          # Teaches Claude your vault structure
├── .claude/
│   └── commands/
│       ├── journal.md                 # Quick journaling with area routing
│       ├── slot-document.md           # Analyze and file documents by PARA
│       └── diceroll.md                # Random note for serendipitous discovery
├── 0 Projects/                        # Time-bound outcomes
├── 1 Areas/
│   └── Self/                          # Default journal location
├── 2 Resources/
│   ├── Topics/                        # Atomic notes organized by topic
│   └── Readwise/
│       └── Documents/                 # Readwise imports land here
└── 3 Archives/                        # Inactive items
```

## How It Works

`CLAUDE.md` is the key file. Claude Code reads it at the start of every session, so it already knows your vault structure, file conventions, and preferences. You don't repeat yourself across sessions.

**Commands** (in `.claude/commands/`) are slash-invoked workflows. Each `.md` file defines a reusable operation. Start with the three included, then create your own as you discover patterns in your workflow.

## Next Steps

- Add more areas to `1 Areas/` (Spouse, Work, Household)
- Create your first topic folder in `2 Resources/Topics/`
- Customize `CLAUDE.md` with your own preferences and standards
- Create new commands in `.claude/commands/` for workflows you repeat

## Learn More

This repo accompanies the article series "Building a Second Brain with Claude Code":

1. [The Setup](https://para.ngpcloud.org/basb-claude-code-setup) -- what this repo implements
2. Capture -- making capture effortless
3. Organize & Distill -- merging two CODE stages
4. Discover -- your vault as an incubation engine
5. Express -- the shipping bottleneck

## License

MIT
