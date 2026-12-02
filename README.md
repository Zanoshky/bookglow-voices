# Bookglow voices

The natural voice files the Bookglow reading app downloads when a listener picks a voice. They are kept here,
outside the app, so the app stays a few megabytes and nobody downloads a voice they did not choose.

Each file is attached to a release. The app pins the release, the size and the SHA-256 of every file (listed in
`manifest.json`) and refuses any file that does not match.

| Voice | Files | Size | Licence |
|-------|-------|------|---------|
| Heart (English) | `heart-*` | 360 MB | Kokoro 82M by hexgrad, Apache 2.0 (`LICENSE-kokoro`) |
| Ten voices (11 languages) | `multi-*` | 145 MB | Supertonic 3 by Supertone, OpenRAIL-M for the model (`LICENSE-supertonic`), MIT for the packaging (`LICENSE-supertonic-code`) |

The files are the int8 and fp32 ONNX exports packaged by [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)
(Apache 2.0), unchanged.

Use of the Supertonic model is bound by the use restrictions in `LICENSE-supertonic`. The voices are synthetic
voices, not real people.
