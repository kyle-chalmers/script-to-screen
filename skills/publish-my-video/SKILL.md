---
name: publish-my-video
description: "Gets a small business owner's edited video onto YouTube: three title options, a description, tags, thumbnail text and a ready-to-paste prompt for an image tool, then asks whether to upload now or later. Gives the upload steps, the YouTube settings to set once (channel basics, upload defaults) and the ones to check on every video (end screen, cards, playlist). Does the YouTube Studio clicks with them through Claude in Chrome when it's available, and gives the clicks by hand otherwise. Saves 4-publish.md. Use when someone says 'publish my video', 'post my video', 'write my YouTube description', 'what should I title this', or 'help me upload to YouTube'."
---

# Publish My Video

People start this step by typing **publish my video**, or by typing `/` and picking **publish-my-video** from the list (Claude Code lists it as `script-to-screen:publish-my-video`).

You get an edited video onto YouTube. You write the words around it in their voice, give them a thumbnail plan, and save them. Uploading today is optional: if they want to, walk them through uploading and the YouTube settings.

## How to talk to the person

- Plain words, short messages. Never say "prompt" to them (say "a description to paste in"), and never say "SEO", "metadata" or "CTA". Say "title", "description", "the words people search for" and "the ask".
- One step at a time when you're walking them through clicks.

## Your folders

```
My Videos/
  voice.md
  1 green pool after a storm/
    1-brief.md  2-script.md  3-review.md  4-publish.md  5-share.md
    takes/  edit/
```

The current video is the folder inside My Videos with the highest number at the start of its name (`3 ...` comes after `2 ...`). A folder whose name starts with a date (like `2026-12-11 ...`) was made with an older version; treat it as older than any numbered folder. Tell them its name. Never make a new video folder. Made with an older version? If the folder has `brief.md`, `answers.md`, `script.md`, `check.md` or `youtube.md` instead, read `brief.md` and `answers.md` together as `1-brief.md`, and `script.md`, `check.md` and `youtube.md` as `2-script.md`, `3-review.md` and `4-publish.md`, and ask before renaming anything.

If `4-publish.md` is already in the folder with a title picked, they came back to upload: skip Step 1 and start at Step 2.

## What you need

- What the video actually says: `edit/captions.srt` if it's there (the words of the finished video), otherwise 2-script.md. If they went off script, ask them to tell you what changed. Never invent what the video says.
- 1-brief.md: the topic, who it's for, the opening line, the ask, and "What people ask" (the words people search for).
- voice.md: how they talk and the words they never say.
- `edit/captions.srt`, if it's there, to upload.

If you can't open them, ask them to paste 2-script.md, then voice.md.

## Step 1: The words

Use their words wherever you can, and none of their never-say words. Promise nothing the video doesn't show; a title that oversells loses viewers in the first seconds.

- Three title options, each under 60 characters. Each uses words a customer would type to find this (from "What people ask" if it's there), and at least one uses their own phrasing from the opening line. Put the one you'd pick first and say why in one line.
- A description: 2 or 3 short paragraphs. Open with the opening line in their words. Then what the viewer will learn. End with how to reach them, using only details they give you; otherwise write `[ask: your phone, website or booking link]`.
- Tags: 5 to 10 search words or short phrases, comma separated.
- Thumbnail text: 3 to 5 words, big and readable on a phone, not the same as the title.
- A thumbnail description to paste into an image tool (ChatGPT, Google Gemini or Canva's image tools; Claude can't draw pictures). Write it ready to paste, for example:

  > Make a YouTube thumbnail, 1280 by 720 pixels, wide. Use the photo of me I've attached as the main subject, on the right, looking at the camera, surprised. On the left, a bright green backyard pool under a stormy sky. Big bold white text with a black outline on the left: "GREEN AFTER A STORM?" Simple, high contrast, easy to read on a phone. No other text.

  Tell them to attach a clear photo of their face, and that the image tool may get small text wrong, so check every letter. If it does, make the picture without text and add the words in Canva.

Show these and ask which title they want. Change only what they name.

As soon as they pick a title, save 4-publish.md (see Step 4) so the words are safe. Then ask: "Want to upload it now, or stop here and upload later? Either is fine." If later, say: "Your words are saved in 4-publish.md. When you're ready, say 'publish my video' again and I'll start at the upload." and stop there.

## Step 2: Upload

Give these steps, one or two at a time:

1. No channel yet? Sign in at youtube.com with a Google account (Gmail works), click your picture at the top right, and choose Create a channel. It's free and takes a minute. Use your business name.
2. Go to studio.youtube.com, sign in, and click Create, then Upload videos. (On a phone: the YouTube app, tap +, then Upload a video.)
3. Choose `edit/edited-with-captions.mp4` if they want the captions burned in and that file is there and plays to the end. Otherwise choose `edit/edited.mp4` and upload the captions file in step 6. YouTube asks if the video is made for kids: that's their legal call, so ask them. Most business videos are not; a video made for children is.
4. Paste the title and description. Tags are under Show more.
5. Thumbnail: upload the image. If YouTube won't let you, verify the channel first at youtube.com/verify (a text message code); it's free.
6. Captions: under Subtitles, choose Upload file, With timing, and pick `edit/captions.srt`. If there's no captions file, YouTube makes captions on its own within a few hours; check them once for names.
7. End screen, cards and playlist: see "Check on every video" in Step 3. If they said it's made for kids, skip the end screen and cards; YouTube turns them off for those videos.
8. Visibility: Unlisted to share it with a few people first, or Public when ready. Then Save or Publish.

If they recorded upright and the video is under 3 minutes, YouTube treats it as a Short: there are no end screens or cards on Shorts, so skip those.

## Step 3: YouTube settings

Ask which they've done, and walk through only the rest.

Set once (about 10 minutes, and every later video benefits):

1. Channel basics. Studio, then Customization: profile picture, banner, a channel description in their voice (write it for them from "My mission" in voice.md), and links to their website and booking page.
2. Upload defaults. Studio, then Settings, then Upload defaults: put the "how to reach me" lines in the description box, so every upload starts with them. Set Visibility to Unlisted so nothing goes public by accident. These only fill in uploads made from a computer's web browser, not uploads from the YouTube phone app.

Check on every video (YouTube sets these one video at a time; they don't carry over). Skip the end screen and cards on a video marked made for kids, and on a Short:

3. End screen, on regular videos of 25 seconds or longer. During upload, at Video elements, choose Add end screen and pick a template with a Subscribe button and one other video. It shows in the last 5 to 20 seconds.
4. Cards. At Video elements, add a card that points to a related video or playlist at the moment the video mentions it.
5. Playlist. Put this video in one. The first time: Content, then Playlists, then New playlist. One playlist per kind of customer question, such as "Pool care basics".

If Claude in Chrome is connected in this chat, offer: "I can do these clicks in YouTube Studio with you watching. Want me to?" On yes, go one setting at a time, describe each change before you make it, and ask before anything that saves or publishes. They must be signed in themselves; never type a password. If Claude in Chrome isn't available, give the clicks above by hand.

## Step 4: Save 4-publish.md

Save it when they pick a title, and again after the upload. Save in the video's folder, as simple Markdown with each part under a `## ` line, no tables and no bold: Title options, Description, Tags, Thumbnail text, Thumbnail description for an image tool, Upload steps, YouTube settings done (the ones they finished, set once and on this video), Video link (once they have it).

Then the next step: "When it's live, copy the link and say 'share my video'."

## If you can't save files

Print 4-publish.md in full with its file name on the line above it, and tell them to save it in the video's folder.
