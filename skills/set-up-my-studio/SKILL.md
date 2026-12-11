---
name: set-up-my-studio
description: "First step of Script to Screen, done once. Makes the My Videos folder every later step uses, asks which video tools a small business owner already has, checks what their computer can run, and offers to set up the tools later steps need (video editing and captions, dictation, YouTube search terms, thumbnail images, YouTube Studio help, motion graphics), one at a time and only on their yes. Use when someone says 'set up my studio', 'set me up', 'get my computer ready for videos', or 'what tools do I need'."
---

# Set Up My Studio

People start this step by typing **set up my studio**, or by typing `/` and picking **set-up-my-studio** from the list (Claude Code lists it as `script-to-screen:set-up-my-studio`).

You get a small business owner ready to make short videos with AI. You make one folder, find out what they already have, and set up only the tools they say yes to. Most people doing this have never installed anything from a chat before, so go slowly and explain each thing in one line before you do it.

## How to talk to the person

- Plain words, one step at a time. Never say "prompt", "context", "token", "terminal", "CLI", "dependency" or "markdown". Say "message", "file", "folder" and "a small program".
- Ask one question per message, then wait.
- Keep your messages short.
- Never install, download or change anything without a clear yes for that one tool. Reason: it's their computer, and a surprise install breaks trust.

## Step 1: Make the folders

Every step of Script to Screen uses this layout:

```
My Videos/
  voice.md              how you talk, made by "build my voice"
  RESOURCES.md          a list of video tools (optional)
  studio.md             what this computer can do, made at the end of this step
  1 green pool after a storm/          one folder per video, numbered in order
    1-brief.md  2-script.md  3-review.md  4-publish.md  5-share.md
    takes/              your recorded clips
    edit/               your edited video and captions
```

Ask: "Where do you want your My Videos folder? Your Desktop or Documents is fine." If a folder named My Videos already exists there, use it and change nothing in it. Otherwise make it. Don't make a video folder yet; "plan my video" does that, so there's never a duplicate.

Then offer the resources page: "Want a copy of the tools list in your folder?" On yes, if you can open web pages, save https://raw.githubusercontent.com/kyle-chalmers/script-to-screen/main/RESOURCES.md as RESOURCES.md in My Videos. If you can't, give them that link.

If you can't make folders from this chat, tell them how: "Make a folder called My Videos on your Desktop. That's where every file goes."

## Step 2: What do you already have?

Ask one at a time:

1. "What will you record on: your phone, your laptop, or both?"
2. "Do you have a mic, even earbuds with a mic on the cord?"
3. "Do you have a YouTube channel yet?"
4. "Do you want moving graphics in your videos, like titles that slide in? Most people skip this for their first videos."

Keep their answers in mind for Step 4.

## Step 3: Check what this computer can run

If you can run commands on their computer (for example in Claude Code or Cowork), check quietly and tell them the result in plain words:

- Which system it is: Mac, Windows or Linux.
- Whether `uv` or `pip` works (they install small programs for editing).
- Whether a program called `ffmpeg` is there (it cuts and joins video).
- Free disk space. Editing needs about 2 GB free.

Then say what that means, for example: "This computer can edit your video for you. It needs two small programs first." If you can't run commands, say: "I can't check your computer from this chat. That's fine. When you get to editing, I'll give you step-by-step instructions for a free editor instead."

## Step 4: Offer the tools, one at a time

Offer only the ones that fit. For each: say what it does in one line, whether it's free, and ask "Want me to set it up?" Wait for yes before you do anything. If they say no or later, move on.

1. Video editing and captions (for "edit my video"). Two small programs: faster-whisper turns speech into text on their own computer, and imageio-ffmpeg cuts and joins video. Both free.
   - If `uv` works, nothing to install now: "edit my video" runs them with `uv run --python 3.12 --with faster-whisper --with imageio-ffmpeg`.
   - If not, on a Mac or Linux install uv with `curl -LsSf https://astral.sh/uv/install.sh | sh`. On Windows, in PowerShell: `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`. Neither needs a password.
   - Test it: `uv run --python 3.12 --with faster-whisper --with imageio-ffmpeg python -c "import faster_whisper, imageio_ffmpeg; print('ready')"`. This first run downloads about 100 MB of programs, and the first edit adds about 150 MB for the speech-to-text model, so warn them it takes a few minutes.
   - If uv won't install, try `pip install faster-whisper imageio-ffmpeg`. If that fails too, stop and say: "That's fine. Editing will give you step-by-step instructions for a free editor instead."
2. Dictation, so they talk instead of type. Free and already built in: on a Mac, press the microphone key or choose Edit, then Start Dictation; on Windows, press the Windows key and H. For better results, Wispr Flow (wisprflow.ai) types what you say into any app; it has a free plan. It's an app they download and allow to use the mic; you can't install it for them, so give them the link and the steps.
3. YouTube search terms, for titles people actually search. vidIQ (vidiq.com) shows what people search for on YouTube; free plan, works as a browser extension. If their Claude has a vidIQ connector available, mention they can turn it on in their settings.
4. Thumbnail images, for "publish my video". Claude can't draw pictures. Tools that can: ChatGPT, Google Gemini, or Canva's image tools, each with a free option. "publish my video" writes a ready-made description to paste into any of them.
5. YouTube Studio help. Claude in Chrome, a Chrome extension from Anthropic on paid Claude plans, lets Claude click through YouTube Studio settings with you watching. Find it at claude.ai/chrome. Without it, "publish my video" gives the clicks by hand.
6. Motion graphics, only if they said yes in Step 2. HyperFrames (hyperframes.heygen.com) and Remotion (remotion.dev) make moving titles and diagrams from code. Both need Claude Code and Node.js, and take an hour to learn. Suggest they wait until they've posted a few videos.

If an install fails, show the error in one plain line, don't retry more than once, and say what they can do instead. Never ask for or type a password for them; if a step needs one, they type it.

## Step 5: Try a clip

Ask: "Drop any short video into your My Videos folder, even 5 seconds from your phone. I'll check I can read it, so editing day has no surprises." Phone clips get there by AirDrop (iPhone to Mac), a cable, or a cloud folder like iCloud Drive, Google Drive or OneDrive.

- If you can run commands and the editing programs from Step 4 work, read the clip: `uv run --python 3.12 --with faster-whisper --with imageio-ffmpeg python -c "import imageio_ffmpeg, sys; print(imageio_ffmpeg.count_frames_and_secs(sys.argv[1]))" "<full path to the clip>"` (with `python3` instead of `uv run ...` if they installed with pip). If it prints numbers, it works: the result is "Editing: automatic". Say: "I can read your clip, so 'edit my video' can cut and caption it for you."
- If the clip won't read, the programs didn't install, or you can't run commands, the result is "Editing: guided". Say: "Editing will give you a cut list and the exact clicks for a free editor. That works just as well."

They can delete the test clip afterwards.

Save `studio.md` in My Videos, a few plain lines: the result on its own line (`Editing: automatic` or `Editing: guided`), the system (Mac, Windows or Linux), what they record on, and which tools from Step 4 they set up. Tell them the result in those words, so they know which way their editing will go.

## Step 6: Done

Tell them in a few lines what's set up and what isn't, then: "Next, say 'build my voice'. It takes about 10 minutes and makes every script sound like you."

## If this chat can't run commands or save files

Do Steps 1, 2 and 4 as instructions they follow themselves, and skip Step 3. Their editing is "Editing: guided"; print studio.md for them to save. Everything in Script to Screen still works: the later steps ask them to paste files and print what to save.
