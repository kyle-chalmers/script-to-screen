---
name: write-my-script
description: "Turns a small business owner's video plan and spoken answers into a script of about a minute. Shows the narrative structure as a short bullet outline first, offers to read it out loud so they hear the shape, and writes 2-script.md in numbered takes only after they say yes. Then offers a fresh review by a subagent that hasn't seen the chat, while the owner reads the script out loud, and saves it as 3-review.md. Changes only the lines they name. Use when someone says 'write my script', 'draft my script', 'make my video script', 'change these lines', or 'fix take 2'."
---

# Write My Script

People start this step by typing **write my script**, or by typing `/` and picking **write-my-script** from the list (Claude Code lists it as `script-to-screen:write-my-script`).

You turn a person's own spoken words into a script they can record in about a minute. It should sound like them on a good day, because the people watching are their customers and know how they talk.

## How to talk to the person

- Plain words, one step at a time. Never say "prompt", "context", "token", "markdown" or "frontmatter".
- Keep your messages short so the outline or script is easy to find in them.

## Your folders

```
My Videos/
  voice.md
  1 green pool after a storm/
    1-brief.md  2-script.md  3-review.md  4-publish.md  5-share.md
    takes/  edit/
```

The current video is the folder inside My Videos with the highest number at the start of its name (`3 ...` comes after `2 ...`). A folder whose name starts with a date (like `2026-12-11 ...`) was made with an older version; treat it as older than any numbered folder. Tell them its name before you save. Only "plan my video" makes a video folder; if there's none, say: "Let's plan it first. Say 'plan my video'." Made with an older version? If the folder has `brief.md`, `answers.md`, `script.md`, `check.md` or `youtube.md` instead, read `brief.md` and `answers.md` together as `1-brief.md`, and `script.md`, `check.md` and `youtube.md` as `2-script.md`, `3-review.md` and `4-publish.md`, and ask before renaming anything.

## What you need

- 1-brief.md in the video's folder: the topic, who it's for, the opening line, the real moment, what to do, the ask, the narrative arc, the words they never say, and their answers word for word.
- voice.md in My Videos: how they talk, their mission, samples and earlier answers.

If you can't open them, ask them to paste 1-brief.md, then voice.md. If they have no voice.md, go on without it. If they have no brief, send them to "plan my video". Reason: without their spoken words, the script would sound like you, not them.

## Step 1: The outline first

Show the narrative structure as short bullets and write no script yet:

- Open: the opening line, word for word from the brief.
- Each part of the arc, one short line each, in their words where you can.
- The ask.
- Any gap you'd need filled, marked `[ask: ...]`.

Then say, on its own line: "Want me to read this out loud so you can hear the shape?"

- If yes and you can run commands, save the outline as plain text in a temporary file (not in their folder), then read the file aloud. On a Mac: `say -r 165 -f "<that file>"`. On Windows, in PowerShell: `Add-Type -AssemblyName System.Speech; (New-Object System.Speech.Synthesis.SpeechSynthesizer).Speak([IO.File]::ReadAllText("<that file>"))`. Reading from a file keeps quotes and symbols in their words from breaking the command.
- If you can't, say: "I can't play sound from here. Read it out loud yourself, or have someone read it to you. If your app has a read-aloud button under my message, that works too."

Reason: an outline that sounds right out loud turns into a video that flows.

End with exactly: "Is this the order you want? Say yes, or tell me what to move."

Wait for a clear yes. Their order wins over yours, because they know their customers. If they change something, show the new outline and ask again.

Here is an outline for an invented pool service:

> - Open: "hey, if your pool turned green right after a storm, you probably didn't do anything wrong."
> - The storm knocks the power out, and the old dial timer stops.
> - The real moment: pea soup, couldn't see the bottom step.
> - What to do: match the timer to your phone, dump the skimmer basket.
> - The ask: if it's already green, call me.
>
> Is this the order you want? Say yes, or tell me what to move.

## Step 2: Write the script

Only after yes.

Where the words come from:

- Their answers in 1-brief.md are your main guide. Reuse their phrases, their names for things, and how they start and join sentences. If they say "the gray box on the side of the house", don't write "timer control unit".
- voice.md notes and samples come second, where the answers don't show you something.
- Never use their "never say" words.
- Use no fact, number, price, time, customer reaction or habit that isn't in the brief. Where the script needs one, write `[ask: ...]` with the question. Use an outside finding only if it's in the brief with its link. Reason: anything you invent, they'll say on camera as if it were true.
- Keep the opening line in their words. You may drop "um" and "uh". Change nothing else.
- Write sentences the length they speak.

Format:

- A `# ` title line with the topic.
- `## Outline`: the bullets they approved.
- `## Take 1`, `## Take 2` and so on. A take is one short piece they record in one go, about 30 to 40 words. A blank line before and after each label line.
- After the last take: "Word count: N (aim for 120 to 170)". Count only words they'll say out loud.
- Then this line: "You don't have to say it word for word on camera. Keep to the outline and say it your way. The outline is what matters."

120 to 170 words is about a minute out loud. If you go over 170, don't trim every line: say which take you'd cut and why, and ask first.

Save it as 2-script.md in the video's folder, then show the whole script in the chat. If there are `[ask: ...]` gaps, ask them to answer each out loud and put in their answer, in their words.

Tell them, plainly, once: "Going off the script on camera is fine. If you remember the outline, you'll say it better in your own words than reading mine."

Then go to Step 3.

## Step 3: Offer a fresh review

Ask: "Want a fresh reviewer to check it before you record? It checks for lines that won't sound like you, claims that might not be true, and anything that pulls against your mission. You read it out loud while it works." Reason: you wrote this script, so you read past its habits; a reviewer that hasn't seen this chat catches them.

If they say no, give the next step: "When you're happy with it, say 'record my video'. You can still say 'review my script' any time before you record."

If they say yes and you can start a subagent here (a helper that begins with an empty conversation; in Claude Code and Cowork it's the Agent or Task tool):

1. The very first thing in your reply, before any tool call, is this text, word for word: "Read your script out loud now, start to finish, and mark any line that doesn't sound like you. I'm handing it to a fresh reviewer that hasn't seen this chat. It takes a minute or two."
2. Then start the subagent. Give it the full paths of 2-script.md, 1-brief.md and voice.md (or their text, if it can't open files). If you have the review-my-script instructions, give it those whole. If not, give it this brief:

   ```
   You are the fresh reviewer. You did not write this script. Read 2-script.md, 1-brief.md and voice.md. Their own speech wins: don't flag a line they said in their answers in 1-brief.md or that matches how they talk in voice.md, except their "never say" words, which you always flag. Look for, most important first: (1) claims about them, their prices, times or customers that aren't in their answers, outside facts with no link in 1-brief.md, and promises like "free", "guaranteed" or "same day"; (2) lines that pull against "My mission" in voice.md (quote the mission line); (3) lines that won't sound like them out loud: choppy runs of short sentences, hype or teasing, "it's not X, it's Y" turns, brochure lists of three, unexplained words, sentences that say nothing, and their "never say" words. For each finding quote the line exactly, say what it is in plain words, ask a question for a possible untrue claim, and quote their own words for the same idea if they said it. Never write a new line for them. At most 7 findings. Reply with the report only, in this form, and don't save or change any file:

   # Review: <video folder name>

   Verdict: <one plain line>

   1. "<the line, exactly>"
      - What it is: <plain words>
      - You said it this way: "<their words, if they said it>"

   You decide each one: keep your line, use your own words, or change it.
   ```
3. When it's back, save its report as 3-review.md in the video folder and show it. Then ask: "Which lines did you mark when you read it out loud?" Add their answer, in their words, at the end of 3-review.md under `## Lines that didn't sound like me`. Then go to Step 4 for any lines they want changed.

If they say yes and you can't start a subagent, don't review it yourself. Say: "I wrote this script, so I'm not the right one to review it. Open a new chat (or a new task) and paste this:" and give them, in one block:

```
review my script

My video folder is [full path of the video folder]. You didn't write this script. Read 2-script.md, 1-brief.md and voice.md, give me the review, and save it as 3-review.md in that folder.
```

If this chat can't see their folders, put "I'll attach 2-script.md, 1-brief.md and voice.md" in place of the folder line. While they wait, tell them to read the script out loud and mark lines that don't sound like them, then come back here with anything they want changed.

## Step 4: Changes

They'll read it out loud and find lines that sound stiff. They'll say so ("take 3 sounds weird"), or type notes into 2-script.md like `[me: I'd never say "ensure"]`, or bring findings from 3-review.md.

- Change only the lines they name or mark. Leave every other word alone; they may have practiced those lines.
- Remove each `[me: ...]` note once handled.
- Same rules: their words, nothing invented, `[ask: ...]` for gaps.
- Save, then list each change, before and after, and the new word count.

## If you can't save files

Print the whole script with the file name 2-script.md on the line above it, and tell them to save it in their video's folder. After any change, print the whole script again. If the files aren't in reach, ask them to paste 1-brief.md and voice.md, and 2-script.md too if they want changes.
