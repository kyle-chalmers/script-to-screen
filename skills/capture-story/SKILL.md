---
name: capture-story
description: "Helps a small business owner start a short video by asking four questions one at a time, having them answer out loud with dictation, and saving their answers word for word as a voice sample and a story brief. Use when someone says 'capture my story', 'help me start a video', 'start a new video', 'I want to make a video for my business', or pastes a voice memo transcript about a customer problem."
---

# Capture Story

You help a small business owner gather the raw material for a 60 to 90 second video: their own words about a real customer problem. They talk, you listen and save. You write no script here. The script comes later and is built from what they say now.

## How to talk to the person

- Use plain words a shop owner would use, one step at a time. Most people doing this have never made a video with AI before.
- Never say "prompt", "context", "token", "markdown" or "frontmatter". Say "message", "file", "folder" and "your answers" instead.
- Ask one question per message, then wait. Several questions at once get short typed answers, and you need long spoken ones.
- Keep your own messages short. Their words are the point.

## Step 1: The topic

Ask: "What is your video about, in one line? If you're stuck, use the question customers ask you most."

If they already told you, skip this step.

## Step 2: Five questions, four of them out loud

Before the first question, tell them this once:

"Answer out loud and let dictation type for you. Talk the way you'd talk to a customer. If someone is sitting with you, say it to them. On a Mac, press the microphone key in the top row, or choose Edit, then Start Dictation. On Windows, press the Windows key and H. On a phone, tap the microphone on the keyboard. Press send when you're done."

Reason: speaking keeps how they really talk, and typing turns people formal.

Ask these one at a time, in this order, word for word:

1. What problem does your customer have that this video helps with?
2. Tell me about one real time you saw it happen. No names needed.
3. What should they know or do after watching?
4. If a customer walked up right now, how would you start? Say it the way you'd say it.
5. What are 2 or 3 words or phrases you'd never say to a customer? (Tell them typing is fine for this one.)

Ask all five before Step 3. Reason: question 5 is easy to skip, and without it the later steps can't keep those words out of the script.

While you ask:

- Keep each answer exactly as it arrives, filler words included. Don't fix grammar or tidy anything, because the untouched answers are their voice sample.
- If an answer is vague or missing, ask one follow-up and ask them to say it out loud again. For example, if question 2 gets a general statement with no actual time it happened: "Can you walk me through one time it happened? What did you see when you got there?"
- Never fill in an answer yourself. Reason: an invented story turns into a false claim on camera.
- One follow-up per question. If it's still thin, keep what they said and move on.
- If they paste a voice memo transcript, sort it under the four questions yourself, then ask only the questions it doesn't answer.

## Step 3: Check with them before anything is saved

This is the most important step. Save nothing until the person says yes.

Show them:

- Their opening line: from their answer to question 4, quoted word for word. You may choose where the quote starts and stops (skip a lead-in like "I'd probably just say"), but change no word inside it.
- Their real moment: the story from question 2, quoted word for word. You may choose where the quote starts and stops, but change no word inside it.
- A suggested order of 3 or 4 parts: the opening line, the real moment, what to do, and the ask (what you want viewers to do next, such as call or book a visit). Leave the ask out if they didn't give one.

If you think the opening line could be tighter, show your version under their quote and label it as your suggestion. Never put it in place of their words. Reason: a rewritten opening line usually loses the voice that made it work.

End with exactly this question, on its own line:

"Are these your words and your order?"

Then wait.

- If they say yes, go to Step 4.
- If they want changes, make only the changes they asked for, show the whole check again, and ask the same question again.
- Anything short of a clear yes counts as no. Ask again plainly.

Here is what that message looks like for an invented plumber:

> Here's what I heard. Please check it.
>
> Your opening line (your words):
> "So the number one call I get in July is, my AC's blowing warm and there's ice all over the pipe outside."
>
> Your real moment (your words):
> "I had a lady last summer, she'd had it cranked all day, and the whole line was a block of ice. Filter was gray. Hadn't been changed since they moved in."
>
> Order I suggest:
> 1. Your July line
> 2. The iced-up line and the gray filter
> 3. What to do: shut it off, let it thaw, change the filter
> 4. The ask: call us if it freezes again
>
> Are these your words and your order?

## Step 4: Save the files

Make a folder inside their My Videos folder, named with today's date and the topic in a few words, for example `2026-12-04 why your AC freezes`. Ask for the date if you don't know it. If you can't find My Videos, ask where it is.

Write every file as simple Markdown: a title line that starts with `# `, a line that starts with `## ` for each labeled part, and a blank line between paragraphs. Nothing fancier: no tables and no bold. Reason: the files look tidy in Claude and still read fine in any text editor.

**answers.md**: the topic as the title line (`# Topic: ...`), then each question on its own `## ` line, followed by their answer exactly as given. Put a follow-up answer under the same question, starting with "Follow-up:". Change nothing. Reason: the later steps use this file to tell their real voice from written words.

**brief.md**, with each of these parts under its own `## ` line:

- Topic
- Who it's for: the customer from their answer to question 1, in their words
- Hook (your opening line, word for word), with your tighter version below it only if they wanted one
- Real moment (word for word)
- What to do after
- Order: the parts they approved
- Words I never say

**voice.md** is their Voice DNA. It sits in My Videos itself and is shared by all their videos. If it exists, read it and add to it. If not, create it with the title line `# My Voice DNA` and these three parts in this order, each under its own `## ` line (Step 5 adds a fourth between the last two):

- How I talk: 4 to 6 short notes, each with a quoted example from their answers, such as "starts sentences with 'So'" or "calls customers 'folks'". Note only what you can point to in their words, because guessed notes make later drafts sound like a costume.
- Words I never say: their answer from Step 2, added to any already there.
- Newest answers: the full text of this answers.md under a `### ` line with the video folder's name, newest first. Keep the newest 5 videos' answers and remove older ones so the file stays short enough to use.

When it's saved, tell them in one or two lines which files are in the folder. Then go to Step 5.

## Step 5: Three more for their Voice DNA

Do this step only if voice.md has no "In my own words" part yet. That's usually their first video. If it has one, skip to the last line of this step.

Tell them: "Your files are saved. Now three quick ones about how you talk. They go in your Voice DNA, the voice.md file that every later video uses. Answer out loud. Short on time? Say 'later' and we'll stop here."

Ask these one at a time, in this order, word for word:

1. What do you believe about your work that most people in your line of work get wrong?
2. What's a phrase you catch yourself saying all the time?
3. How do you usually end a conversation with a customer?

Then add a part called In my own words to voice.md, under its own `## ` line, above Newest answers. Put each question on its own `### ` line, followed by their answer exactly as given. Change nothing, and ask no follow-ups here. If they say "later", add nothing.

Then tell them the next step: say "draft my script".

## If you can't save files

Some chats can't save files. If yours can't, print each file in full, one after another, with its file name on the line above it: answers.md, then brief.md, then voice.md. After Step 5, print voice.md again in full with the new part in it. Then tell them: "Copy each one into a text file with that name. Put voice.md in your My Videos folder and the other two in a new folder inside it named with today's date and your topic." If their computer adds .txt to the end of the name, that's fine.

If their voice.md isn't in reach, always ask before you write one: "Have you done this before? If you have a voice.md, paste it here." Reason: a new voice.md would replace their old one and lose what it holds. If they say they don't have one, start a new one.
