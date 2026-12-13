# Tripwire

A rep counter that works by watching one small patch of background.

On the last few reps of a set, the count is the first thing to go. You are under
the bar, breathing hard, and somewhere between rep 7 and rep 9 the number
evaporates. This counts for you.

## How it works

Point the phone at the machine. Tap the spot in the air where the plate passes.
Press start.

From then on the app watches one small square of background — a few centimetres
of wall — and remembers what it looked like when nothing was there. Sixty times a
second it asks a single question: *is this still the same colour?* When the plate
sweeps through the spot, the colour changes, the count goes up, and the phone
says the number out loud.

There is no AI, no pose estimation, no model of the body, and no network traffic
after load. It is an optical tripwire: one patch of wall, one question, one
answer. It does not know what a bench press is — only that something crossed the
line.

Which is also why it works on a weight stack, a cable handle, or a cat.

## Privacy

- **No network requests after the page loads.** The only external file is
  `drum.svg`, served from the same origin, and it is decoration.
- **No account, no analytics, no tracking, no server.** Everything runs in the
  page.
- **The camera stream is read locally into a canvas.** Nothing is recorded,
  nothing is uploaded. Search for `getUserMedia` in `index.html` — it appears
  once, and every frame after that is read with `getImageData`.

The most honest proof is that the whole app is one readable file. Nothing is
minified.

## Running it

Any static host works. It needs **HTTPS**, because browsers refuse camera access
without it — so `python -m http.server` on a LAN address will not work, for that
exact reason.

Live demo: <https://tripwire.canhhuanvt.workers.dev>

## Open it in a real browser

Scan the QR with the camera app, or paste the URL into Safari or Chrome.

Do **not** open it from a link forwarded inside Zalo, Facebook or Instagram.
Those apps open links in their own embedded browser, where the camera behaves
differently — it promotes the preview into a system video player. That is the
host app's behaviour, not this app's, and it cannot be fixed from inside the
page.

## Using it

1. Open the page and allow the camera.
2. Tap the spot the plate passes through — empty background, not the plate
   itself.
3. Press START. Press it again to stop; RESET clears the count.
4. **GUIDE TO USE APP** turns every control into an explanation of itself.

A few settings worth knowing about:

| setting | what it does |
|---|---|
| **TRACK** | `SCENE DIFF` compares against empty background. `OBJECT PRESENCE` compares against the object itself, for when the thing rests on the spot between reps. |
| **COUNT** | `ONE-WAY` counts every pass. `ROUND-TRIP` counts every second pass, for lifts where the thing crosses the wire both ways. |
| **FIRST TRIP** | `IGNORE` swallows the first crossing after arming — for unracking. |
| **ZONE** | How much of the picture is measured, from a speck to the whole frame. |
| **ZOOM** | Display magnification only. It does not change what is measured. |

## Licence

MIT. See [LICENSE](LICENSE).
