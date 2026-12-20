# Purr Machine

**A purring cat for your chest.**

Lie down. Put the phone on your chest. Close your eyes.

Purr Machine plays the recorded purr of a real cat through your iPhone's speaker and
drives the Taptic engine in time with it, so you feel the purr as well as hear it. It is
free, it has no account and no subscription, and it does nothing else.

[App Store](https://apps.apple.com/us/app/purr-machine/id6772356141) ·
[Website](https://markfriedlander.github.io/Purr-Machine/)

---

## Three real cats

Floozy, Nacho and No-No!. The recordings are the actual cats — every breath, every shift,
and in No-No!'s case the jingle of her bell, which is preserved because it is
irreplaceable.

Each cat gets their own purr, their own breath rhythm and their own heart rate, and none
of those are invented. The breath cycle driving each haptic was measured from that cat's
own recording by autocorrelation, so Nacho's rhythm is Nacho's. All three purr at roughly
28 to 29 Hz, which is the fundamental the audio pipeline is built around.

## How the haptics work

Two patterns run on the Taptic engine at once: a continuous purr whose intensity swells
and recedes with the cat's measured breath, and a quieter two-beat heartbeat underneath
it. Each cat has its own intensity, tuned by feel rather than by formula — Mark lay down
with the phone on his chest and said which ones were too subtle, and the numbers moved
until they weren't.

**iOS does not allow custom haptics while the screen is locked.** The audio keeps playing
so you can fall asleep to it; the haptic stops at lock and resumes the moment you wake the
phone. That is a platform limit, not a bug.

## The audio

Each recording goes through a five-step pipeline (`Scripts/process_audio.sh`, ffmpeg):

1. **High-pass at 28 Hz** — removes room rumble from below the purr's fundamental.
2. **Declick** — patches mic bumps without touching broader sounds like rustling sheets.
3. **Dynamic normalisation** — evens out the swings from the microphone moving, while
   leaving the cat's own dynamics alone.
4. **Loudness normalisation to −18 LUFS** — so the three cats are equally loud.
5. **Seamless loop crossfade** — the last half-second fades into a copy of the first, so
   looping leaves no audible seam.

The script is written to be re-run whenever the source recordings change.

## Using it

Tap a cat's name to start, tap it again to stop, or tap a different name to switch. The
bottom button cycles the sleep timer through 10, 20 and 30 minutes and ∞; when the time
runs out, audio and haptics stop together.

## Requirements

iPhone only. The Taptic engine needs iPhone 8 or later, and **Mac and Vision Pro are
deliberately not supported** because they do not have one — half the app would be missing.
System Haptics must be on in Settings → Sounds & Haptics.

## Privacy

Nothing is collected, stored, transmitted or shared. No accounts, no analytics, no
telemetry, no advertising identifiers, no servers. The app does not use your camera,
microphone, contacts, location or health data. Audio plays through your speaker and
haptics through the Taptic engine, and nothing leaves the phone.

Full statement: [privacy](https://markfriedlander.github.io/Purr-Machine/privacy.html)

## Support

[markfriedlander.github.io/Purr-Machine/support](https://markfriedlander.github.io/Purr-Machine/support.html)
[appsbymarkf@gmail.com](mailto:appsbymarkf@gmail.com)

---

*For Floozy, Nacho and No-No!, and those who love them.*

*One of a small family of apps by [Mark Friedlander](https://markfriedlander.github.io/).*
