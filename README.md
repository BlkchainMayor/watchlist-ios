# entrance watchlist alert for iOS

Flags anyone on a small watchlist at an entrance. Written in Swift, targeting iOS.

Each capture is checked against a short list; a hit alerts security rather than blocking the door.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Build and run

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Notes

The engine calls are slow enough that they should never run on the main queue.

## See also

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

Only tested on the hardware I had around, so your mileage may vary.
