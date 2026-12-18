title: Shorts
kind: Other
status: In development
order: 8
tagline: A Mac program that turns a list of fun facts into finished YouTube Shorts, voice and all.
platforms: Mac
stack: Swift, AVFoundation
image: shorts.png
---

Shorts makes short videos for YouTube. I write a few facts in a file, like
three facts about the Rams or four facts about space, and pick two colours. The
program turns each list into a tall video with a voice reading it, captions
that light up as the words are said, and a "follow for more" card at the end.

## What it does

- **One file holds every video.** Each one has a title, a little label at the
  top, its colours, its hashtags, and the lines to read out. I made six so far:
  the Rams, space, animals, food science, history and study tips.
- **The Mac reads it out loud.** It uses the voice that is already built into
  the Mac, so there is no recording and no microphone.
- **Words light up as they are spoken.** The word being said turns a bright
  colour, the ones already said turn white, and the rest stay faded, like
  karaoke.
- **Little things keep it moving.** An emoji pops in for each fact and bobs up
  and down, the background slowly turns, a counter says which fact you are on,
  and a bar along the bottom fills up as the video plays.
- **It writes the upload for me.** Next to each video it saves a text file with
  the title, the description and the hashtags, ready to paste into YouTube.

## The tricky part

The hard part was making the captions keep up with the voice. The Mac voice
will read a sentence and save it as sound, but it does not tell you when each
word is said. So I could not just ask it which word it was on.

What I can find out is how long each sentence takes. So the program reads one
line at a time, measures how many seconds that line lasted, and then guesses
the rest. A word with more letters takes longer to say, so if a word is one
tenth of the letters in the line, it gets one tenth of the time. It is a guess,
but it lands close enough that it looks right when you watch it.

That plan also gave me a strange problem with numbers and letters. The Rams won
Super Bowl LVI, and that is how it should look on screen. But the voice tried
to read "LVI" as a word. So a line can now have two versions: one to show, and
one to say out loud, where it says "Super Bowl 56" instead.

Every frame is drawn by the program itself, thirty of them for every second of
video. Each one is drawn on a picture the same size as a phone screen, and then
the frames and the voice are glued together into one file at the end.
