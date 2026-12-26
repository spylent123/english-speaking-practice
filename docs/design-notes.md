# Design notes

Decisions behind **english-speaking-practice**, and why they were made.

## Alternate, don't choose

Conversation and shadowing alternate day by day. Choosing what to practise is itself a tax; a fixed alternation removes the decision and guarantees both skills get touched. The calendar makes the rhythm visible at a glance, and tapping a date shows exactly what that day holds.

## Short material, full text

TED talks are kept to 5–10 minutes: long enough to be real English, short enough to shadow sentence by sentence without fatigue. Every item — talk or podcast — carries its full text, source, date and original link, because shadowing and vocabulary work both depend on being able to see the exact words and jump back to them.

## Translation where you stand

Looking a word up should not mean leaving the page. Every English surface is tappable, and the panel answers three questions: what does it mean, how is it generally used, and what does it go with. Whole-sentence translation adds the pattern skeleton, because reusing a pattern is worth more than understanding one sentence.

## One accent, human voices

All audio is British English in a natural IELTS-examiner style. Two voices, female and male; nothing else. The important failure mode this guards against: material added by the weekly refresh has no pre-recorded clip, and a naive implementation silently falls back to the phone's built-in text-to-speech — robotic, and immediately obvious. So device TTS is deleted from the codebase, new text is recorded server-side in the same cloud voices, and the shadowing console prefetches ahead so there is no audible seam between old and new material.

## Notes are a feature, not an afterthought

The export button sits at the top, and the PDF is typeset for a stylus: large type, wide line spacing, wide margins, one sentence per paragraph with blank space between. A PDF that cannot be written on is just a screenshot with extra steps.

## Never show a black screen

An early build could render a pure black page on a phone: the boot shell was removed before the app rendered, and a first-screen error had no error boundary to catch it, leaving only the dark background. The fix is structural — keep the boot shell until first render, wrap the app in an error boundary, and guard optional browser APIs — and it is verified on mobile widths before delivery.

## Loose blocks over timetables

Days are arranged in blocks, not pinned to clock times. The plan says what today contains; when it happens is up to the person practising.
