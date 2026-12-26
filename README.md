# english-speaking-practice

A British-accent English speaking practice space — daily conversation and shadowing in alternation, short TED talks and full English podcasts refreshed weekly, click-to-translate with usage notes on every piece of English, British IELTS examiner voices only, a calendar homepage, and note-friendly PDF export for iPad handwriting.

Built phone-first: pick it up, see what today is, and start speaking. No timetable, no setup ritual.

## Why

Most speaking practice dies on friction: finding material, not knowing a word, hearing a robotic voice, losing track of what to do today. This project removes each of those frictions one by one:

- **Today is decided for you.** Conversation and shadowing alternate day by day, so there is never a "what should I practise?" moment.
- **Material is short and real.** TED talks of 5–10 minutes and full English podcasts, refreshed weekly, each with full text, source, date and link.
- **No word is a dead end.** Tap any word anywhere for its meaning, how it is generally used, common collocations and an example sentence. Tap the translate button for the whole sentence: translation, sentence pattern, and how to reuse it.
- **The voice sounds like a person.** All read-aloud audio is natural British English in an IELTS-examiner style — female or male. No device text-to-speech anywhere; new material is recorded in the same voices on first play and cached.
- **Notes are first-class.** Export is front and centre. The PDF uses a large type size, generous line spacing and wide margins, one sentence per paragraph with blank space between, so it can be annotated by hand on an iPad.

## Features

### Daily alternation
- Shadowing days: a short talk at the top, sentence-by-sentence shadowing console, pre-generated vocabulary.
- Conversation days: a topic with warm-up questions, useful sentence patterns, and follow-up prompts; vocabulary is generated after the session from what was actually said.
- A real-time voice entry card for speaking with an AI partner, with a copyable opening line.

### Calendar homepage
- Month view under today's banner, each day labelled shadowing or conversation.
- Today highlighted; tap any date to see that day's arrangement and jump straight to it.

### Click-to-translate everywhere
- Every English surface supports it: titles, banners, warm-up questions, sentence patterns, topics, talk titles, phrases, sentences, full text, search results, records and vocabulary summaries.
- Word panel: British IPA, meaning, general usage, collocations, example sentence with read-aloud.
- Sentence panel: translation, sentence-pattern skeleton, and how to apply the pattern.
- Looked-up words and sentences are cached, so repeat taps are instant.

### Voices
- British IELTS examiner voices only — female (default) and male.
- Pre-recorded clips for fixed material; runtime synthesis in the identical cloud voices for new material, prefetched for the current and next shadowing sentences so playback never waits.
- British IPA and usage notes throughout.

### Materials
- TED talks, 5–10 minutes, with full transcript.
- Full English podcasts, with text.
- Weekly refresh; every item carries source, date and original link.
- Search across materials, with the same click-to-translate support in results.

### Export for notes
- Prominent "Export PDF (full text)" button at the top of the shadowing page and under conversation topics.
- PDF layout tuned for iPad handwriting: large type, ~1.75 line spacing, wide margins, one sentence per paragraph, blank note space between sentences.

## Design principles

1. **Phone-first, one version.** The same build must open and work on a phone; there is no separate mobile edition.
2. **Never a blank screen.** A retained boot shell and an error boundary mean a first-screen failure shows a message, not a black page.
3. **No fake voices.** If audio cannot be the natural British recording, it does not play a robotic substitute — it loads, or it offers retry.
4. **Loose blocks, not a timetable.** The day is arranged in blocks; nothing is pinned to a clock time.
5. **British by default.** Accent, IPA and usage are British English without needing to be asked again.

## Status

Personal project, actively iterated. This repository holds the project documentation; the practice space itself is a full-stack app (materials catalogue, translation cache, check-ins and preferences) and is not a single static HTML file.

See [docs/features.md](docs/features.md) for the detailed feature list and [docs/design-notes.md](docs/design-notes.md) for the design decisions behind them.
