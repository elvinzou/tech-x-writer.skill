# tech-x-writer

`tech-x-writer` is a Codex skill for two high-frequency writing tasks:

- read a link and turn it into a Chinese X or Twitter post
- rewrite pasted Chinese copy into a more natural tech blogger or digital gadgets blogger voice

The skill is tuned for low AI flavor. It keeps facts and intent, strips report-style phrasing, and rewrites toward a more human Chinese social voice.

## Included files

- `SKILL.md`: main skill instructions
- `references/style-guide.md`: style and anti-AI-writing guidance
- `agents/openai.yaml`: UI metadata

## Usage

Examples:

```text
Use $tech-x-writer to read this link and write a Chinese X post:
https://github.com/wshobson/agents
```

```text
Use $tech-x-writer to rewrite this draft in a more natural Chinese tech blogger voice:
...
```

## Install

Copy this folder into your Codex skills directory:

```text
$CODEX_HOME/skills/tech-x-writer
```

On Windows, this is commonly:

```text
C:\Users\<your-user>\.codex\skills\tech-x-writer
```

## Notes

- Default output is a single post, not a thread.
- The skill is optimized for Chinese social writing on X or Twitter rather than blog or WeChat article formats.
- The anti-AI-writing rules were adapted from an existing Chinese writing workflow and narrowed to short-form social content.
