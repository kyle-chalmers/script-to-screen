# Script to Screen

Script to Screen is nine small skills for Claude that take a small business owner from "I have no setup" to a short video on YouTube and a post about it, all in your own voice. A skill is a saved set of instructions that teaches Claude one job. The idea is talk first, AI second: you tell your story out loud, Claude builds the script from your own words, a fresh chat checks it, and then Claude coaches you through recording, editing, posting and sharing. Kyle Chalmers ([kclabs.ai](https://kclabs.ai), [YouTube](https://www.youtube.com/@kylechalmersdataai)) built it for the Script to Screen workshop, following the process he uses for his own channel.

## What you end up with

One folder on your computer, with one folder inside it per video:

```
My Videos/
  voice.md                  how you talk and what you stand for, in your own words
  RESOURCES.md              a copy of the tools list (optional)
  studio.md                 what your computer can do: "Editing: automatic" or "Editing: guided"
  1 green pool after a storm/
    1-brief.md              the plan: your opening line, your real story, the order you'll tell it
    2-script.md             the script, in short numbered takes
    3-review.md             a fresh chat's notes on your script
    4-publish.md            title options, description, tags, thumbnail plan, upload steps
    5-share.md              posts about your video, LinkedIn first
    takes/                  the clips you record
    edit/                   your edited video and its captions
```

Each video folder starts with a number (1 for your first video, 2 for the next), so the newest one is always the highest number. The numbers in front of the file names show the order they're made in.

Every file is a Markdown file (the name ends in `.md`). That's plain text with a few simple marks, like `#` in front of a heading. Claude shows these files neatly, and any text editor opens them.

## Install

Pick the path that matches how you use Claude. A plugin is a package that adds skills to Claude, and a marketplace is a list of plugins someone shares.

### Path A: Claude desktop app or claude.ai (Cowork and chat)

Cowork is a tab in the Claude desktop app where Claude can open and save files in a folder you choose. Chat is the regular Claude conversation, in the app or in your browser.

1. Open the Claude desktop app, or go to claude.ai in your browser, and sign in.
2. Go to **Customize**, then **Plugins**. Some sidebars show **Plugins** on its own.
3. Choose **Add**, then **Add marketplace**.
4. Enter `kyle-chalmers/script-to-screen` and confirm.
5. Open **script-to-screen** and choose **Add** (on some screens the button says **Install**).
6. Check that it works: start a new chat and type "set up my studio". Claude should ask where you want your My Videos folder.

Good to know:

- Already added an older version? Go to **Customize** > **Plugins**, open the script-to-screen marketplace, and choose **Check for updates**. In Claude Code, type `/plugin marketplace update script-to-screen`. The nine step names replace the old ones.
- Saving files straight into your My Videos folder works in Cowork (which needs a paid Claude plan) and in Claude Code. In regular chat, Claude shows each file and you save it yourself. Every step works either way.
- If Claude doesn't react to "set up my studio", type `/` and pick **set-up-my-studio** from the list. If it isn't there, open **Settings** > **Capabilities** and turn on **Code execution and file creation**.
- If you sign in with a company Claude account, your company may block adding a marketplace. Use a personal account instead.
- If adding the marketplace doesn't work, download these files as one ZIP file instead. Go to the [project page on GitHub](https://github.com/kyle-chalmers/script-to-screen) (the website where these files live), choose **Code**, then **Download ZIP**. Then in **Customize** > **Plugins**, choose **Add** > **Upload plugin** and pick the ZIP file. A company account that blocks plugins blocks this too.

### Path B: Claude Code

Claude Code is the version of Claude that works with files and folders on your computer, in the Code tab of the desktop app or in a terminal (a window where you type commands).

1. Type this and press Enter:
   ```
   /plugin marketplace add kyle-chalmers/script-to-screen
   ```
2. Type this and press Enter:
   ```
   /plugin install script-to-screen@script-to-screen
   ```
3. Start a new session so the skills load.

### Path C: No install (any chat app)

1. Open the skill you need on GitHub:
   - [set-up-my-studio](skills/set-up-my-studio/SKILL.md)
   - [build-my-voice](skills/build-my-voice/SKILL.md)
   - [plan-my-video](skills/plan-my-video/SKILL.md)
   - [write-my-script](skills/write-my-script/SKILL.md)
   - [review-my-script](skills/review-my-script/SKILL.md)
   - [record-my-video](skills/record-my-video/SKILL.md)
   - [edit-my-video](skills/edit-my-video/SKILL.md)
   - [publish-my-video](skills/publish-my-video/SKILL.md)
   - [share-my-video](skills/share-my-video/SKILL.md)
2. Click the copy button at the top right of the file (two overlapping squares; hover over it and it says "Copy raw file").
3. Open a new chat in any AI app and paste it in.
4. Then say what you want, for example "plan my video".

If the chat can't save files, Claude prints each file with its name on the line above. Copy each one into a text file with that name. If your computer adds `.txt` to the end of the name, that's fine. `voice.md` goes in My Videos, and the others go in your video's folder inside it.

## Two ways to start a step

Every step starts one of two ways:

1. Type the plain words, like **plan my video**, and press send.
2. Type `/` and pick the skill from the list, like **plan-my-video**. In Claude Code it shows as **script-to-screen:plan-my-video**, and typing `/plan-my-video` works too.

| Step | Type this | Or pick this after `/` |
|---|---|---|
| 1 | set up my studio | set-up-my-studio |
| 2 | build my voice | build-my-voice |
| 3 | plan my video | plan-my-video |
| 4 | write my script | write-my-script |
| 5 | review my script | review-my-script |
| 6 | record my video | record-my-video |
| 7 | edit my video | edit-my-video |
| 8 | publish my video | publish-my-video |
| 9 | share my video | share-my-video |

## Use it

Setup, once:

1. **set up my studio**: Claude makes your My Videos folder, asks what you'll record on and what you already have, and offers the free tools later steps use, one at a time, only on your yes. Then it checks a short test clip and saves `studio.md`: "Editing: automatic" or "Editing: guided".
2. **build my voice**: you paste a few emails or posts and answer seven questions out loud. Claude saves `voice.md`: your mission, who your videos are for, how you talk and the words you never say.

Pre-production, for each video:

3. **plan my video**: Claude asks your topic, offers a quick look at what customers ask online (every finding linked) or lets you skip it, then asks four story questions you answer out loud. It shows your opening line, your real moment and the order of the video back to you, word for word, and saves `1-brief.md` in a new numbered folder after your yes.
4. **write my script**: Claude shows a short bullet outline first and can read it out loud so you hear the shape. After your yes, it writes `2-script.md` in short numbered takes of about a minute in all, then offers a fresh review (step 5) right away.
5. **review my script**: write my script offers this as soon as your script is saved; say "review my script" to run it any time later. Claude hands your script to a fresh reviewer that hasn't seen the chat that wrote it (where the app can start one; otherwise it gives you one thing to paste into a new chat, or use ChatGPT or Gemini), and you read your script out loud while it works. The reviewer checks for claims that may not be true, lines that pull against your mission, and writing that won't sound like you. It saves `3-review.md` and never changes your script. You decide each finding.

Production:

6. **record my video**: Claude coaches you through sound first, then light and framing, then one take at a time. It saves nothing; your clips go in `takes/`.

Post-production:

7. **edit my video**: if your computer can run the editing programs, Claude cuts your takes into one video with captions and saves them in `edit/`. If not, it gives you a cut list with times and the clicks for a free editor like CapCut or iMovie.
8. **publish my video**: three title options, a description, tags, thumbnail text and a description to paste into an image tool, It saves `4-publish.md` and asks whether to upload now or later, then gives the upload steps and the YouTube settings: some set once, some checked on every video.

Sharing:

9. **share my video**: posts in your voice for the places you already show up, LinkedIn first, with a still or short GIF from your video and the link in the first comment. It saves `5-share.md`. You post them yourself.

## Using it in ChatGPT (or Gemini)

The skills are plain instructions, so they work in other AI apps too. Copy a skill the same way as Path C, then pick one of these:

- **A ChatGPT Project.** In ChatGPT, click **Projects**, then **New project**, give it a name like "Plan my video", open the project's **Instructions**, and paste the whole SKILL.md. Every chat in that project follows it.
- **A custom GPT.** Click **Explore GPTs**, then **Create**, then the **Configure** tab, and paste the whole SKILL.md into **Instructions**. Custom GPT instructions hold about 8,000 characters, and plan-my-video and edit-my-video are longer, so use a Project or the next option for those.
- **The start of a chat.** Paste the whole SKILL.md as your first message, then say what you want.

Use one skill per project or GPT, so each one does one job. If a box says the text is too long, paste the skill as the first message of a chat instead.

Google Gemini works the same way with a **Gem**: create a new Gem and paste the whole SKILL.md into its instructions.

Two things to know:

- These apps print each file for you to save, since they can't save into your My Videos folder. Copy each one into a text file with the name Claude gives it.
- review-my-script is designed to run in a different AI from the one that wrote your script. Writing in Claude and reviewing in ChatGPT or Gemini is a good way to use it.

## Learn more

- [WORKBOOK.md](WORKBOOK.md) walks through the whole process in five sessions, from setup to sharing.
- [RESOURCES.md](RESOURCES.md) lists the tools for recording, editing, captions, thumbnails and Shorts: the ones Kyle uses and easy ones others use.
- [examples/tuesday-pool-care](examples/tuesday-pool-care/) shows every file for one made-up pool service, including a first draft and the review that caught its problems.

## Your files and your privacy

Your files save on your computer. What you say or paste is sent to the AI app you are using, like any chat, so leave out customer names and anything you would not want to share. These skills send nothing anywhere else.

## License

MIT. See [LICENSE](LICENSE).
