---
title: "A checkbox in my journal became a task button: read markdown by section"
description: "My Discord task bot read every checkbox in a daily note, so a note to self could become a button and then tomorrow's task. Reading by section fixed most of it."
date: 2026-12-31
category: tech
tags: ["python", "markdown", "obsidian", "discord"]
draft: false
---

My Discord bot turns my daily task list into a message with one tap-to-tick button per task. The list lives under a `## Tasks` heading in that day's Obsidian note, and the same note is where I write about my day. In September I found the bot treated every checkbox in the file as a task, so a `- [ ]` written in the journal part of a note would show up as a task button.

The fix, on 24 September, was to read only the lines under `## Tasks`. On 31 December I ran the September 18 version of the code and the current version side by side on the Pi, against a throwaway vault in a temp folder, so I could show what each one does. The outputs below come from that run (Python 3.13.5, discord.py 2.7.1).

I could not find a real note where it happened. Today none of the 106 daily notes with a `## Tasks` section has a checkbox outside it. So this post shows the bug reproduced, not the September note itself.

## The first version matched every checkbox line in the file

A checkbox is a line that matches one regex: a `-` or `*`, then `[ ]` or `[x]`, then the text. The first version of `read_items()` ran that regex over every line of the file:

```python
ITEM_RE = re.compile(
    r"^(\s*[-*]\s+\[)([ xX])(\]\s+)(.+?)\s*$")

def read_items(path):
    """(line_no, done, text) for every checkbox line."""
    ...
    for n, line in enumerate(lines):
        m = ITEM_RE.match(line)
        if m:
            out.append((n, m.group(2) != " ", m.group(4)))
```

For a file that holds only a checklist, that is exactly right. A daily note is not only a checklist. To the regex, a checkbox in my writing looks the same as a task.

## The same note gave three items to one reader and two to the other

The test note has a `## Journal` section with one checkbox in it, then a `## Tasks` section with two tasks:

```markdown
**Tags:** #daily

## Journal
Ideas for the weekend:
- [ ] maybe repaint the shelf

## Tasks
- [ ] water plants
- [x] renew library book
```

The old reader returns all three. The current reader, asked for `## Tasks`, returns two:

```
old read_items(path):
  (4, False, 'maybe repaint the shelf')
  (7, False, 'water plants')
  (8, True, 'renew library book')
new read_items(path, '## Tasks'):
  (7, False, 'water plants')
  (8, True, 'renew library book')
```

The first number is the line's 0-based index in the file. In the bot, each of those tuples becomes a button. So the old reader would give me a button for a passing thought.

## Carry-over turned the stray checkbox into the next day's task

A wrong button is a small problem. The bigger one is that the morning carry-over used the same reader. It copies every unticked item from the most recent earlier note into the new note's `## Tasks` section. I put the test note in place as 30 December and called each version's own `ensure_today()` for 31 December:

```
checklist_old: 31 Dec ## Tasks ->
  ['- [ ] maybe repaint the shelf',
   '- [ ] water plants']
checklist_new: 31 Dec ## Tasks ->
  ['- [ ] water plants']
```

The old version moved the line out of my writing and into the task list. From then on it would be a real task in a real `## Tasks` section, so every later day would carry it forward too, until I ticked it. Both versions dropped the ticked task correctly.

## The fix reads from the heading to the next heading

The current code finds the line that is `## Tasks` once spaces are stripped, and stops at the next line that starts with one to six `#` characters and a space or tab:

```python
HEADING_RE = re.compile(r"^#{1,6}\s")

def _section_bounds(lines, heading):
    start = next((n for n, l in enumerate(lines)
                  if l.strip() == heading), None)
    if start is None:
        return 0, len(lines)
    end = next((n for n in range(start + 1, len(lines))
                if HEADING_RE.match(lines[n])),
               len(lines))
    return start + 1, end
```

`read_items()` now takes an optional section and only looks between those two line numbers. The daily list asks for `## Tasks`. The bot's other lists are standalone checklist files, so the bot skips the section step and reads them whole. If a daily note has no `## Tasks` heading, the function falls back to reading the whole file too. The same fix went into the three places that read a daily note: the message render, item removal and the carry-over.

## Reading by section still has gaps

Splitting on headings is still a guess about what the note means, and some notes break the guess. I asked the current reader for `## Tasks` in six tiny notes. Most have a task `a`. Some have a second task `b` further down, and some have a checkbox called `journal box` under `## Journal`:

```
no Tasks heading      -> ['journal box']
lowercase "## tasks"  -> ['a', 'journal box']
trailing spaces       -> ['a']
"### Later" in Tasks  -> ['a']
box in a code fence   -> ['a', 'in a code block']
"# " line in a fence  -> ['a']
```

Each line shows what the reader returned:

- **No heading, or a lowercase one:** the fallback reads the whole note, so the old leak comes back.
- **Trailing spaces on the heading:** fine, because the match strips them.
- **A sub-heading under Tasks:** it ends the section, and `b` under `### Later` disappears.
- **A code fence:** the reader does not know about fences. A checkbox inside one counts as a task, and a shell comment inside one (`# a shell comment`) looks like a heading, so the task after the fence is lost.

None of these happen in the notes the bot reads, because the bot writes the `## Tasks` section itself. The case that does fit how I write is the second line below. My notes have no `## Journal` heading at all. I write at the top, and the bot adds `## Tasks` at the end. Writing above the list is safe. Writing after it is not, because nothing closes the section:

```
box in prose above Tasks  -> ['a']
box in prose after list   -> ['a', 'call about the shelf']
```

If I ever start adding notes under the task list, I will need a heading after it, or a reader that only accepts the checkbox lines that come straight after `## Tasks`.

## Decide which part of the file is the list before reading it

The regex was never wrong. It found checkboxes, and the trouble was that it found them anywhere in the note. When one markdown file holds both your writing and a list that a program acts on, decide which part of the file is the list before you read any items. Then test the notes that break the rule: a missing heading, a code fence, and text written after the list. The cost of getting it wrong is not one stray button. It is a task that copies itself into every day after.
