---
title: "Giving faster-whisper the lyrics fixed my words and moved my word timings"
description: "With the lyrics as initial_prompt, faster-whisper matched 48 of 50 sung words instead of 30. But the first word after each pause started up to 3.8 s early, so I kept both runs."
date: 2026-12-26
category: tech
tags: ["whisper", "speech-to-text", "python", "raspberry-pi"]
draft: false
---

faster-whisper can return a start and end time for every word it hears. It also takes an `initial_prompt`, a piece of text that nudges it towards the words you expect. In September I used both on my Raspberry Pi 5 to time an on-screen lyric layer for a music edit: each word had to appear when it was sung. The prompt fixed the words. It also moved the start of the first word after each pause back by up to 3.8 seconds.

The job ran on the first 77 seconds of the song, with these settings (from the project's `words.py`):

```
WhisperModel('small.en', device='cpu',
             compute_type='int8',
             cpu_threads=4)
transcribe(wav, word_timestamps=True,
           vad_filter=False, beam_size=5,
           initial_prompt=prompt)
```

`prompt` was the first 80 words of the official lyrics, or `None` for a plain run. Today I re-ran both versions with the same settings: faster-whisper 1.2.1, CTranslate2 4.8.2, about 50 seconds per run on the Pi. The words came out identical to the September files, and no timing moved by more than 0.6 s.

To score each run, I lined its words up against the lyrics. 50 lyric words fall inside those 77 seconds:

```
run          exact matches
no prompt    30 of 50
prompt       48 of 50
```

So the prompt did what it is for. I'm not showing the lyrics or naming the song, because they are someone else's work. The timing numbers below are all whisper's own output.

## The prompted run swallowed the pauses

The plain run left gaps where the singer breathes: from 40.90 s to 44.34 s, and from 50.74 s to 54.48 s. The prompted run has neither gap. The first word after each pause starts where the previous word ended, and then lasts for seconds.

I flagged every word after the vocals start (32 s) that lasts longer than 1.6 s. The plain run has none. The prompted run has three:

```
prompted     plain        early by
40.90-44.96  44.34-45.26  3.44 s
50.64-55.28  54.48-55.28  3.84 s
63.96-65.88  64.56-65.84  0.60 s
```

The end times stay within 0.3 s of each other. The starts moved by seconds. For a lyric layer, the start is the time that matters: a word starting at 40.90 would show up on screen 3.4 seconds before it is sung.

I don't know why the prompt does this. faster-whisper's docs say word times come from "the cross-attention pattern and dynamic time warping". I haven't looked inside that process to see how the prompt changes it. All of this is one song and one model, `small.en`.

## Both runs make things up in the intro

Nobody sings in the first 33 seconds of the song, and neither run leaves that stretch empty. The plain run hears four words, the classic whisper hallucination:

```
Thank       13.14-14.54
you         14.54-14.54
for         14.54-29.98
watching.   29.98-29.98
```

The prompted run is worse. It puts 30 words in the intro, and every one of them is a lyric word. 13 of them in a row are copied straight from the prompt. 29 of the 30 are zero-length and stacked at 29.98 s. The prompt leaks into the silence.

The lyric layer already threw away everything before 32 s for this reason, so neither version reached the screen.

## The fix: run it twice

I kept the plain run as `words-noprompt.json` and the prompted run as `words.json`. Each one is used for what it does well:

- **Text** comes from the lyrics themselves, lined up against the prompted run, since that run's words match the lyrics best. The aligner uses Python's `difflib.SequenceMatcher` opcodes: `equal` words take the recognised word's time, a `replace` run spreads its lyric words over the recognised span, and a `delete` (a lyric word nothing was heard for) is kept only when it sits in a gap under 1 s.
- **Start times** of stretched words come from the plain run. If a prompted word lasts more than 1.6 s, it takes the start of the plain-run word whose end is within 0.35 s of its own end.

Run against today's files, that rule moves exactly the three starts from the table:

```
40.90 -> 44.34
50.64 -> 54.48
63.96 -> 64.56
```

The second run cost about 50 seconds on the Pi, which is cheap next to a lyric showing up 4 seconds early.

## The docs say "first window"

The `WhisperModel.transcribe` docstring in 1.2.1 describes `initial_prompt` as a "prompt for the first window". Whisper works through audio in windows of up to 30 seconds, so 77 seconds takes at least three. But the code adds the prompt's tokens to the start of the running token history (`transcribe.py` lines 1143-1147). Each later window is given that history as its prompt (line 1187), as long as `condition_on_previous_text` is on, which is the default. So I wouldn't count on the prompt affecting only the first 30 seconds. My three stretched words all start after the first 40 seconds, so the first window doesn't cover them.

## What I don't know

- **Why the starts move.** I didn't test the cause, only the effect.
- **How general it is.** I tested one song, one model and one prompt. I haven't tried speech, other model sizes or `vad_filter=True`.
- **The broken version on screen.** The lyric render was made with the repair already in place, so I never watched a word appear 3.4 s early. That number comes from the timings.

## Where I learned this

- faster-whisper 1.2.1 source, `transcribe.py`: the `initial_prompt` and `word_timestamps` docstrings, and the prompt-token handling at lines 1143-1147 and 1187.
- My September project notes, `words.py` and the two saved word files.
- Today's re-run of both versions, plus the alignment and repair scripts run against the new output.
