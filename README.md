# iOS — Benefits claim check

Verifies a claimant when a benefit is first requested. Written in Swift, targeting iOS.

The claimant uploads an ID and selfie once, and the match is filed with the claim.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Setup

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Worth knowing

The engine calls are slow enough that they should never run on the main queue.

## Going further

See https://github.com/faceonlive/idv-agent for a ready-made identity-verification agent when a single use case isn't enough.

Only tested on the hardware I had around, so your mileage may vary.
