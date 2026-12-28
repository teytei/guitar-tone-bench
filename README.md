# Guitar tone bench

A guitar effects generator that runs in the browser. Describe a tone in words or load a guitar recording, and it sets up a virtual pedalboard: compressor, drive, EQ, amp cab, chorus, tremolo, delay and reverb. Tweak the pedals while it plays, then export the result as an MP3.

It also translates each tone into a starting preset for the Fender Mustang LT25: amp model, knob values and one effect per slot.

## Use

Open `index.html` in a browser. It is a single file with no build step.

## Notes

- Outside Claude, "Generate effects" matches keywords in the description (blues, metal, clean, fuzz, ambient, surf, 80s chorus and so on).
- Live input needs microphone permission and a page served over HTTPS or localhost.
- LT25 values are a starting point. Fine-tune by ear on the amp.
