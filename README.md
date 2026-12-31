# Interval quiz

A hands-free ear training quiz for musical intervals. It plays two notes on bass or piano, waits while you name the interval out loud, then speaks the answer.

**Open it:** https://ideeeyut.github.io/interval-quiz/

To install it, open that link on your phone. On iPhone, use Share, then Add to Home Screen. On Android, use Install app. After the first load it works offline.

## Modes

- **Hands-free:** runs on its own until you pause it. Not scored.
- **By ear:** tap your answer. Get 8 of your last 10 right to move up a level.
- **Up or down:** say whether two notes are ascending or descending. Also available hands-free.
- **On the neck:** name the interval shown on a bass fretboard.
- **Find the note:** tap the note that completes the interval.

There are eight levels, from octave and perfect 5th up to all twelve intervals. You can also choose the direction, intervals, sound and answer time yourself.

## Development

Static files, no build step. Serve the folder with any web server, such as `python3 -m http.server`.

When you change a file, bump `V` in `sw.js` so that installed copies update.

## Credits

Instrument samples: FluidR3 GM, from [midi-js-soundfonts](https://github.com/gleitz/midi-js-soundfonts), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/us/), trimmed and levelled. Spoken answers were generated with [Kokoro](https://github.com/thewh1teagle/kokoro-onnx).
