# Privacy Policy

**Skeet VR**
Effective 30 November 2026

Skeet VR runs entirely in your phone's browser. It has no accounts, no analytics, no advertising and no server of its
own. This page says what the game uses, what it keeps, and which outside services your browser contacts.

## Summary

- The camera picture is processed on your phone. It is never sent, recorded or saved.
- A few results and settings are kept in your browser on your phone, and nowhere else.
- Nothing is shared unless you copy or save it yourself.

## Camera

With the finger gun or "See my room" switched on, and with your permission, the page uses the phone's rear camera. A
hand-tracking library (Google MediaPipe) runs inside your browser to find your hand. Each picture is examined on the
phone and then discarded. No picture or video leaves the phone, and none is stored.

## Motion sensors

With your permission, the page reads the phone's orientation to follow your head. The readings are used only to draw
the view and are not saved.

## Recording your hand (off unless you switch it on)

With "Record my hand while I play" ticked, the page keeps, in memory only, where the 21 points of your hand were,
where your head pointed, the thumb reading, and when clays flew and shots were fired, for up to about three minutes.
No camera picture is kept. Nothing is sent anywhere: the recording leaves the page only if you press **Save
recording** or **Copy recording**, and it is gone when the page is closed or reloaded. A shared recording shows how
your hand moved and nothing else about you.

## What is kept on your phone

After each round a short record is saved in your browser's local storage (`skeetVRRounds`, at most 200 rounds): the
time, aim mode, clays thrown and hit, shots, how many were fired by thumb and by button, the range of the thumb
readings, how far misses passed from the nearest clay, how often the hand was lost, the frame rate, the screen size
and the camera's name as the phone reports it. The learned thumb levels are saved too (`skeetVRTrigger`, two
numbers), with your settings.

These stay in that browser. **Clear** deletes the rounds. **Copy results** puts them on your clipboard only when you
press it.

## Services your browser contacts

Loading the page fetches files from these services, which see your IP address as any website does:

| Service | What is fetched |
|---|---|
| GitHub Pages | The game itself and the shared VR engine |
| cdnjs (Cloudflare) | The three.js graphics library |
| jsDelivr | The MediaPipe hand-tracking library |
| Google Cloud Storage | The MediaPipe hand-tracking model |

The game sets no cookies.

## Opened from the VR Portal home screen

When the game is opened from the [VR Portal](https://github.com/tbirdpower3000/VR-Portal) home screen it uses the
camera the home screen has already opened, under the same rule: the picture stays on the phone. The home screen has
its own [privacy policy](https://github.com/tbirdpower3000/VR-Portal/blob/main/PRIVACY.md).

## Children

The game is not directed at children and collects no personal information from anyone. Viewer makers publish their
own age and safety advice; please follow it.

## Changes

Changes to this policy are made in this file, with a new date at the top. The file's history is public in the
repository.

## Contact

Questions or concerns: open an issue at <https://github.com/tbirdpower3000/Skeet-Game/issues>.

See also the [safety notes and disclaimer](DISCLAIMER.md).
