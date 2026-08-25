---
name: yt-knowledge
description: Use when the user shares a YouTube URL and wants the knowledge extracted from it — "extract the knowledge from this video", "pull out what's applicable from this talk", "turn this video into material I can use later". Produces a self-contained knowledge document, agnostic to who reads it, meant to be fed back to an agent as source material.
---

# yt-knowledge

Turns a YouTube video into a reusable knowledge document.

The document is not a summary and not notes. It is **source**: material you later hand
to an agent to produce with ("write 3 posts using
ALEX-HORMOZI-GROWTH-FUNNEL-KNOWLEDGE.md"). That's why it has to be self-contained —
whoever reads it didn't watch the video and isn't going to.

## Prerequisites

```bash
command -v yt-dlp && python3 --version
```

If either is missing, print the command for the user's system and **stop**:

| System  | Command |
|---------|---------|
| macOS   | `brew install yt-dlp` |
| Windows | `pip install -U yt-dlp` (brings Python; with `winget install yt-dlp.yt-dlp` you need Python separately) |
| Linux   | `pipx install yt-dlp` |

Don't use `apt install yt-dlp`. Distros ship versions months behind and YouTube has
already broken them.

## Pipeline

Work in a temp directory. Only the document survives at the end.

```bash
TMP=$(mktemp -d)
URL="<the user's url>"
```

### 1. Metadata and available tracks

```bash
yt-dlp -J --skip-download \
  --extractor-args "youtube:player_client=ios" \
  --ignore-no-formats-error \
  "$URL" > "$TMP/meta.json"
```

`player_client=ios` skips the "confirm you're not a bot" wall that blocks the web client.
`--ignore-no-formats-error` is mandatory: the ios client only exposes image formats and
without this flag yt-dlp aborts before it ever reaches the subtitles.

The JSON is hundreds of KB because it carries every format. **Don't read it.** Let Python
parse it:

```bash
python3 - "$TMP" <<'PY'
import json, sys
tmp = sys.argv[1]
m = json.load(open(f'{tmp}/meta.json', encoding='utf-8'))
subs = {k: v for k, v in (m.get('subtitles') or {}).items() if k != 'live_chat'}
auto = m.get('automatic_captions') or {}
lang = m.get('language')

def pick():
    if lang and lang in subs:            return lang, 'manual'
    if subs:                             return sorted(subs)[0], 'manual'
    if lang:
        for c in (f'{lang}-orig', lang):
            if c in auto:                return c, 'auto'
    orig = [k for k in auto if k.endswith('-orig')]
    if orig:                             return orig[0], 'auto'
    if auto:                             return sorted(auto)[0], 'auto'
    return None, None

track, kind = pick()
print(json.dumps({
    'track': track, 'kind': kind,
    'title': m.get('title'), 'uploader': m.get('uploader'),
    'duration': m.get('duration'), 'url': m.get('webpage_url'),
    'upload_date': m.get('upload_date'),
}, ensure_ascii=False))
PY
```

Order of preference and why: **manual first**. Those are human transcription. YouTube's
automatic ASR mangles proper nouns and technical jargon — exactly what this document has
to preserve intact.

`-orig` marks the original language. Every other automatic track is machine translation
*on top of* the ASR: error on error. Always pull the original and translate while writing
the document, in a single pass.

If `track` is `null`, the video has no subtitles of any kind. Say so and stop. Don't try
to download the audio and transcribe: that's out of scope for this skill.

### 2. Download the track

```bash
yt-dlp --skip-download --write-sub --write-auto-sub \
  --sub-langs "$TRACK" --sub-format json3 \
  --extractor-args "youtube:player_client=ios" \
  --ignore-no-formats-error \
  -o "$TMP/sub.%(ext)s" "$URL"
```

### 3. Parse into running text

```bash
python3 - "$TMP" <<'PY'
import json, glob, sys
tmp = sys.argv[1]
f = glob.glob(f'{tmp}/sub.*.json3')[0]
d = json.load(open(f, encoding='utf-8'))
parts = []
for e in d.get('events', []):
    if 'segs' not in e:
        continue
    t = ''.join(s.get('utf8', '') for s in e['segs']).strip()
    if t:
        parts.append(t)
txt = ' '.join(parts)
open(f'{tmp}/transcript.txt', 'w', encoding='utf-8').write(txt)
print(f'{len(txt)} chars, {len(txt.split())} words')
PY
```

json3 and not VTT: automatic VTT is *rolling*, it repeats every line in the next block and
inflates the file ~9x. The json3 `events` come without duplication.

Size reference: 40 min ≈ 32k characters. A 3-hour podcast fits in one pass, no chunking.

### 4. Read the transcript and write the document

Read all of `$TMP/transcript.txt`. Then delete the temp directory.

## The document

Path: `yt-knowledge/AUTHOR-TOPIC-KNOWLEDGE.md` in the current directory.

Name in UPPERCASE with hyphens, ASCII, no accents:
`ALEX-HORMOZI-GROWTH-FUNNEL-KNOWLEDGE.md`. The suffix repeats the folder name on purpose —
the file travels alone to other repos and other chats, and there the name has to say what
it is.

The **topic** comes from the content, not from the video title. YouTube titles are
clickbait: they describe the hook, not the knowledge.

Language: match the conversation.

### First: does the video carry its own spine?

Before writing anything, decide whether the video has a **structure of its own** — levels,
phases, an N-step method, a sequence. If it does, that structure is the spine of the
document and everything else nests under it.

This isn't cosmetic. When the author says "there are 6 levels and you don't skip them",
**precedence is part of the knowledge**: a level 2 tactic is useless if you haven't solved
level 1. A flat list of ideas destroys that fact even while preserving every idea intact.
Whoever reads the document later will treat 20 ideas as 20 independent pieces when they
were actually a tree.

A rambling podcast or an interview has no spine. There the flat list is the right call —
don't invent a structure the author never used.

### Structure — video WITH a spine

```markdown
# <TOPIC> — <Author>

**Source:** <video title> · <channel> · <duration> · <URL>

## Central thesis

One sentence. What this video argues, the thing that orders everything else.

## <Name of the spine>

The full table or list at a glance, with each part's label.
Include the precedence rules if the author gave them.

### 1. <Verb-first label>

**Where you are:** the symptom that places you in this part.

What it claims and why. The tactics, examples, and numbers for *this* part go in here,
not in a separate section.

### 2. ...

## <Standalone sections>

Only what doesn't fit inside any part of the spine.

## Numbers cited
## What the author rejects
```

### Structure — video WITHOUT a spine

```markdown
# <TOPIC> — <Author>

**Source:** <video title> · <channel> · <duration> · <URL>

## Central thesis

## Ideas

### 1. <Verb-first label>

What it claims. Why they argue it. When it applies and when it doesn't.
The concrete example or number they used to defend it.

## Named frameworks

Dry index: name → its steps. No re-explaining what's already above.

## Numbers cited

Figures, timelines, prices, rates. With the context that makes them readable.

## What the author rejects

What they explicitly reject and their reason.
```

Empty sections get dropped. If the video names no framework, don't write "Named
frameworks: none".

### Writing rules

**Self-contained.** No "as explained at minute 12" and no "the example from earlier".
The reader doesn't have the video next to them.

**Agnostic.** Everything that isn't applicable knowledge falls away: sponsors,
self-promo, "subscribe", greetings, anecdotes that don't hold up an idea, references to
other videos on the channel. If the author tells a personal story *to* prove a point, keep
the point and the fact that proves it, not the whole story.

**Faithful plus minimal context.** What the video said goes in. You can add just enough
for it to make sense without having watched — define a term the speaker assumes, say what
a tool they mention in passing is — and nothing more. Don't correct the author, don't fill
in what's missing, don't flag what's outdated. Once the document mixes two voices, it
stops working as source.

**No fixed length.** A 10-minute video with one idea gives a short document. That's fine.
Nothing goes in to fill a section.

**Preserve what's applicable.** Numbers, sequences, conditions, proper names of frameworks
and tools: verbatim. It's the first thing a summary kills and the only thing that makes
the document useful later.

**Verb-first labels, not symptoms.** Each idea is titled with what you have to *do* or
with the concept that names it — never with the problem it solves. "Create content from
your own perspective", not "Invisible: nobody knows you". The symptom places you once; the
instruction gets used every time, and it's what an agent can execute later.

**Author-coined terms: verbatim.** If they named something — `packaging`, `bridge`,
`quote flip method` — that name stays in its original language and gets glossed next to
it. Translating it destroys the label the idea circulates under.

**Zero duplication.** If something is already explained inside an idea, the sections below
reference it, they don't argue it again. Closing sections are index and extract, not a
second pass over the document.

## When something fails

**`HTTP Error 429: Too Many Requests`** — shows up as a warning and extraction usually
continues anyway. If it really cuts off, wait a few minutes.

**Extraction fails with another error** — update yt-dlp before touching the flags.
YouTube breaks yt-dlp every few weeks and it's the cause of 90% of failures:

```bash
brew upgrade yt-dlp   # or: pip install -U yt-dlp
```

**`track` is null** — the video has no subtitles. Say it in one line. There's no
workaround inside this skill.

**PO Token or impersonation warning** — noise. The subtitles download fine.
