![YT Knowledge](assets/social-preview.png)

# yt-knowledge

Turn a YouTube video into reusable source material for AI agents.

This skill extracts the best available captions with `yt-dlp` and produces a
self-contained knowledge document. The result is not a summary or a transcript:
it preserves frameworks, sequences, numbers, conditions, and author-coined terms
so another agent can use the document later without watching the video.

## What it does

- Prefers human-written captions, then original-language automatic captions.
- Organizes the document around the video's own levels, phases, or method when
  one exists.
- Keeps useful examples, figures, terminology, and precedence rules intact.
- Removes sponsors, self-promotion, greetings, and anecdotes that do not carry
  an applicable idea.
- Writes in the language of the conversation.

## Requirements

- [`yt-dlp`](https://github.com/yt-dlp/yt-dlp)
- Python 3

On macOS:

```bash
brew install yt-dlp
```

## Install

For Claude Code:

```bash
mkdir -p ~/.claude/skills/yt-knowledge
curl -sL https://raw.githubusercontent.com/chrisenprod/yt-knowledge-skill/main/SKILL.md \
  -o ~/.claude/skills/yt-knowledge/SKILL.md
```

Start a fresh session after installing it.

## Use

Share a YouTube URL and ask your agent to extract the reusable knowledge from
the video. The skill writes the result to:

```text
yt-knowledge/AUTHOR-TOPIC-KNOWLEDGE.md
```

## License

MIT

