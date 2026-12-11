# Script to Screen Workbook

This is your step-by-step guide to making a short video with Claude, from an empty folder to a posted video and a post about it. It's split into five working sessions, one for each stage of making a video. Do them in one long sitting or spread them over a week. Every session works on its own, so you can come back to this guide any time.

A few words you'll see:

- **Claude desktop app**: the Claude program you install on your computer.
- **Cowork**: a tab in the Claude desktop app where Claude can open and save files in a folder you choose. It needs a paid Claude plan.
- **Chat**: the regular Claude conversation, in the app or at claude.ai in your browser.
- **Claude Code**: the version of Claude that works with files and folders on your computer, and can run programs for you.
- **Task**: what Cowork calls one conversation. "Start a new task" means the same as "start a new chat".
- **Skill**: a saved set of instructions that teaches Claude one job. Script to Screen has nine, one for each step of making a video.
- **Plugin**: a package that adds skills to Claude.
- **Dictation**: your computer or phone typing what you say out loud.
- **Outline**: the short list of points your video makes, in order.
- **Take**: one short piece of your script that you record in one go.
- **Markdown file**: a plain text file whose name ends in `.md`. Every file these skills save is one.

## How to start any step

Every step starts one of two ways. Both do the same thing.

1. Type the plain words, like `plan my video`, and press send.
2. Type `/` and pick the skill from the list, like **plan-my-video**. In Claude Code it shows as **script-to-screen:plan-my-video**.

If the plain words don't work, use the `/` list. If the skill isn't in the list, open **Settings** > **Capabilities** and turn on **Code execution and file creation**. If it's still missing, use the paste path below.

## The paste path

If the plugin won't install, you can still do everything, in Claude or any other AI app:

1. Open the skill on GitHub (the website where these files live), from the list in the [README](README.md#path-c-no-install-any-chat-app).
2. Click the copy button at the top right of the file (two overlapping squares; hover over it and it says "Copy raw file").
3. Start a new chat and paste it in.
4. Then say what you want, for example "plan my video".

Do this once for each step, with the skill for that step. The README also shows how to keep a skill in a ChatGPT Project, a custom GPT or a Gemini Gem.

## If Claude can't save files

That's fine. Claude prints each file with its name on the line above it. Copy each one into a text file with that name (on a Mac, TextEdit needs Format > Make Plain Text first; on Windows, use Notepad). If your computer adds `.txt` to the end of the name, that's fine. `voice.md` goes in My Videos, and the others go in your video's folder inside it.

In a new chat, Claude may ask you to paste your files. Paste the ones it names, one at a time.

## How to dictate

You'll answer most questions out loud. Speaking keeps how you really talk; typing turns most people formal.

- **Mac**: click in Claude's message box, then press the microphone key in the top row, or choose Edit > Start Dictation. If nothing happens, open System Settings > Keyboard > Dictation, turn it on, and check which shortcut it uses.
- **Windows**: click in Claude's message box, then press the Windows key + H.
- **Phone**: tap the microphone on your keyboard.

Talk the way you'd talk to a customer. If someone is sitting with you, say it to them instead of the screen. When you finish, stop dictation and press send. Don't tidy it up first; the "um"s and restarts are part of how you sound.

# Session 1: Setup

About 30 minutes, once. Every video after this one reuses what you set up here.

### What you need

- The Claude desktop app or claude.ai, signed in, with the Script to Screen plugin added (see the [README](README.md#install)), or the paste path above.
- A few things you've already written or said to customers: two or three emails, social posts, or the transcript of a voice memo or video. Things you said out loud help most.

### Step 1: Set up your studio

Type:

```
set up my studio
```

Or type `/` and pick **set-up-my-studio**.

Claude asks where you want your **My Videos** folder (your Desktop or Documents is fine) and makes it. Then it asks, one at a time, what you'll record on, whether you have a mic, whether you have a YouTube channel, and whether you want moving graphics. If it can, it checks what your computer can run.

Then it offers tools, one at a time. For each, it says what it does, whether it's free, and asks "Want me to set it up?" Nothing installs without your yes. You can say "later" to any of them.

Last, it asks you to drop any short video into My Videos (5 seconds from your phone is fine) and checks it can read it. It saves the answer in `studio.md`: "Editing: automatic" (Claude edits for you) or "Editing: guided" (Claude gives you a cut list and the clicks for a free editor). Both work. Remember which one you got.

### What you should see

A short summary like this:

```
Your My Videos folder is on your Desktop.
Editing: automatic. I can read your test clip, so I can edit your video for you.
Dictation is built in. Press the microphone key to use it.
Thumbnails: you'll use ChatGPT or Canva when we get there.
Next, say "build my voice".
```

If Claude can't run anything on your computer, it says so and gives you the steps to do yourself. Everything still works.

### Step 2: Build your voice

Type:

```
build my voice
```

Or type `/` and pick **build-my-voice**.

1. Claude asks you to paste one to three things you've written or said. Paste them, or say "skip".
2. Claude asks seven questions, one at a time. Answer out loud with dictation:
   1. What is the one big thing you want your videos to accomplish?
   2. What do you want your brand to stand for?
   3. Who are your videos for? Picture one customer you'd love more of.
   4. What do you believe about your work that most people in your line of work get wrong?
   5. What's a phrase you catch yourself saying all the time?
   6. How do you usually end a conversation with a customer?
   7. What are 2 or 3 words or phrases you'd never say to a customer? (Typing is fine for this one.)
3. Claude shows your answers back, word for word, with a few notes on how you talk.

Question 7 can't be skipped. Every later step keeps those words out of your script, so even one word helps.

### What you should see

Something like this, from a made-up one-truck pool service in Phoenix:

```
What your videos are for: "Honestly I just want people to stop panicking
about their pool."
What you stand for: "Being the honest one."
Who they're for: "mostly people who just bought the house and the pool came
with it."
How you talk:
- Tells stories in the present tense: "I get there Tuesday, that's her day"
- Says "I mean" right before the strong part: "I mean it was pea soup"
- Calls equipment by what it looks like: "the gray box on the side of the house"

Is that you, in your words?
```

Say yes, or say what to change. Claude saves `voice.md` in My Videos only after your yes. See the [example voice.md](examples/tuesday-pool-care/voice.md).

### If you get stuck

- **You don't have anything written to paste.** Say "skip". Your spoken answers are enough to start, and every video adds more.
- **Dictation won't start, or types nonsense.** Have someone type while you talk, or record a voice memo on your phone and paste its transcript.
- **You want to change your answers later.** Say "build my voice" again and choose "add to it" or "start over".

# Session 2: Pre-production

About 30 to 45 minutes per video. You plan the video, Claude writes the script from your words, and a fresh chat reviews it.

### What you need

- Your topic in one line. If you're stuck, use the question customers ask you most.
- A quiet spot where you can talk out loud.

### Step 1: Plan your video

Type:

```
plan my video
```

Or type `/` and pick **plan-my-video**.

1. Claude asks your topic in one line.
2. Claude offers to spend a couple of minutes looking up what people ask about it online. Say yes, or "skip". If you say yes, every finding comes with its link, and Claude never makes up a number. Then it asks what you know that those answers miss.
3. Claude asks four questions, one at a time. Answer each one out loud:
   1. What problem does your customer have that this video helps with?
   2. Tell me about one real time you saw it happen. No names needed.
   3. What should they know or do after watching?
   4. If a customer walked up right now, how would you start? Say it the way you'd say it.

Long, messy answers work best. For question 2, tell one real time, with the detail only you would know, like what you saw when you got there and what the customer said.

### What you should see

Claude shows your opening line, your real moment and the order of the video, called the arc, before it saves anything:

```
Your opening line (your words):
"hey, if your pool turned green right after a storm, you probably didn't do anything wrong."

Your real moment (your words):
"I get there Tuesday, that's her day, and the water is, I mean it was pea soup,
I couldn't see the bottom step."

Your arc:
1. You probably didn't do anything wrong
2. The pea-soup pool and the timer that stopped when the power went out
3. What to do: check the timer, dump the skimmer basket
4. The ask: if it's already green, call me

Are these your words and your arc?
```

If they're your words, say yes. If anything is off, say what to change. After your yes, Claude makes a folder for this video named with the next number and the topic, like `1 green pool after a storm`, saves `1-brief.md` in it, and adds your answers to `voice.md`. See the [example brief](examples/tuesday-pool-care/1-brief.md).

### Step 2: Write your script

Type:

```
write my script
```

Or type `/` and pick **write-my-script**.

1. Claude shows a short bullet outline first, and writes no script yet.
2. Claude asks "Want me to read this out loud so you can hear the shape?" Say yes. If it can't play sound from where you are, read it out loud yourself, or use the read-aloud button under the message if your app has one.
3. Say yes to the order, or say what to move. Your order wins over Claude's.
4. Claude writes the script in short numbered takes and saves `2-script.md`.

### What you should see

The outline first:

```
- Open: "hey, if your pool turned green right after a storm, you probably didn't do anything wrong."
- The storm knocks the power out, and the old dial timer stops.
- The real moment: pea soup, couldn't see the bottom step.
- What to do: match the timer to your phone, dump the skimmer basket.
- The ask: if it's already green, call me.

Is this the order you want? Say yes, or tell me what to move.
```

After your yes, the script arrives as Take 1, Take 2 and so on, about 30 to 40 words each, 120 to 170 words in all. That's about a minute out loud. The word count is at the bottom. Compare the [first draft](examples/tuesday-pool-care/2-script-first-draft.md) with the [script the owner recorded](examples/tuesday-pool-care/2-script.md).

You don't have to say the script word for word on camera. Going off script is fine. If you remember the outline, you'll say it better in your own words than reading Claude's. The outline is what matters.

If you see `[ask: ...]` in the script, Claude needed a fact you didn't give it. Answer out loud and Claude puts your answer in, in your words.

### How to ask for changes

Read the script out loud once. Name only the lines that sound stiff, and Claude changes only those, showing before and after:

```
change these lines: take 3 sounds stiff. I'd say "those old timers just stop when the power goes out."
```

You can also open `2-script.md` in a text editor (right-click the file and choose Open With, then TextEdit on a Mac or Notepad on Windows), type a note in square brackets starting with `me:` next to the line, save it, then tell Claude "change these lines". For example: `[me: I'd never say "ensure", I'd say "make sure"]`.

### Step 3: Review your script with fresh eyes

The chat that wrote your script reads right past its own habits, the same way it's hard to proofread your own email. A reviewer that never saw that chat reads it cold and catches what the first one missed.

1. Right after it saves your script, write my script asks: "Want a fresh reviewer to check it before you record?" Say yes. (Said no, or coming back later? Type `review my script`, or type `/` and pick **review-my-script**.)
2. Where Claude can start a helper with a fresh conversation, it hands the review to one. While it works (a minute or two), read your script out loud, start to finish, the way you'd say it on camera. Mark any line that doesn't sound like you, and tell Claude which ones when it asks.
3. If Claude can't start a helper, it gives you one block to paste into a new chat (in Cowork, a new task). Paste it there. Or, in ChatGPT or Gemini: start a new chat, paste the whole review-my-script skill, attach `2-script.md`, `1-brief.md` and `voice.md`, and save the answer as `3-review.md` in your video folder.

### What you should see

A short report, saved as `3-review.md`:

```
# Review: 1 green pool after a storm

Verdict: Close. One promise to confirm and two lines that sound written.

1. "Call Tuesday Pool Care today for a free post-storm checkup."
   - Question: The script says you offer a free post-storm checkup. True? Your answers never mention one.

2. "It's not your chemicals. It's your timer."
   - What it is: a this-not-that turn, and choppy.
   - You said it this way: "they think they messed up the chemicals, and usually they didn't"

You decide each one: keep your line, use your own words, or change it.
```

How to read it:

- The top line is the verdict: how close the script is to sounding like you.
- Then up to 7 findings, the most important first. Each one quotes your line and says what it is in plain words.
- When a line might not be true, the report asks you a question. Answer it honestly. If it isn't true, cut it, because you'd be saying it on camera.
- It also checks each line against your mission in `voice.md`, like a hard sell when you said you want to be the honest one.
- It never flags something you actually said. Your own way of talking wins.

The review never changes your script. To make changes, edit `2-script.md` yourself, or go back to the chat that wrote it and say "change these lines", naming each one. See the [example review](examples/tuesday-pool-care/3-review.md).

### If you get stuck

- **Claude says it helped write this script.** This app can't start a fresh reviewer, and you're in the chat that wrote it. Paste the block it gives you into a new chat.
- **The script is over 170 words.** Say "cut one take". Claude tells you which one it would cut and asks first.
- **Claude made something up.** Name the line and say "I never said that, take it out."
- **Claude asks if you're still planning the last video.** Say "this is a new video" if it is. Only "plan my video" makes a new folder.

# Session 3: Production

About 20 to 30 minutes. You record your video one take at a time.

### What you need

- Your phone or laptop, charged, with room for a few minutes of video.
- Earbuds with a mic on the cord, or a clip-on mic, if you have one.
- Something to prop your phone at eye level, or a few books for your laptop.
- A small room with soft things in it: carpet, a couch, curtains.

### Step 1: Start the coach

Type:

```
record my video
```

Or type `/` and pick **record-my-video**.

Claude asks whether you're on your phone or laptop, then walks you through setup in this order.

### Step 2: Sound first

Clear sound matters more than a sharp picture. People forgive a soft picture; they click away from bad sound.

1. Pick a small room with soft things in it. Bare rooms and glass echo.
2. Get the mic close to your mouth. A laptop's own mic is the last choice.
3. Turn off fans, the TV and anything that hums. Turn on Do Not Disturb so nothing rings during a take.

### Step 3: Light and framing

1. Face a window, or put a lamp behind the camera. Never sit with a window behind you.
2. Camera at eye level, about an arm's length away. Your eyes about a third of the way down the frame, head and shoulders in view.
3. Phone: upright for YouTube Shorts, Reels and TikTok; sideways for a regular YouTube video. Keep it the same for every take. On an iPhone, turn off HDR video first (Settings > Camera > Record Video > HDR Video off) so colors stay right after editing.
4. Laptop: on a Mac, open QuickTime Player and choose File > New Movie Recording. On Windows, open the Camera app and switch to video. A laptop records sideways.
5. Keep the script close to the lens. On a phone, put your laptop with the script right behind it. On a laptop, make the script window small and move it to the top of the screen, under the camera.

### Step 4: A ten-second test

Record one sentence and play it back. Can you hear yourself clearly? Can you see your face? Fix sound or light now, before the real takes.

### Step 5: The four habits

1. **One take at a time.** Each numbered take is its own short clip. Stop the recording between takes.
2. **Redo freely.** If a take goes wrong, say "cut, again", pause for a second, and start that take over from the top without stopping the recording. Editing finds "cut, again" and throws away everything before it in that clip. Use those exact words every time.
3. **Pause, don't fill.** Lost your place? Stop and stay still and quiet for a few seconds while you find your thoughts, then carry on. Don't say "um, so, anyway". Editing removes the quiet.
4. **Say it your way.** Keep to the outline. You don't have to say it word for word.

### Step 6: Take by take

Claude shows the outline, then Take 1 by itself. Read it through once, record it, and tell Claude "done" when you have one you like. Claude shows the next take. Keep going to the last one. If you want, try one full run of the whole thing at the end.

### Step 7: Save the clips

Leave 10 minutes for this step. In a workshop, everyone is called back 10 minutes before recording time ends to do it together.

All clips for this video go in the `takes` folder inside your video's folder. Don't rename them; editing uses them in the order you recorded them.

- **Laptop**: save each recording straight into `takes`.
- **AirDrop (iPhone to Mac)**: select the clips in Photos, tap Share, then AirDrop, and pick the Mac. They land in Downloads; move them into `takes`.
- **A cable (any phone)**: plug the phone in and copy the clips into `takes` (on a Mac, an iPhone's clips show up in the Image Capture app).
- **A cloud folder (any phone)**: upload the clips to iCloud Drive, Google Drive or OneDrive, then download them into `takes`. Choose the original or full size.

Leave out clips you don't want, like the ten-second test. Then open `takes` and play one clip from there, start to finish, with sound. If it won't play, copy it again.

### What you should see

A `takes` folder with one clip per take, some with a "cut, again" in them. That's normal.

### If you get stuck

- **The room is noisy or echoes.** Hold the mic close to your mouth, and move to a smaller room with carpet or soft chairs.
- **Your phone is out of space.** Record on your laptop instead, or delete a few old videos you've already saved somewhere else.
- **Nerves.** Record Take 1 three times and keep the best. The first take is always the stiffest. It gets faster with every video.
- **You keep tripping on the same line.** Look away from the screen and say what you meant, your way. That's usually the better line anyway.

# Session 4: Post-production

About 45 minutes the first time, less after that. You edit your takes into one video, then get it onto YouTube.

### What you need

- Your clips in the `takes` folder.
- A Google account (Gmail works) for YouTube. If you don't have a channel yet, sign in at youtube.com and create one. It's free.
- A clear photo of your face, for the thumbnail.

### Step 1: Edit your video

Type:

```
edit my video
```

Or type `/` and pick **edit-my-video**.

Claude tells you which video folder it found and how many clips are in `takes`, and asks "Is this the one?" Then it checks what your computer can run and picks one of two paths. Both are good.

**The automatic path.** Claude runs the editing programs and the computer edits it. It listens to every clip, finds each "cut, again" and long pause, and shows you a cut list in plain words:

```
Here's what I'd cut:
- Clip 1: a 4-second pause after "nothing wrong". Cut down to a breath.
- Clip 2: dropped. It ends with "cut, again".
- Clip 3: kept, just the quiet at the start and end trimmed.

The video would be about 0:52. Make it?
```

Say yes, or say what to change, like "keep clip 2". It takes about a minute. Then the `edit` folder holds `edited.mp4`, `captions.srt` (the captions file), and when the computer can, `edited-with-captions.mp4` with the captions in the picture.

**The guided path.** If the computer can't run the editing programs, Claude asks you to play each clip and tell it where you hear "cut, again" and where the long pauses are. It writes a cut list with times:

```
1. Clip IMG_0412: keep 0:00 to 0:11.
2. Clip IMG_0413: drop the whole clip. It ends with "cut, again".
3. Clip IMG_0414: keep 0:00 to 0:04, then 0:08 to 0:13.
```

Then it gives you the exact clicks for the free editor you have: CapCut (computer, iPhone or Android), iMovie (Mac or iPhone), or the editor on your phone. You save the finished video into the `edit` folder.

### What you should see

One finished video of about a minute. Watch it once all the way through on your phone before you post it.

### Step 2: Publish your video

Type:

```
publish my video
```

Or type `/` and pick **publish-my-video**.

1. Claude writes three title options, a description, tags and the text for your thumbnail, in your voice. It asks which title you want, saves everything in `4-publish.md`, and asks whether to upload now or later. Uploading today is optional; say "publish my video" again whenever you're ready.
2. Claude writes a thumbnail description ready to paste into an image tool like ChatGPT, Google Gemini or Canva. Claude can't draw pictures itself. Attach your photo when you paste it, and check every letter in the picture; image tools sometimes get small text wrong. If it does, make the picture without text and add the words in Canva.
3. Claude walks you through the upload, one or two steps at a time: studio.youtube.com, Create, Upload videos, then the title, description, tags, thumbnail and captions file.
4. Claude offers the YouTube settings. Set once: channel basics and upload defaults (about 10 minutes; upload defaults only fill in uploads from a computer's browser, not the phone app). Check on every video: the end screen, cards and a playlist, because YouTube sets those one video at a time.
5. Choose Unlisted (a few people with the link) or Public (everyone), and publish.

If Claude in Chrome (a Chrome extension from Anthropic on paid Claude plans) is connected, Claude can do the YouTube Studio clicks with you watching. It describes each change first and asks before anything that saves or publishes. Without it, Claude gives you the clicks to do yourself.

### What you should see

```
Title options:
1. Pool Turned Green After a Storm? Check This First
2. Why Your Pool Turns Green After a Storm
3. You Probably Didn't Do Anything Wrong (Green Pool Fix)

I'd pick 1: it's what people type, and it promises only what the video shows.
```

Everything is saved in `4-publish.md`, with your video link once you have it. See the [example](examples/tuesday-pool-care/4-publish.md).

### If you get stuck

- **YouTube won't let you upload a thumbnail.** Verify your channel first at youtube.com/verify. It's a free text message code.
- **There's no end screen option.** Upright videos under 3 minutes count as Shorts, and Shorts don't have end screens or cards. Skip those.
- **The captions have your business name wrong.** In YouTube Studio, open the video, go to Subtitles, and fix the words. Leave the times alone.
- **Installing the editing programs failed.** Say "give me the cut list instead" and use the guided path.

# Session 5: Sharing

About 15 minutes. You tell people your video is out, in your own voice, where they already see you.

### What you need

- Your video's link from YouTube.
- The places you post: LinkedIn, Facebook, Instagram, Nextdoor, your Google Business Profile or an email list.

### Step 1: Write your posts

Type:

```
share my video
```

Or type `/` and pick **share-my-video**.

1. Claude asks where your customers see you, and writes for LinkedIn first if you use it, then up to two more places.
2. Each post starts with your real moment or opening line, says what the viewer will learn, and ends with a question you'd ask a customer.
3. Claude offers a picture to go with it: a still or a short GIF from your video. On the automatic path it makes them for you, after asking. Otherwise it gives you the steps to take a screenshot or make a GIF.

### What you should see

```
LinkedIn post:
I get to a customer's house on a Tuesday, that's her day, and the pool is pea
soup. I couldn't see the bottom step. And she's standing there like, I didn't
touch anything. And she didn't!

I made a short video on the two things to check the morning after a storm.
That's it. Takes five minutes.

Has your pool ever turned green on you right after a storm?

First comment:
Here's the full video: [link]
```

The link goes in the first comment instead of the post, because LinkedIn tends to show posts with outside links to fewer people. Everything is saved in `5-share.md`. See the [example](examples/tuesday-pool-care/5-share.md).

### Step 2: Post it yourself

Claude drafts; you post. Post the LinkedIn one first, then add the link as the first comment right away. When people comment, answer them yourself in the first hour.

### If you get stuck

- **The post doesn't sound like you.** Say which line, and say it your way out loud. Claude uses your words.
- **Instagram links don't click.** Post the video itself as a Reel, or put the link in your bio.
- **You don't use LinkedIn.** Say where you do post, and Claude writes for those places instead.

# The weekly routine

Once you've made one video, the next ones go faster. Pick a regular time each week and keep it.

1. **Pick a question (2 minutes).** Think of a question a customer asked you this week. That's your topic.
2. **Plan (10 minutes).** Say "plan my video" and answer the four questions out loud.
3. **Write (5 minutes).** Say "write my script", listen to the outline, and approve it.
4. **Review (5 minutes).** Say yes when write my script offers a fresh review, and read your script out loud while the reviewer works. Decide each finding.
5. **Record (10 minutes).** Say "record my video" and go one take at a time.
6. **Edit and publish (15 minutes).** Say "edit my video", then "publish my video".
7. **Share (5 minutes).** Say "share my video" and post it.

Every time you plan a video, Claude adds your newest answers to `voice.md` and keeps the newest five, so the file keeps up with how you talk now. Your "never say" words carry over too.

Keep a note on your phone of the questions customers ask you. That's your list of topics for the next few months.

## Where to find this again

Everything lives at [github.com/kyle-chalmers/script-to-screen](https://github.com/kyle-chalmers/script-to-screen): the nine skills, this workbook, the [Resources](RESOURCES.md) page, and the [pool service example](examples/tuesday-pool-care/).
