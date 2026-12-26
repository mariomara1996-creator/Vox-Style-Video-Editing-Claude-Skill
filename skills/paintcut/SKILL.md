---
name: paintcut
description: Use when someone wants a short vertical explainer video in a Vox-like documentary style, with black and white halftone cut-outs of historic photos and paintings, yellow highlights, maps, arrows, paper texture, depth, a narrator, sound effects and an ending that loops. Needs Claude Opus 5.6.
---

# Paintcut: short films from historic pictures

Makes a 30 to 45 second vertical film that answers one surprising question. Paintings, photos and maps are cut into paper layers, and everything moves in depth.

The look is Vox-like: it borrows a way of explaining. It is not connected to Vox. Never copy their logo, fonts, yellow bug or branded layouts.

Made for Claude Opus 5.6. If the session runs on another model, tell the person once, before any work, that this skill needs Opus 5.6 and how to switch: `/model` in Claude Code, or the model menu in the app. Continue on another model only if they say so.

The tools below run on the person's computer, so this needs Claude Code or another setup that can run programs there. If you can't, deliver the script, shot list and picture sources, and say what is missing.

## 1. Set up the tools

Check what is installed first. Then tell the person what is missing, how big it is and where it will go, and get a yes before downloading.

**EffectCraft** (animation and rendering; free, open source, Windows, macOS and Linux)
- Download page: https://getartcraft.com/apps/effectcraft
- Source and all builds: https://github.com/storytold/effectcraft/releases/latest
- With Homebrew: `brew install --cask effectcraft` and `brew install effectcraft-cli`
- Use only these. Copies of the project exist under other GitHub names, and they are not the official downloads.
- Connect it to Claude Code:
  - Windows, default folder: `claude mcp add effectcraft -- "$env:LOCALAPPDATA\Programs\ArtCraft\EffectCraft\effectcraft-cli.exe" mcp`
  - Linux, or macOS with the command-line tool installed: `claude mcp add effectcraft -- effectcraft-cli mcp`
- Agent guide: https://github.com/storytold/effectcraft/blob/main/docs/agents.md. It is young software that changes quickly, so read the guide for the installed version instead of trusting remembered commands.
- Useful tools: `run_script` (After Effects-style JavaScript), `render_frame` (look at stills), `renderQueue.add` and `renderQueue.render` (export).

**FFmpeg** (sound mix, paper grain, final file): https://ffmpeg.org/download.html

**Python** with Pillow, NumPy and OpenCV (cutting out and bending pictures): https://www.python.org/downloads/

**A narrator**, one of:
- The person's own recording. This is the most natural.
- Chatterbox, a free AI voice: https://github.com/resemble-ai/chatterbox. MIT licence, no longer maintained, and developed on Python 3.11. Give it its own Python environment and run `pip install chatterbox-tts`. Voice files are several GB, so set `HF_HOME`, `TEMP` and `TMP` first if they must go on a certain drive. Use the built-in voice, or a voice whose owner agreed.

```python
import torchaudio as ta
from chatterbox.tts import ChatterboxTTS
model = ChatterboxTTS.from_pretrained(device="cuda")  # or "cpu" / "mps"
ta.save("line01.wav", model.generate("Your line here."), model.sr)
```

## 2. Agree the brief

If the message doesn't say, settle these with sensible defaults and state them:
- Topic, and the one question the film answers.
- Must-haves in the person's words. If they ask for "a day in the life", the day is the spine of the film. Don't swap in a cleverer angle.
- Logo, and the call to action (default: "Follow for more").
- Music (default: none, only voice and sound effects).
- Size (default: 1080 x 1920, 30 fps).
- Look (default: black, white and one yellow, described in section 7). If the person names other colours or another look, use theirs.

## 3. Check the facts

Find a good source for each claim before writing. Keep a table of claim and source. Say on screen or in the narration when only one source says something, or when a drawing is simplified. No invented quotes and no unsourced numbers.

## 4. Write the script

- Write for a 15-year-old who knows nothing about the topic. If the film can't be retold in two plain sentences, cut facts until it can.
- Open with a question the viewer can picture: "Do you know why workers take the money out of this fountain?" Show the strange thing in the first frame.
- Hold the full answer until about four fifths of the way through. A wrong guess first works well.
- Ten to fifteen short lines. Each line causes the next: so, and, but.
- One idea per shot. The picture shows exactly what is being said, and makes sense with the sound off.
- Turn big numbers into things: 22 tons is about 15 cars.
- The last line leads back into the first question.

Show the script to the person before animating if they want a say in the wording.

## 5. Record the voice first

The voice sets every picture's timing. Make about three takes of each line, check them against the script and keep the best. Slow down anything faster than about 4 words a second. Save the start time of each word, so labels and actions land when they are said.

## 6. Gather the pictures

- People come from real public-domain photos, paintings, engravings and busts, not drawn cartoons or AI portraits. Prefer a clear face, strong light and a pose that already does the action.
- Good sources: Wikimedia Commons, The Met Open Access, the National Gallery of Art, the Cleveland Museum of Art. Check the licence of each file, not just the site.
- Maps come from real map data, such as OpenStreetMap.
- Log title, artist, source link and licence for every picture as you go.

## 7. Set the look, then cut everything into layers

**Default look:** archive pictures printed on paper.
- **Colours:** ink #0E0E0E, paper #F4F3EE, greys between them, and one yellow, #FFD60A. Every photo, painting and map goes black and white.
- **Yellow is the highlighter.** Use it for the one thing the viewer should look at: a marker swipe behind a word, a torn block behind a head, an arrow, a ring, a route. If everything is yellow, nothing is.
- **Halftone:** raise the contrast, then print the picture as round dots at about 45 degrees. On a 1080-wide frame a cell of 6 to 9 pixels reads well. Blend the dots with the grey picture so eyes and mouths stay clear, and look at the face at phone size.
- **Texture:** fine paper grain and a few folds on light areas, a faint dot field on dark ones.
- **Torn paper:** rough white edges between dark and light areas, with a small hard shadow.


- **Places:** never put moving figures on a flat photo. Split the place into sky, buildings, statues, ground and water. Paint in whatever a layer uncovers. Set each layer at its own distance and correct its size, so the picture lines up when the camera rests.
- **People:** outline cleanly, add an even white cut edge and a small offset shadow, and brighten dark pictures so all figures share one light.
- **Joints:** give each figure a few pivots and bend the picture smoothly around them. EffectCraft's puppet pins or a small Python warp both work. Draw an arm's outline well past the hand, or the hand tears off.

## 8. Make everything move

- The camera travels through the layers in every shot: a slow push, a crane or a drift. Near things move more than far things.
- Nothing is ever frozen. Water flows, figures sway, leaves and flags stir, all on short loops.
- An action looks like the action. The arm winds back, swings, and the object leaves the hand at that moment. It lands with a splash or a bounce.
- Hands and feet touch the scene: ripples, dust, shadows.
- Let movement come from this story. Rain, marching, knives or bread each move in their own way.
- Repeated objects are punctuation. Show one to three at a time and let them come to rest. A constant rain of coins looks like spam.
- One clear thing to look at in each shot. Background movement stays slow.

## 9. Explain with graphics

- Maps are dark grey with light streets, or white with grey streets. Start wide on a map, land on the place, then cut to the real thing.
- Routes draw themselves as dotted yellow lines, with a target dot at each end.
- A hand-drawn arrow, ring or underline, with an uneven marker line, goes on the exact detail as it is said. One at a time.
- Titles are heavy, condensed capitals in ink, with a yellow marker swipe behind the key word.
- Labels have two lines: a black bar with white text for the name, a yellow slip below for the date or source.
- Light paper grain over the whole picture, changing about 8 times a second.
- Move through one shot into the next, such as diving into a card. Save paper tears and whips for a change of subject.

**Phone layout:** captions about three quarters of the way down, one phrase at a time. Labels stay 90 pixels from the sides and 130 from the top, measured at the end of the camera move. Never cover a face or number being talked about. A shot under about 1.3 seconds is too short to read a map label.

## 10. Sound

Give every graphic a matching sound: pen for rings, stamp for claims, metal for coins, water for water. Vary the pitch and leave quiet between hits. The voice stays clearly on top. Aim for about -16 LUFS with true peak below -1.5 dB. Use only effects the person has the right to use.

## 11. Close the loop

The last frame matches the first: same shot, pose, camera position and point in the background loops. The logo and call to action come and go before that. Wrap the end of the background sound into the start. Turn motion blur off for the first layer, or the two frames won't match.

## 12. Check before delivering

1. Look at a still from every shot: cut-off labels, torn edges, gaps behind layers.
2. Watch a low-quality draft in motion.
3. Compare the last frame with the first.
4. Check each line of narration against the fact table.
5. Read the script once as the 15-year-old. Cut anything that needs explaining.
6. If you can't listen to audio, say so and ask the person to play it once with sound.

Then render at full quality. If a file must be sent in chat, make a smaller copy too.

## Deliver

- The full-quality MP4 and the EffectCraft project (`.ecproj`).
- A notes file with the narration, fact sources, picture licences and anything simplified.
- A caption credit ready to paste. With OpenStreetMap maps it must include: Map data © OpenStreetMap contributors. CC BY pictures need the author and licence too.
- If the voice is AI-made, remind the person to switch on the AI label when posting on TikTok, Instagram or Facebook.
