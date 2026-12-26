# Features

Detailed feature list for **english-speaking-practice**.

## Home

- Masthead: "English Speaking Practice" with the tagline "Speak. Shadow."
- Today's banner: whether today is a shadowing day or a conversation day, with a tap-through to today's material.
- Month calendar under the banner:
  - Each date labelled shadowing or conversation.
  - Today highlighted.
  - Tap a date to see that day's arrangement and a jump button.
- Real-time voice entry card ("跟小S实时语音聊") with a copyable opening line for starting a live voice conversation.

## Shadowing days

- The day's talk video and sentences at the top of the page.
- Sentence-by-sentence console: current sentence, read-aloud, next/previous.
- Pre-generated vocabulary for the material, with click-to-jump back to the original sentence.
- Full transcript below, every word tappable.
- Prominent PDF export button directly under the page title.

## Conversation days

- Topic with warm-up questions.
- Useful sentence patterns for the topic.
- Follow-up prompts to keep the conversation going.
- Vocabulary generated after the session from the actual conversation, each item linked back to its original context.
- PDF export under the topic title.

## Click-to-translate

Available on all English content, including material added later:

| Surface | Word tap | Sentence/title translate |
| --- | --- | --- |
| Page titles and masthead | Yes | Yes |
| Today banner | Yes | Yes |
| Warm-up questions | Yes | Yes |
| Sentence patterns | Yes | Yes |
| Seasonal topics | Yes | Yes |
| Follow-up prompts | Yes | Yes |
| TED / podcast titles | Yes | Yes |
| Phrases and vocabulary | Yes | Yes |
| Shadowing sentences | Yes | Yes |
| Full transcript | Yes | Yes |
| Search results | Yes | Yes |
| Session records | Yes | Yes |
| Vocabulary summary | Yes | Yes |

Word panel contents:

- British IPA transcription.
- Chinese meaning.
- How the word is generally used.
- Common collocations.
- Example sentence, with British read-aloud.

Sentence panel contents:

- Whole-sentence translation.
- Sentence-pattern skeleton.
- How to reuse the pattern in your own sentences.

Translations are cached; a word or sentence looked up once opens instantly afterwards.

## Audio

- British IELTS examiner voices only: female (default) and male.
- Fixed material ships with pre-recorded clips in those voices.
- New material (for example from the weekly refresh) is synthesised server-side in the identical voices on first play, then cached.
- The shadowing console prefetches the current and next sentences, so "read this sentence" plays without waiting.
- Device text-to-speech is removed entirely. Buttons show a loading state, or a retry state on failure — never a robotic substitute voice.
- Example sentences in translation panels and vocabulary use the same British voices.

## Materials

- TED talks: 5–10 minutes, full transcript, source, date, original link.
- Podcasts: full English episodes, with text, source, date, original link.
- Weekly refresh of the catalogue.
- Search across titles and text; results support click-to-translate.

## PDF export

Designed for handwriting notes on an iPad:

- Export buttons placed prominently, not buried in menus.
- Large body type (13pt in the reference build).
- Generous line spacing (~1.75).
- Wide margins (64pt in the reference build).
- Shadowing full text: one sentence per paragraph, blank space between sentences for handwritten notes.

## Reliability

- Retained boot shell: the loading screen stays until the app has actually rendered.
- Error boundary: a first-screen error shows a message instead of a blank or black page.
- Guarded audio paths so a missing speech API can never break rendering.
- Single phone-first build; verified on mobile widths with no horizontal overflow.
