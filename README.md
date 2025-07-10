# Hotel self check-in (Android, Kotlin)

_Working notes for a small project. Sample-quality code written against the SDK's Kotlin reference. Pin the aar build you use._

## Where it is at

Compares a live capture with one reference photo for the guest and says pass or fail, with the reason. The use case I had in mind: guests confirm they are the person on the booking at a lobby tablet before a key is issued.

Uses the FaceOnLive Android SDK for detection, templates, liveness and the on-device gallery. SDK repo: https://github.com/FaceOnLive/Face-Recognition-SDK-Android

## What I learned

- Every engine call is off the main thread on `FaceEngine.worker`. Calling from the UI thread freezes the screen.
- More than one face in a frame is a rejection, not a guess. Showing which face to use is on your UI.
- The reference photo's quality caps the result. A blurry ID photo gives low scores for the right person.
- Guests are often tired and in travel clothes with phones in hand; give them a retry before you send them to the desk.

## Rough edges

- No instrumented tests that need a licence, so the SDK calls are only exercised by hand.
- The UI is deliberately plain.
- Thresholds (0.80 match, 0.55 liveness) are a first guess, not a measurement.

## Next

- [x] One reference photo against one live capture
- [ ] Show the reason as a coloured chip instead of plain text
- [ ] Optional second attempt before failing
- [ ] Export the last result as JSON
- [ ] Compare against the front-camera preview instead of a still

## Running it

- **SDK:** Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
- **Licence:** Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`.
- **Build:** Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync.
- **Device:** Run it on a real arm64 phone. The emulator camera is not good enough for liveness.
- **Try it:** Pick a reference photo and a live photo; the result shows up under the buttons.

## See also

Part of a bigger verification flow? There is a server-side agent for the whole thing: [FaceOnLive/idv-agent](https://github.com/faceonlive/idv-agent).
