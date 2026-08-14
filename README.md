# requests-from-meetings-skill

The portable home of the `requests-from-meetings` agent skill — a doctrine for
parsing meeting recordings into precise feature-request documents, and the
mechanical verifier that keeps those documents honest.

The skill turns a folder of meeting recordings into one HTML page per meeting
under `requests-from-meetings/` in the consuming repository. Each page records
every explicit request, observed pain point, and demonstrated workflow the
meeting produced — tied to timestamps, quoted verbatim in the speaker's own
language with an English translation, and illustrated with annotated frames of
what was on screen at the time. The pages are records, not commitments: nothing
in them implies the requests will be built.

Two sources feed every page. Whisper transcripts carry the words — every quote
is verbatim from a pinned `ggml-large-v3` decode of the recording itself. The
meeting's Gemini notes carry the people and the clock — who spoke, and the
timeline every entry and frame is cited in. `verify.py` holds the finished
document to both: every quote fragment must be literal, spoken by the person it
credits, unbroken where it claims to be unbroken, and found where its timestamp
says it was said. A clean run is the ship gate.

## Installing the skill

`skill/` is the skill. Copy it in as `requests-from-meetings/` under whichever
skills directory it should live in, replacing any earlier copy rather than
merging into it. Pick one destination:

```sh
# The project: committed with the repo, for everyone who clones it
rm -rf /path/to/project/.claude/skills/requests-from-meetings
mkdir -p /path/to/project/.claude/skills
cp -R skill /path/to/project/.claude/skills/requests-from-meetings

# The reader: every project they open
rm -rf ~/.claude/skills/requests-from-meetings
mkdir -p ~/.claude/skills
cp -R skill ~/.claude/skills/requests-from-meetings

# A plugin: shipped in the plugin's own skills directory
rm -rf /path/to/plugin/skills/requests-from-meetings
mkdir -p /path/to/plugin/skills
cp -R skill /path/to/plugin/skills/requests-from-meetings
```

The first-run copy behaves identically from all three: the skill reads its own
location from `${CLAUDE_SKILL_DIR}` and finds its files wherever it was installed
from. Two things do follow the choice. A plugin namespaces the invocation as
`<plugin>:requests-from-meetings`. And a lesson the method learns is edited into
`SKILL.md` in the meeting's own PR only when the skill lives inside the consuming
repo — from the other two it is carried upstream instead.

`skill/requests-from-meetings/` is the consuming-repo half. The first time the
skill runs in a project it copies that folder in as `requests-from-meetings/` —
the verifier, the shared stylesheet, a starter stakeholders file, and a rollup
index that reads well with zero meetings parsed. Meeting pages accumulate
beside them, one folder per meeting, one PR per meeting.

## A worked example

`examples/` is a fictional consuming repo's `requests-from-meetings/` folder with two
meetings parsed: Editorial Faro, a small Mexico City publisher reviewing its catalog
tool. The publisher, its people, and every quote are invented; the frames are real
screenshots of the Spanish Wikipedia (article text CC BY-SA 4.0), standing in for
whatever a meeting's shared screen would show. Between them the two pages exercise
most of the doctrine: the three entry labels, verbatim Spanish quotes with English
translations, transcription mangles resolved in brackets, annotated frames with rings,
badges and chips, the fixed five-point *Reading this record* note, a
speaker-conflation caveat, an orphan recording part, and a cross-meeting link.

Browse the hosted copy — [the rollup](https://seasonedcc.github.io/requests-from-meetings-skill/examples/),
[May 12](https://seasonedcc.github.io/requests-from-meetings-skill/examples/2026-05-12-catalog-review/),
[May 19](https://seasonedcc.github.io/requests-from-meetings-skill/examples/2026-05-19-catalog-review/) —
or open `examples/index.html` locally.

## Project principles

The skill stays free of house doctrine. Anything a repo needs to settle once —
the meetings' source language, how worktrees and branches are provisioned,
which repo gates a meeting PR runs, rulings its own meetings have taught — goes
in `requests-from-meetings/project-principles.md` in the consuming repo. The
skill reads it at the start of every parse, so a repo's standing decisions bind
every session without being restated.

## What `verify.py` guarantees

Python 3 with the standard library only — there is nothing to install.

```sh
python3 requests-from-meetings/verify.py 2026-08-05-software-review   # or --all
```

- **Every transcript is the one that was parsed.** Each source file is
  re-hashed against `meeting.json` before a single quote is trusted, and a
  Whisper decode that degenerated into a loop fails setup outright.
- **Every quote is literal.** Each verbatim fragment must appear in the
  transcript that covers the moment it cites — the part's own Whisper VTT
  where one exists, the notes everywhere else — with the transcript's own
  casing and punctuation.
- **No silent stitching.** The notes are read as a stream of speaker turns and
  a VTT as runs of unbroken speech, never as one flat blob, so a quote welded
  together across a turn, a backchannel, or a pause fails unless it marks the
  join with `…` or `[…]`.
- **The cite is where the quote starts.** A timestamp must resolve to the
  block or cue that actually holds the quote's first fragment, and later
  fragments must run forward from it.
- **A speaker is a speaker the notes heard.** A quote lifted from a Whisper
  transcript is credited to someone the notes have speaking within a minute of
  that moment.
- **The document agrees with itself.** The entry count matches everywhere it
  is stated, every relative link and anchor resolves, and every quote carries
  a translation.

It exits `0` when clean, `1` with findings, and `2` when the run is not set up
to be checked.

The verifier proves the quotes are real; it cannot see what a record missed or
what a caption asserts about pixels. The skill pairs it with a five-pass,
fresh-context audit before any meeting ships — the doctrine in
`skill/SKILL.md` has the whole method.

## Requirements

The parsing pipeline shells out to `ffmpeg`/`ffprobe` and to `whisper-cli`
(whisper.cpp) with two models pinned by sha256 — `ggml-large-v3` for
transcription and `ggml-silero-v5.1.2` for the voice-activity fallback when a
decode loops. The verifier itself needs only Python 3.

## License

[MIT](LICENSE)
