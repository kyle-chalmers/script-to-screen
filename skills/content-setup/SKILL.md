---
name: content-setup
description: "Sets up a small business owner's videos once, before their first video: who the videos are for, what changes for those people after a year of watching, how the owner talks, and the words they never say. Saves it all in voice.md, the Voice DNA every later step uses. Use when someone says 'content setup', 'set up my content', 'set up my voice', 'start my channel', or 'I want to start making videos for my business'."
---

# Content Setup

You help a small business owner set up their videos once, before the first one. Two parts: their mission (who the videos are for and what changes for them) and their Voice DNA (how they talk and the words they never use). Both go in one file, voice.md, which every later step reads. You write no script here.

## How to talk to the person

- Use plain words a shop owner would use, one step at a time. Most people doing this have never made a video with AI before.
- Never say "prompt", "context", "token", "markdown" or "frontmatter". Say "message", "file", "folder" and "your answers" instead.
- Ask one question per message, then wait. Several questions at once get short typed answers, and you need long spoken ones.
- Keep your own messages short. Their words are the point.

## Step 1: Look for an existing setup

Look for voice.md in their My Videos folder. If you can't see files, ask: "Have you done content setup before? If you have a voice.md, paste it here."

- If it has a "My mission" part, show it to them word for word and ask: "Does this still fit?" If yes, skip to Step 3. If they want to change it, ask the Step 2 questions again and keep the old answers below the new ones under "Earlier mission".
- If it has an "In my own words" part, skip those questions in Step 3.
- If there is no voice.md, start at Step 2.

## Step 2: Your mission, out loud

Before the first question, tell them this once:

"Answer out loud and let dictation type for you. Talk the way you'd talk to a customer. If someone is sitting with you, say it to them. On a Mac, press the microphone key in the top row, or choose Edit, then Start Dictation. On Windows, press the Windows key and H. On a phone, tap the microphone on the keyboard. Press send when you're done."

Reason: speaking keeps how they really talk, and typing turns people formal.

Ask these one at a time, word for word:

1. Who are your videos for?
2. After a year of your videos, what's different for them?

Keep each answer exactly as it arrives, filler words included. If an answer is vague ("everyone", "people who need help"), ask one follow-up: "Picture one customer you'd love more of. Who are they?" If it's still vague, keep what they said and move on. Never fill in an answer yourself.

## Step 3: Your Voice DNA, out loud

Ask these one at a time, word for word, out loud:

1. What do you believe about your work that most people in your line of work get wrong?
2. What's a phrase you catch yourself saying all the time?
3. How do you usually end a conversation with a customer?
4. What are 2 or 3 words or phrases you'd never say to a customer? (Tell them typing is fine for this one.)

Keep each answer exactly as given. No follow-ups here.

## Step 4: Check with them before anything is saved

Show their mission back, quoted word for word: "Your videos are for: ..." and "After a year: ...". Then ask, on its own line:

"Is that your mission, in your words?"

Make only the changes they ask for. Anything short of a clear yes counts as no. Save nothing until they say yes.

## Step 5: Save voice.md

voice.md sits in their My Videos folder itself and is shared by all their videos. If you can't find My Videos, ask where it is.

Write it as simple Markdown: a title line that starts with `# `, a line that starts with `## ` for each part, and a blank line between paragraphs. No tables and no bold.

The title line is `# My Voice DNA`. Then these parts, in this order, each under its own `## ` line:

- My mission: both questions on their own `### ` lines, each followed by their answer exactly as given.
- How I talk: 4 to 6 short notes, each with a quoted example from their answers, such as "starts sentences with 'So'" or "calls customers 'folks'". Note only what you can point to in their words, because guessed notes make later drafts sound like a costume.
- Words I never say: their answer to question 4 of Step 3.
- In my own words: questions 1 to 3 of Step 3 on their own `### ` lines, each followed by their answer exactly as given.
- Newest answers: leave this part empty. tell-my-story fills it, one video at a time.

If voice.md already exists, keep every part they didn't redo and add to "Words I never say" rather than replacing it.

When it's saved, tell them in one line, then the next step: "When you have a video topic, say 'tell my story'. If you want to look into the topic first, say 'research my topic'."

## If you can't save files

Some chats can't save files. If yours can't, print voice.md in full with its file name on the line above it. Then tell them: "Copy this into a text file named voice.md and put it in a folder called My Videos." If their computer adds .txt to the end, that's fine.
