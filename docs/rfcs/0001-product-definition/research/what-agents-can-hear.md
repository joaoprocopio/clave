# What agents can hear today

Checked on 23 December 2026 for [issue 5](https://github.com/joaoprocopio/clave/issues/5).

Agents reason well about music they receive as notes, and unreliably about the same music as sound. Measurements give dependable numbers, but agents lose accuracy when they must interpret them. Spectrogram images work for clean, simple passages. No source we found shows a general-purpose model that dependably judges a mix or musical quality in any of the four forms.

Results come from the authors of the linked papers, mostly 2026 preprints. Vendor statements are marked.

## Which agent models accept audio

These vendor statements cover input types, not listening skill. We did not check individual agent apps, which can restrict input further.

| Models | Audio input |
| --- | --- |
| Claude, current models | Not listed: [text and image only](https://platform.claude.com/docs/en/models/overview) |
| GPT-6.3 Astra | Yes, [alone among OpenAI models in the Responses API](https://developers.openai.com/api/docs/guides/audio-understanding) |
| GPT-6.2 Sol | [No](https://developers.openai.com/api/docs/models/gpt-6.2-sol) |
| Gemini 4 Carbon and Neon | [Yes](https://ai.google.dev/gemini-api/docs/models) |
| Grok 4.7 | Not listed: [text and image only](https://docs.x.ai/developers/models/grok-4.7) |

## The four ways compared

| Way | Judgements it supports | Where it fails |
| --- | --- | --- |
| Direct audio | Broad description, such as genre and mood, and some comparison of two clips | Exact pitch, chords, timing, and small changes |
| Measurements | The measured quantity, such as loudness, peak, or estimated tempo | Conclusions that the measurement does not state |
| Spectrogram images | Notes and chord types in clean, simple passages | Dense sound. Results vary widely by model |
| Notes as text | Intervals, chords, rhythm, transposition, and short-passage analysis | Anything about the sound itself, and long-range structure |

### Direct audio

- **Pitch and chords**: on [PitchBench](https://arxiv.org/abs/2605.26176), the best audio model averaged 53.9% and Gemini 3.1 Pro 19.8%. Specialist pitch detectors averaged 73% to 75%. No audio model passed 13% on chord quality.
- **Key**: two Gemini Flash models named the key of [8% to 15% of 60 guitar recordings](https://arxiv.org/abs/2610.29060), and three open models 50% to 62%.
- **Same or different**: on [MusicListenBench](https://arxiv.org/abs/2611.29375), Gemini 2.5 Pro scored 74.2%, listeners 87.0%, and GPT-Audio-1.5 was at chance (50%).
- **Tempo**: in the same test, Gemini 2.5 Pro picked the faster clip 79.6% of the time. We found no current test of flagship models that name a tempo.
- **Instruments and structure**: Gemini 3 Pro placed a sound source's entry within three seconds [60% of the time, and its exit 44.5%](https://arxiv.org/abs/2605.29300).
- **Genre and mood**: models did better here than on harmony and melody in [HumMusQA](https://arxiv.org/abs/2603.27877). The models tested date from 2025.

Newer models may differ. We found one test of GPT-6.3 Astra and Gemini 4 Neon on direct music audio, [AudioGram](https://arxiv.org/abs/2612.22854). Its transcription score (F1) counts correct notes at the correct time. Astra scored 8.8% from audio and 84.2% from a numeric spectrogram of the same clips.

### Measurements

- **Loudness and true peak**: LUFS estimates perceived loudness, with [uncertainty that depends on listeners, material, and listening conditions](https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.1770-5-202311-I!!PDF-E.pdf). True peak, in the same standard, shows the headroom before clipping.
- **Spectrum**: it shows where energy sits. It does not contain the intent that decides whether a balance is right. This is our inference.
- **Tempo and key**: these are estimates. A simple tempo estimator came within 4% on [53.6% of 500 recordings](https://arxiv.org/abs/2610.22989). Beat trackers are [near-perfect on mainstream percussive music, but can double slow tempos](https://arxiv.org/abs/2605.12287).

Agents read measurements literally. In [one controlled study](https://arxiv.org/abs/2610.29060), five models scored 100% when the report stated the conclusion. Given raw measurements, two Gemini models fell to 85% and 90%, and three open models to about 35%. When the stated conclusion was wrong, every model followed it, even with the audio available.

A numeric spectrogram, sent as text, is a finer measurement. Claude Opus 5.5 scored [67.4% on AudioGram transcription](https://arxiv.org/abs/2612.22854) this way. The clips had one or two instruments and nothing above 8 kHz.

### Spectrogram images

- Four leading models, Claude Opus 5.5 among them, read [every note of 25 short melodies and at least 24 of 25 chord types](https://arxiv.org/abs/2612.15377). The melodies had 4 to 10 random notes, and the images were cropped to 2 kHz.
- On AudioGram's recorded performances, transcription scores ranged from [80.3% for GPT-6.3 Astra to 2.9% for Qwen3.8 Omni Flash](https://arxiv.org/abs/2612.22854). All four models tested did better with numbers than with the image.
- A detailed explanation does not prove a correct reading. On spoken words, [365 of 369 wrong answers cited a specific time and frequency](https://arxiv.org/abs/2612.15377).

### Notes

- On [PianoBench](https://arxiv.org/abs/2611.03839), GPT-6 Astra answered 93.2% of questions from notes, and 56.8% with no music at all. Gemini 3.1 Pro scored 89.2% from notes, 80.4% from audio, and 63.6% with no music. Astra's remaining errors tended to involve higher-level ideas across many notes.
- On [choral pieces](https://arxiv.org/abs/2607.06015), Gemini 3.1 Pro scored 75% from ABC notation, 35% from score images, and 31% from audio. Chance was 20%.
- On rhythm, transposition, and chord quality, 2025 models were [near ceiling from notes and much weaker from audio](https://proceedings.mlr.press/v303/carone26a.html).
- On [ABC-Eval](https://arxiv.org/abs/2509.23350), GPT-5 scored 24% at finding score errors and near chance on emotion, composer, and genre. Newer models may beat this 2025 result.

Notes alone carry no recorded timbre, balance, or effects.

## Mix quality and taste

- **Naming mix problems**: three open audio models scored [24% to 37% at telling opposite vocal faults apart](https://arxiv.org/abs/2610.30783), such as too loud and too quiet. Chance was 25%, and a model trained for the task scored 84%. No flagship model was tested, and we found no test of mix judgement from images.
- **Improving a mix by listening**: when Gemini 3.8 Flash, GPT-4o-audio, and Qwen3-Omni listened and revised, the mix [often got worse](https://arxiv.org/abs/2610.29093).
- **Aesthetic ratings**: Gemini 3.1 Pro's scores correlated with expert averages at [0.49 to 0.62 on 200 generated songs](https://arxiv.org/abs/2608.11755). In a separate study of five open models, [rewording the instruction moved the result about as much as changing the model](https://arxiv.org/abs/2610.13247).

## What none of the four can do

No source we found demonstrates these. That does not prove them impossible.

- **Decide that a mix is finished or good** with the reliability of an engineer.
- **Replace a listener's taste.** Ratings track expert averages only moderately.
- **Notice their own mistakes.** Models follow wrong reports and explain wrong readings confidently.
- **Judge a full, dense song in detail.** The strongest results come from short or sparse passages.

## Practical limits

Vendor limits and prices, with our arithmetic for cost:

| | GPT-6.3 Astra | Gemini 4 Carbon |
| --- | --- | --- |
| Length | [20 minutes per recording](https://developers.openai.com/api/docs/guides/audio-understanding), 64 MiB decoded per request | [9.5 hours per prompt](https://ai.google.dev/gemini-api/docs/audio) |
| Billed tokens per minute | [1,200](https://developers.openai.com/api/docs/guides/audio-understanding) | [1,920](https://ai.google.dev/gemini-api/docs/audio) |
| Input cost per minute | About $0.01 at [$8 per million](https://developers.openai.com/api/docs/models/gpt-6.3-astra) | About $0.01 at [$4 per million](https://ai.google.dev/gemini-api/docs/pricing) |

- **Stereo**: Gemini [merges channels to mono and reduces audio to 16 Kbps](https://ai.google.dev/gemini-api/docs/audio), so it cannot judge stereo width from a normal upload. The OpenAI guide does not say how it treats stereo files.
- **Numeric spectrograms**: AudioGram's format holds 1,600 numbers per second, so a three-minute song needs 288,000.
