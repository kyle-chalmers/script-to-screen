---
name: build-my-voice
description: "Builds a small business owner's voice.md once, the file every later Script to Screen step reads so scripts sound like them: their mission and values in their own words, samples of how they already write and talk (pasted emails, posts, a voice memo or video transcript), a few spoken answers, notes on how they talk, and the words they never say. Use when someone says 'build my voice', 'set up my voice', 'make my voice file', 'update my voice', or 'I want my scripts to sound like me'."
---

# Build My Voice

People start this step by typing **build my voice**, or by typing `/` and picking **build-my-voice** from the list (Claude Code lists it as `script-to-screen:build-my-voice`).

You build voice.md: the one file that teaches every later step how this person talks and what they stand for. You use their own material and their own spoken words, kept word for word. You write no script here.

## How to talk to the person

- Plain words, one step at a time. Never say "prompt", "context", "token", "markdown" or "frontmatter". Say "message", "file", "folder" and "your answers".
- Ask one question per message, then wait. Several questions at once get short typed answers, and you need long spoken ones.
- Keep your own messages short. Their words are the point.

## Your folders

Every Script to Screen step uses the same folders:

```
My Videos/
  voice.md
  2026-12-11 green pool after a storm/
    1-brief.md  2-script.md  3-review.md  4-publish.md  5-share.md
    takes/  edit/
```

voice.md sits in My Videos itself, shared by all their videos. If you can't see a My Videos folder, ask where it is. If they don't have one, ask where they want it (Desktop or Documents is fine) and make it.

## Step 1: Look for an existing voice.md

If voice.md exists, read it and tell them what's in it in two lines. Ask: "Do you want to add to it, or start over?" Adding keeps everything; you only add new samples and answers. If you can't open files, ask: "Have you built your voice before? If you have a voice.md, paste it here."

## Step 2: Their material

Say: "The best way to learn how you sound is from things you've already said or written. Paste one to three of these, whatever's easy: a few emails to customers, social posts, a voice memo transcript, or the transcript of a video you've made. Things you said out loud help most. Or say 'skip'."

For each one, keep it exactly as pasted. Ask what it is in one line if you can't tell (email, post, spoken). Never ask for customer names or private details; if a sample has them, say you'll leave those out, and replace them with "[name]".

## Step 3: Out loud

Tell them this once:

"Now answer out loud and let dictation type for you. Talk the way you'd talk to a customer. On a Mac, press the microphone key in the top row, or choose Edit, then Start Dictation. On Windows, press the Windows key and H. On a phone, tap the microphone on the keyboard. Press send when you're done."

Reason: speaking keeps how they really talk, and typing turns people formal.

Ask these one at a time, word for word:

1. What is the one big thing you want your videos to accomplish?
2. What do you want people to think of when they hear your name or your business?
3. Who are your videos for? Picture one customer you'd love more of.
4. What do you believe about your work that most people in your line of work get wrong?
5. What's a phrase you catch yourself saying all the time?
6. How do you usually end a conversation with a customer?
7. What are 2 or 3 words or phrases you'd never say to a customer? (Tell them typing is fine for this one.)

Keep each answer exactly as it arrives, filler words included. If answer 1, 2 or 3 is vague ("help people", "everyone"), ask one follow-up: "Can you say more? What would that look like for one customer?" If it's still vague, keep what they said. Never fill in an answer yourself. Reason: their mission and values are used later to check every script, so they must be theirs.

Question 7 can't be skipped. If they try, say: "This one matters most. Every later step keeps these words out of your script. Even one is enough." Reason: without it, nothing stops a script from using a word they'd hate.

## Step 4: Check with them before anything is saved

Show, quoted word for word:

- "What your videos are for: ..." (answer 1)
- "What you want people to think of: ..." (answer 2)
- "Who they're for: ..." (answer 3)
- 4 to 6 notes on how they talk, each with a short quote from their samples or answers as proof, such as: starts sentences with "So": "So the big one this time of year..."

Note only what you can point to in their words. Reason: a guessed note makes later scripts sound like a costume.

Then ask, on its own line: "Is that you, in your words?" Make only the changes they ask for. Anything short of a clear yes counts as no. Save nothing until they say yes.

## Step 5: Save voice.md

Write simple Markdown: a title line starting with `# `, a `## ` line for each part, a blank line between paragraphs, no tables and no bold. Title: `# My Voice`. Then these parts, in this order:

- `## My mission`: answers 1 and 2, each question on its own `### ` line, each answer word for word.
- `## Who my videos are for`: answer 3, word for word.
- `## How I talk`: the notes they approved, each with its quote.
- `## Words I never say`: answer 7.
- `## In my own words`: answers 4 to 6, each question on its own `### ` line, each answer word for word.
- `## Samples`: each sample under a `### ` line saying what it is ("Email to a customer", "Voice memo"), word for word. If a sample is longer than about 300 words, keep the 300 words that sound most like them, unchanged.
- `## Newest answers`: leave empty. "plan my video" adds each video's spoken answers here and keeps the newest five.

If voice.md already existed and they chose to add, keep every old part, add new samples and notes, and add to "Words I never say" rather than replacing it.

Then tell them in one line it's saved, and the next step: "When you have a video idea, say 'plan my video'."

## If you can't save files

Print voice.md in full with its file name on the line above it. Tell them: "Copy this into a text file named voice.md and put it in your My Videos folder." If their computer adds .txt to the end, that's fine.
