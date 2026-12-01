# bible-study

A structured directory for AI-assisted bible study homework using Claude Code and Hermes.

## Purpose

This project provides a consistent workflow for comprehensive bible study. Paste your study questions, and the AI will research scripture, provide theological commentary, cross-references, and practical applications—all formatted as markdown in organized study folders.

## Quick Start

1. Open this directory in Claude Code or Hermes
2. Paste your bible study questions or topics
3. The AI will automatically:
   - Create a dated study folder
   - Generate formatted study materials
   - Update this README with your new study

## How to Use

### Starting a New Study

Simply tell the AI what you want to study:
- "Study Ephesians 1:3-14, focusing on election and predestination"
- "Analyze Romans 8:28-39"
- "Help me understand the covenant in Genesis 15"

The AI will read `CLAUDE.md` for instructions and create a comprehensive study following the template.

### Study Output

Each study is saved in `studies/YYYY-MM-DD-topic-name/` and includes:
- `questions.md` - Your original questions formatted
- `study.md` - Comprehensive analysis with context, cross-references, theology, and application
- `notes.md` (optional) - Your personal notes and reflections

## Study Index

| Date | Passage/Topic | Status | Summary |
|------|---------------|--------|---------|
| 2026-04-21 | [Life as a Husband](studies/2026-04-21-life-as-a-husband/) | ✓ Complete | Honor as a daily posture in marriage - 10 practical ways to honor your wife |
| 2026-05-05 | [Colossians 2 — Christ Is Enough](studies/2026-05-05-colossians-2-christ-sufficient/) | ✓ Complete | Christ is the entire fullness of God — refuse Christ-plus counterfeits and walk rooted, grateful, free |
| 2026-05-19 | [Personal Reflection](studies/2026-05-19-personal-reflection/) | ✓ Complete | Six reflection questions on Christian growth, marriage, family relationships, goals, and gratitude |
| 2026-06-02 | [Colossians 3](studies/2026-06-02-colossians-3/) | ✓ Complete | Paul's blueprint for Christian living — seek things above, mortify sin, clothe yourself in Christ, live faithfully in daily callings |
| 2026-06-16 | [Jesus and Me: Tempted in the Wilderness](studies/2026-06-16-temptation-in-the-wilderness/) | ✓ Complete | Jesus' three wilderness temptations expose our own: independence from God, presumption upon God, shortcuts around God |
| 2026-06-30 | [In This World But Not of This World](studies/2026-06-30-daniel-1-in-world-not-of-world/) | ✓ Complete | Daniel's choices in Babylon teach predecision, respectful resistance, trust in God's outcomes, and faithful excellence in an empire |
| 2026-07-14 | [Ezekiel 38-39: The Prophecy Against Gog and Magog](studies/2026-07-14-ezekiel-38-39-gog-magog/) | ✓ Complete | God's dramatic intervention against a future coalition invading Israel, displaying His holiness before the nations |
| 2026-10-06 | [1 Thessalonians 1 & 2 — Faith That Becomes Visible](studies/2026-10-06-1-thessalonians-1-2/) | ✓ Complete | Faithful reputation, turning from idols, hope in Christ’s return, gospel courage, and receiving God’s Word |
| 2026-10-20 | [1 Thessalonians 4 — Walking to Please God, Waiting for the Lord](studies/2026-10-20-1-thessalonians-4/) | ✓ Complete | Holy living as God’s will, loving believers, quiet faithful work, and the Lord’s coming with the days of Noah and Lot |
| 2026-11-17 | [Body, Soul, and Spirit Sanctification](studies/2026-11-17-body-soul-spirit/) | ✓ Complete | Sanctifying the whole person (body, soul, and spirit) and walking in holiness so we are blameless at the Lord’s coming |
| 2026-12-01 | [2 Thessalonians 1 & 2 — Growing Under Pressure, Waiting for the Day of the Lord](studies/2026-12-01-2-thessalonians-1-2/) | ✓ Complete | Faith and love grow under pressure, Christ’s revelation brings relief and judgment, and rumors about the Day of the Lord should not shake us |

## Study Formats

Two templates are supported — the AI picks the right one based on your input:

- **Exegetical Study** (`templates/study-template.md`) — single passage, verse-by-verse
  deep dive with literary/historical/canonical context. Use for things like
  "Study Ephesians 1:3-14" or "Analyze Romans 8:28-39".
- **Topical / Teaching Outline** (`templates/topical-study-template.md`) — multiple
  passages clustered around a theme, with a central discussion question and
  numbered practical points. Use for men's-group or small-group outlines like
  "Life as a Husband" or "A Father's Words".

## Features

- **Two Study Formats**: Exegetical deep-dives and topical teaching outlines
- **Comprehensive Analysis**: Historical context, original languages when illuminating
- **Rigorous Answer Format**: Every question answered with 2-3 verses written in full, 2-3 Greek/Hebrew word studies, and 1 specific practical application
- **Cross-References**: Related passages that illuminate meaning
- **Theological Insights**: Key doctrines, Reformed framework, gospel-centered
- **Practical Application**: Heart-probing reflection questions and concrete (not generic) practices
- **Teaching-Outline Voice**: Preserves pastoral tone, numbered points, and pithy takeaways
- **Primary Translation**: ESV (English Standard Version)

## Answer Format

Every study question follows this structure:
1. **Question repeated** - Clear restatement before answering
2. **Comprehensive answer** - Thoughtful response to the question
3. **Biblical support** - 2-3 verses written out in full (ESV)
4. **Word studies** - 2-3 Greek or Hebrew word studies illuminating the verses
5. **Practical application** - 1 specific, concrete action (not generic advice)

## Project Structure

```
bible-study/
├── README.md              # This file - project hub and study index
├── CLAUDE.md              # AI instructions for consistent studies
├── .gitignore             # Git configuration
├── .skills/
│   └── bible-study/       # Canonical workflow skill (agentskills.io v1)
│       ├── SKILL.md
│       ├── scripts/parse_docx.py
│       └── references/    # ANSWER_FORMAT, VOICE, WORD_STUDIES, TRANSLATIONS
├── templates/
│   ├── study-template.md          # Exegetical (single passage)
│   └── topical-study-template.md  # Topical / teaching outline
└── studies/
    └── YYYY-MM-DD-topic/  # Individual study folders
        ├── questions.md   # Original input
        ├── study.md       # Study content
        └── notes.md       # Personal notes (optional)
```

## Tips

- Studies are organized chronologically by date
- Each study folder name includes a brief topic descriptor
- The AI follows Reformed theological framework
- You can add personal notes in `notes.md` without affecting the main study
- Review `CLAUDE.md` to understand the study methodology

## Getting Help

- For Claude Code help, use `/help` command
- Check `templates/study-template.md` to see the study structure
- Read `CLAUDE.md` to understand AI behavior and workflow
