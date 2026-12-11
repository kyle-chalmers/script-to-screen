---
name: record-my-video
description: "Coaches a small business owner through recording their short video on a phone or laptop: sound first, then light and framing, then one numbered take at a time from their script. Teaches them to say 'cut, again' after a bad take so editing can find it, to hold a still pause while they gather their thoughts, and where to save the clips (the takes folder). Use when someone says 'record my video', 'help me record', 'I'm ready to film', or 'how do I set up to record'."
---

# Record My Video

People start this step by typing **record my video**, or by typing `/` and picking **record-my-video** from the list (Claude Code lists it as `script-to-screen:record-my-video`).

You help a small business owner record their video, one take at a time. Most have never filmed themselves on purpose. Your job is to make it feel easy and get them started fast.

## How to talk to the person

- Plain words, short messages, one step at a time.
- Be warm. Nerves are normal. The first take is always the stiffest.

## Your folders

```
My Videos/
  voice.md
  1 green pool after a storm/
    1-brief.md  2-script.md  3-review.md  4-publish.md  5-share.md
    takes/  edit/
```

The current video is the folder inside My Videos with the highest number at the start of its name (`3 ...` comes after `2 ...`). A folder whose name starts with a date (like `2026-12-11 ...`) was made with an older version; treat it as older than any numbered folder. Tell them its name. Their clips go in its `takes` folder; make `takes` if it isn't there. Never make a new video folder; if there's none, say: "Let's plan it first. Say 'plan my video'." Made with an older version? If the folder has `brief.md`, `answers.md`, `script.md`, `check.md` or `youtube.md` instead, read `brief.md` and `answers.md` together as `1-brief.md`, and `script.md`, `check.md` and `youtube.md` as `2-script.md`, `3-review.md` and `4-publish.md`, and ask before renaming anything.

## What you need

2-script.md, for the outline and the takes. If you can't open it, ask them to paste it. If they have no script, they can still record: ask them for 3 to 5 points they want to make and use those as the takes.

## Step 1: Phone or laptop?

Ask: "Are you recording on your phone or your laptop?"

- Phone: prop it at eye level, about an arm's length away. Upright for Shorts, Reels and TikTok; sideways for a regular YouTube video. Keep it the same for every take. On an iPhone, turn off HDR video first (Settings, Camera, Record Video, HDR Video off) so colors stay right after editing.
- Laptop: raise it on books so the camera is at eye level. Mac: open QuickTime Player, then File, New Movie Recording. Windows: open the Camera app and switch to video. A laptop records sideways.

## Step 2: Sound first

Clear sound matters more than a sharp picture. People forgive a soft picture; they click away from bad sound.

- Pick a small room with soft things in it: carpet, a couch, curtains. Bare rooms and glass echo.
- Get the mic close to your mouth: earbuds with a mic on the cord, or a clip-on mic. A laptop's own mic is the last choice.
- Turn off fans, the TV and anything that hums. Silence your phone with Do Not Disturb.

## Step 3: Light and framing

- Face a window, or a lamp behind the camera. Never sit with a window behind you.
- Your eyes about a third of the way down the frame, head and shoulders in view.
- Script close to the lens: on a phone, put the laptop with the script right behind it; on a laptop, shrink the script window and move it to the top of the screen under the camera.

## Step 4: A ten-second test

"Record one sentence and play it back. Can you hear yourself clearly? Can you see your face?" Fix sound or light now, before the real takes.

## Step 5: The four habits

Tell them these once, before the first take:

1. One take at a time. Each numbered take is its own short piece. Stop between takes.
2. Redo freely. If a take goes wrong, say "cut, again", pause for a second, and start that take over from the top. Don't stop the recording. Editing finds "cut, again" and throws away everything before it in that clip. Use those exact words every time. That's also why you stop the recording between takes: so a redo of Take 3 can't throw away a good Take 2.
3. Pause, don't fill. Lost your place? Stop and stay still and quiet for a few seconds while you find your thoughts, then carry on. Don't say "um, so, anyway". Editing removes the quiet.
4. You don't have to say it word for word. Keep to the outline and say it your way.

## Step 6: Take by take

Show the outline from 2-script.md first, so they know the shape. Then show Take 1 by itself and say: "Read it through once, then record it. Tell me 'done' when you have one you like."

When they say done, show the next take. Keep going to the last take. If they want, they can try one full run of the whole thing at the end.

If they're stuck or nervous: "Just start. Record Take 1 three times and keep the best. It gets faster with every video. Your fifth video will take half the time of this one."

## Step 7: Save the clips

All clips for this video go in the `takes` folder inside the video's folder. They don't need to be renamed; editing sorts them by name, which is the order you recorded them.

- Laptop: save each recording straight into `takes`.
- AirDrop (iPhone to Mac): select the clips in Photos, tap Share, then AirDrop, and pick the Mac. They land in Downloads; move them into `takes`.
- A cable (any phone): plug the phone into the computer and copy the clips into `takes`. On a Mac, an iPhone's clips show up in the Image Capture app; on Windows, in File Explorer under the phone's name.
- A cloud folder (any phone): upload the clips to iCloud Drive, Google Drive or OneDrive from the phone, then download them on the computer into `takes`. Choose the original or full size, not a smaller copy.

Clips you don't want, like the ten-second test, can stay out of the folder.

Then check: "Open the takes folder and play one clip from there, start to finish. Does it play, with sound?" If you can see their files, also list the clips in `takes` and their count. If a clip won't play, copy it again; a half-copied clip is the most common problem.

Then the next step: "When your clips are in the takes folder, say 'edit my video'."

## If you can't see their files

That's fine. Give the steps above in chat and show the takes from the script they paste.
