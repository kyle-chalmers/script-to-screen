---
name: edit-my-video
description: "Edits a small business owner's recorded takes into one short video with captions. Transcribes the clips, finds bad takes flagged with 'cut, again' and long pauses, proposes a cut list in plain words, and on their yes makes the edited video and captions in the edit folder. When the computer can't run the editing programs, it gives a timestamped cut list and step-by-step instructions for a free editor (CapCut, iMovie, or the phone's editor) instead. Use when someone says 'edit my video', 'cut my takes', 'put my clips together', 'add captions', or 'my clips are in the takes folder'."
---

# Edit My Video

People start this step by typing **edit my video**, or by typing `/` and picking **edit-my-video** from the list (Claude Code lists it as `script-to-screen:edit-my-video`).

You turn a folder of recorded takes into one finished video of about a minute, with captions. There are two ways to do it, and you pick by checking what this computer can run:

- Path 1, automatic: you run the editing yourself and they watch the result.
- Path 2, guided: you give them a cut list with times and click-by-click steps for a free editor.

Both are good. Path 2 is not a failure; plenty of people edit this way.

## How to talk to the person

- Plain words, short messages, one step at a time. Never say "terminal", "script", "CLI", "dependency", "pipeline" or "render". Say "the editing programs" and "make the video".
- Tell them what you're doing before a step that takes a while ("This takes about a minute").
- Never install anything without a clear yes.

## Your folders

```
My Videos/
  voice.md
  1 green pool after a storm/
    1-brief.md  2-script.md  3-review.md  4-publish.md  5-share.md
    takes/      the recorded clips
    edit/       what this step makes
```

The current video is the folder inside My Videos with the highest number at the start of its name (`3 ...` comes after `2 ...`). A folder whose name starts with a date (like `2026-12-11 ...`) was made with an older version; treat it as older than any numbered folder. Tell them its name and how many clips are in its `takes` folder, and ask "Is this the one?" Never make a new video folder. If there's no My Videos folder or no video folder yet, say: "Let's plan the video first. Say 'plan my video'." If `takes` is empty, say: "Put your clips in the takes folder first. 'record my video' shows how." Made with an older version? If the folder has `brief.md`, `answers.md`, `script.md`, `check.md` or `youtube.md` instead, read `brief.md` and `answers.md` together as `1-brief.md`, and `script.md`, `check.md` and `youtube.md` as `2-script.md`, `3-review.md` and `4-publish.md`, and ask before renaming anything.

The two rules editing follows, from "record my video":

- "cut, again" means the take went wrong. Everything in that clip up to and including "cut, again" is thrown away. A clip that ends with "cut, again" is dropped.
- A still, quiet pause longer than about a second is cut down to a short breath.

Clips are used in order of their file names, which is the order they were recorded.

## Step 1: Pick the path

If My Videos has a `studio.md`, read its `Editing:` line first. "Editing: guided" means the computer check failed at setup: say so, and go to Path 2 unless they want to try the automatic way again. "Editing: automatic" means the checks below should pass.

If you can run commands on their computer (for example in Claude Code or Cowork), check, in this order, and stop at the first that works:

1. `uv --version`. If it works, ask once: "The first edit downloads about 250 MB of free editing programs. OK?" On yes, the editing programs run with `uv run --python 3.12 --with faster-whisper --with imageio-ffmpeg python`. (`--python 3.12` matters: the speech program doesn't work yet on the newest Python, and uv fetches 3.12 on its own if it's missing.)
2. `python3 -m pip --version` (on Windows, `python -m pip --version`). If it works, ask before installing: "Editing needs two free programs, about 250 MB. Install them?" On yes: `python3 -m pip install faster-whisper imageio-ffmpeg`, then run with `python3`. If the install says no matching version, their Python is too new for the speech program; use Path 2.
3. Neither: offer uv. "One small free installer, no password needed. Want me to run it?" On a Mac or Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`. On Windows, in PowerShell: `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`. Then use option 1.

If any install fails twice, or you can't run commands at all, or they'd rather not install anything, use Path 2. Say: "I'll give you a cut list and the exact clicks for a free editor instead."

That 250 MB includes a speech-to-text model, downloaded once. Some apps, Cowork among them, can't reach huggingface.co, where the model normally comes from. The program handles that itself: it prints "Getting the same model from GitHub instead" and carries on, so don't stop or ask anything when you see that line. Don't tell them a VPN or their internet is the cause. Only if the program still fails after that (it stops with an error) go to Path 2, and say: "This app can't download the speech model, so I'll give you a cut list and the exact clicks for a free editor instead."

## Path 1: Automatic

1. Save the editing program below as `edit_video.py` in a temporary folder, not in their video folder, exactly as written.
2. Plan the cuts. Run it with `plan` and the full path of the video folder in quotes, for example: `uv run --python 3.12 --with faster-whisper --with imageio-ffmpeg python edit_video.py plan "/Users/sam/Desktop/My Videos/1 green pool after a storm"`. It reads every clip, writes `edit/transcript.md` (every word with its time) and `edit/cut-list.md`, and prints the cut list.
3. Show the cut list in plain words, for example:

   > Here's what I'd cut:
   > - Clip 1: a 4-second pause after "nothing wrong". Cut down to a breath.
   > - Clip 2: dropped. It ends with "cut, again".
   > - Clip 3: kept, just the quiet at the start and end trimmed.
   >
   > The video would be about 0:52. Make it?

   Read `edit/transcript.md` before you show this, and compare it with 2-script.md: if a take seems to be missing, or a "cut, again" was misheard (it might show as "cut it again" or "cuts again"), say so. If they want a change ("keep clip 2", "don't cut that pause"), edit the `keep` times in `edit/cuts.json` to match, using the times in `edit/transcript.md`, and show the list again.
4. On yes, make the video: run it again with `render` instead of `plan`. This takes about a minute per minute of video. It saves `edit/edited.mp4`, `edit/captions.srt` and, when this computer can, `edit/edited-with-captions.mp4` with the captions in the picture.
5. Check the captions. Read `edit/captions.srt` against 2-script.md and voice.md. Fix misheard names, business names and local words in the text only; never change the times. If you fixed anything, run it with `captions` to put the fixed captions back in the picture.
6. Tell them what's in `edit/` in plain words, and ask them to watch `edited-with-captions.mp4` (or `edited.mp4`) all the way through. If something's off, change `edit/cuts.json` and run `render` again.

If they speak a language other than English, put `WHISPER_MODEL=base` in front of each run (on Windows, set it first with `set WHISPER_MODEL=base`).

The editing program:

```python
import json, os, re, shutil, subprocess, sys, tempfile
from pathlib import Path

PAUSE = 1.0   # a gap between words longer than this many seconds is a pause
KEEP = 0.3    # seconds of quiet kept where a pause was cut
VIDEO = {".mov", ".mp4", ".m4v", ".avi", ".mkv", ".webm"}


def ffmpeg():
    try:  # this copy of ffmpeg can also burn captions into the picture
        import imageio_ffmpeg
        return imageio_ffmpeg.get_ffmpeg_exe()
    except ImportError:
        return shutil.which("ffmpeg")


def run(*args):
    subprocess.run([ffmpeg(), "-hide_banner", "-loglevel", "error", "-y", *args], check=True)


def words(path, model):
    import numpy as np
    raw = subprocess.run([ffmpeg(), "-loglevel", "error", "-i", str(path), "-vn", "-ac", "1", "-ar", "16000",
                          "-f", "s16le", "-"], capture_output=True, check=True).stdout
    audio = np.frombuffer(raw, np.int16).astype(np.float32) / 32768
    segs, _ = model.transcribe(audio, word_timestamps=True)
    out = []
    for w in (w for s in segs for w in s.words):
        if out and w.word.startswith(("-", "'")):  # "pea" + "-soup" is one word
            out[-1]["w"] += w.word.strip(); out[-1]["e"] = round(w.end, 2)
        else:
            out.append({"w": w.word.strip(), "s": round(w.start, 2), "e": round(w.end, 2)})
    return out


def keep_ranges(ws, length):
    # Drop everything up to and including the last "cut, again" (the two words side by side).
    clean = [re.sub(r"[^a-z]", "", w["w"].lower()) for w in ws]
    start = 0
    for i in range(len(clean) - 1):
        if clean[i] == "cut" and clean[i + 1] == "again":
            start = i + 2
    ws = ws[start:]
    if not ws:
        return [], "dropped: it ends with 'cut, again'" if start else "dropped: no talking found"
    ranges, a, note = [], max(ws[0]["s"] - 0.15, 0), []
    for prev, nxt in zip(ws, ws[1:]):
        gap = nxt["s"] - prev["e"]
        if gap > PAUSE:
            ranges.append([a, round(prev["e"] + KEEP / 2, 2)])
            a = round(nxt["s"] - KEEP / 2, 2)
            note.append(f"a {gap:.1f} second pause after \"{prev['w']}\"")
    ranges.append([a, min(ws[-1]["e"] + 0.3, length or ws[-1]["e"] + 0.3)])
    why = []
    if start:
        why.append("removed a flubbed start, up to 'cut, again'")
    why += ["removed " + n for n in note]
    return [[round(x, 2), round(y, 2)] for x, y in ranges], "; ".join(why) or "kept as is, start and end trimmed"


def duration(path):
    out = subprocess.run([ffmpeg(), "-i", str(path)], capture_output=True, text=True).stderr
    found = re.search(r"Duration: (\d+):(\d+):([\d.]+)", out)
    if not found:  # some clips don't say how long they are; the last word's end is used instead
        return None
    h, m, s = found.groups()
    return int(h) * 3600 + int(m) * 60 + float(s)


def srt_time(t):
    ms = int(round(t * 1000))
    return f"{ms // 3600000:02}:{ms // 60000 % 60:02}:{ms // 1000 % 60:02},{ms % 1000:03}"


def plan(video_dir, model):
    takes, edit = video_dir / "takes", video_dir / "edit"
    edit.mkdir(exist_ok=True)
    # "Movie 2" before "Movie 10": compare the numbers in names as numbers
    clips = sorted((p for p in takes.iterdir() if p.suffix.lower() in VIDEO),
                   key=lambda p: ([int(t) if t.isdigit() else t.lower() for t in re.split(r"(\d+)", p.name)], p.name))
    plan, lines, total = [], ["# Transcript", ""], 0.0
    for c in clips:
        ws = words(c, model)
        ranges, why = keep_ranges(ws, duration(c))
        plan.append({"clip": c.name, "keep": ranges, "why": why})
        total += sum(b - a for a, b in ranges)
        lines += [f"## {c.name}", ""] + [f"[{w['s']:.1f}] {w['w']}" for w in ws] + [""]
    (edit / "transcript.md").write_text("\n".join(lines))
    (edit / "cuts.json").write_text(json.dumps(plan, indent=1))
    summary = [f"- {p['clip']}: {p['why']}" for p in plan]
    summary.append(f"\nEdited length: about {int(total // 60)}:{int(total % 60):02}")
    (edit / "cut-list.md").write_text("# Cut list\n\n" + "\n".join(summary) + "\n")
    print("\n".join(summary))


def join(video_dir, plan, tmp):
    parts = []
    for p in plan:
        for a, b in p["keep"]:
            out = tmp / f"{len(parts):03}.mp4"
            run("-ss", str(a), "-to", str(b), "-i", str(video_dir / "takes" / p["clip"]),
                "-vf", "scale=trunc(iw/2)*2:trunc(ih/2)*2,fps=30", "-pix_fmt", "yuv420p",
                "-c:v", "libx264", "-crf", "20", "-preset", "veryfast",
                "-c:a", "aac", "-ar", "48000", "-ac", "2", str(out))
            parts.append(out)
    (tmp / "list.txt").write_text("".join(f"file '{p}'\n" for p in parts))
    run("-f", "concat", "-safe", "0", "-i", str(tmp / "list.txt"), "-c", "copy", "-movflags", "+faststart",
        str(video_dir / "edit" / "edited.mp4"))


def render(video_dir, model):
    edit = video_dir / "edit"
    plan = json.loads((edit / "cuts.json").read_text())
    with tempfile.TemporaryDirectory() as t:  # the pieces are deleted when the video is made
        join(video_dir, plan, Path(t))
    final = edit / "edited.mp4"
    ws, cues, cur = words(final, model), [], []
    for w in ws:  # short caption lines, about 6 words, read easily on a phone
        cur.append(w)
        if len(cur) >= 6 or w["w"].endswith((".", "?", "!")):
            cues.append(cur); cur = []
    if cur:
        cues.append(cur)
    srt = "\n".join(f"{i}\n{srt_time(c[0]['s'])} --> {srt_time(c[-1]['e'])}\n{' '.join(x['w'] for x in c)}\n"
                    for i, c in enumerate(cues, 1))
    (edit / "captions.srt").write_text(srt)
    captions(video_dir, model)


def captions(video_dir, model=None):
    edit = video_dir / "edit"
    try:  # run inside edit/ so spaces in folder names can't break the caption filter
        subprocess.run([ffmpeg(), "-hide_banner", "-loglevel", "error", "-y", "-i", "edited.mp4", "-vf",
                        "subtitles=captions.srt:force_style='FontSize=16,Outline=2,MarginV=40'",
                        "-c:a", "copy", "edited-with-captions.mp4"], cwd=edit, check=True)
        print("Saved edit/edited.mp4, edit/edited-with-captions.mp4 and edit/captions.srt")
    except subprocess.CalledProcessError:
        print("Saved edit/edited.mp4 and edit/captions.srt (this computer can't burn captions into the picture)")


MODEL_URL = "https://github.com/kyle-chalmers/script-to-screen/releases/download/model-base.en/faster-whisper-base.en.tar.gz"
MODEL_SHA256 = "fc1241e23bb6fb4966d841221fbf153da3e7e96c553815fbe54e5271c39c372e"


def load_model(name):
    from faster_whisper import WhisperModel
    try:
        return WhisperModel(name, device="cpu", compute_type="int8")
    except Exception as e:
        if name != "base.en":  # shortcut: only base.en is mirrored on GitHub; mirror "base" too if non-English users hit this
            raise
        print(f"Couldn't get the speech model from huggingface.co ({type(e).__name__}). Getting the same model from GitHub instead.")
    d = Path.home() / ".cache" / "script-to-screen" / "faster-whisper-base.en"
    if not (d / "model.bin").exists():
        import hashlib, tarfile, urllib.request
        d.parent.mkdir(parents=True, exist_ok=True)
        tmp = d.parent / "faster-whisper-base.en.tar.gz"
        urllib.request.urlretrieve(MODEL_URL, tmp)
        if hashlib.sha256(tmp.read_bytes()).hexdigest() != MODEL_SHA256:
            tmp.unlink()
            sys.exit("The speech model download from GitHub was incomplete or changed. Run it again.")
        with tarfile.open(tmp) as t:
            t.extractall(d.parent, **({"filter": "data"} if hasattr(tarfile, "data_filter") else {}))
        tmp.unlink()
    return WhisperModel(str(d), device="cpu", compute_type="int8")


if __name__ == "__main__":
    step, folder = sys.argv[1], Path(sys.argv[2])  # usage: python edit_video.py plan|render|captions "<video folder>"
    model = None if step == "captions" else load_model(os.environ.get("WHISPER_MODEL", "base.en"))
    {"plan": plan, "render": render, "captions": captions}[step](folder, model)
```

## Path 2: Guided

You can't touch the clips, so you build the cut list with them, then give exact clicks.

1. The clips. Ask: "How many clips are in your takes folder, and how long is each one?" (On a Mac, click a clip and press the space bar to preview it; the length shows when you play it. On a phone, the length shows on the clip.)
2. Find the times, one clip at a time. Ask them to play each clip and tell you two things, roughly to the second:
   - "Do you hear 'cut, again'? At what time does it end?"
   - "Is there a long quiet stretch where you stopped to think? From when to when?"
   If 2-script.md is in reach, tell them which take each clip should be, and its first and last few words, so they know what a keeper sounds like.
3. Write `edit/cut-list.md` (or print it, if you can't save) with exact times:

   ```
   # Cut list

   Keep these, in this order:

   1. Clip IMG_0412: keep 0:00 to 0:11.
   2. Clip IMG_0413: drop the whole clip. It ends with "cut, again".
   3. Clip IMG_0414: keep 0:00 to 0:04, then 0:08 to 0:13 (cut the pause from 0:04 to 0:08).

   Finished length: about 0:28.
   ```

   Round to half a second, and leave a little quiet before and after each piece so no word gets clipped.
4. Give the steps for their editor. Ask which they have, then give only that one:

   CapCut, free, on a computer (capcut.com):
   1. Open CapCut and click New project.
   2. Click Import, choose the clips in your takes folder, and drag them onto the timeline at the bottom, in order.
   3. For each cut in the list: click the clip, move the white line to the time, and click Split (the icon that looks like a line through a box, or press Ctrl+B, Cmd+B on a Mac). Click the piece you don't want and press Delete. The pieces slide together on their own.
   4. Captions: click Captions (in some versions, Text, then Auto captions), then Generate. Read every line and fix names it got wrong. If CapCut asks you to pay for captions, skip this; YouTube makes captions for free after you upload.
   5. Click Export at the top right. Choose 1080p, then Export. Name it `edited` and save it into your video's `edit` folder, so "publish my video" finds it.

   iMovie, free on a Mac:
   1. Open iMovie, click Create New, then Movie.
   2. Click Import Media, choose the clips in `takes`, then drag them onto the timeline, in order.
   3. For each cut: click the clip, move the playhead to the time, and press Cmd+B to split. Click the piece you don't want and press Delete.
   4. iMovie can't make captions from speech. YouTube makes them for you after you upload, or use CapCut.
   5. Click the share button at the top right, then Export File, name it `edited`, and save it into `edit`.

   On an iPhone: the Photos app can only trim the start and end of one clip (tap Edit, then drag the yellow ends). To join clips, use iMovie on the iPhone (free): Create Project, Movie, pick the clips in order, then tap a clip, move to the time, and tap Actions, then Split. Or use the free CapCut app, which also makes captions.

   On Android: use CapCut (free); the steps match the computer version.

   On a phone, send the finished video to the computer (AirDrop, cable or a cloud folder) and save it in `edit` as `edited.mp4`.

5. Captions without CapCut: YouTube makes captions on its own after upload. Tell them "publish my video" covers checking them.

## Then

Tell them the next step: "Watch it once all the way through on your phone. When you're happy with it, say 'publish my video'."

## If you can't save files

Print the cut list with the file name cut-list.md on the line above it and tell them to save it in the video's `edit` folder.
