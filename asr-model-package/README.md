# ASR model package

A compact, streaming, on-device Arabic automatic speech recognition (ASR)
model in ONNX Runtime (`.ort`) format, packaged for CDN distribution.

## What's in here

- `model.tar.xz.part000`
- `model.tar.xz.part001`

These two files are a single `xz`-compressed tar archive (`model.tar.xz`,
compression level 6), split into chunks no larger than 19,000,000 bytes
(19 MB decimal) so each individual file stays safely under common CDN
per-file size limits (e.g. jsDelivr's GitHub-backed CDN). Reassembling
them (see below) reconstructs the exact original archive byte-for-byte.

## Putting it back together

1. Download both part files into the same directory.
2. Concatenate them back into the archive, in order:

   ```bash
   cat model.tar.xz.part000 model.tar.xz.part001 > model.tar.xz
   ```

   On Windows (PowerShell):

   ```powershell
   cmd /c copy /b model.tar.xz.part000+model.tar.xz.part001 model.tar.xz
   ```

3. (Recommended) Verify the reassembled archive is intact before trusting
   it, by comparing its checksum against the one below:

   ```bash
   sha256sum model.tar.xz
   # expect: bf0328d715a9efc4cf94596b396f3aae91a8a81e6e1942e402d724e5c94b4c21
   ```

4. Extract it:

   ```bash
   tar xf model.tar.xz
   ```

   This produces an `ar-streaming-compact/` directory containing the model
   files listed below.

## Checksums

| File | Size | SHA-256 |
|---|---|---|
| `model.tar.xz.part000` | 19,000,000 B | `dc697dd4c5df8499caa38f767170815f363a3c2bf12f26d0c4fad8b76867777d` |
| `model.tar.xz.part001` | 6,675,056 B | `52b9288c7eb0b8fef335752e46043421649ffb2a76fc99104627fa1746759e2e` |
| `model.tar.xz` (reassembled) | 25,675,056 B | `bf0328d715a9efc4cf94596b396f3aae91a8a81e6e1942e402d724e5c94b4c21` |

## Contents of `ar-streaming-compact/` after extraction

| File | Size | SHA-256 |
|---|---|---|
| `adapter.ort` | 1,318,472 B | `9c1278a338b4ff268fc5741be01446d56ca9cba9ff5f4a75c5e1b2c2e2739361` |
| `cross_kv.ort` | 1,288,120 B | `e317af289233894f49da429d4561150c2f61ca86c1b9ca91c6edd3fb4fdeecb5` |
| `decoder_kv.ort` | 19,717,336 B | `5c9a2bf2d9fc543fd4596b3ab4ab8d09f791aac5682eb1379fd8d59e34237db0` |
| `encoder.ort` | 7,772,792 B | `6785ca9932d59265375249a8f3bc62f8333fb4dee6ab7db8dfd6f1daef66f59e` |
| `frontend.model.ort` | 23,176 B | `04c552e66efe3f7206d0a69779864f93bf3cfaf2fa595c9ce5101c8e3854a414` |
| `streaming_config.json` | 509 B | `d31afd7c2dd5ee9ae3fa232312c5b42cb3e4fe1c6e9c53d885f2bea63023790a` |
| `tokenizer.bin` | 135,726 B | `3acea39a89cdf44fa11f10bfdd7d05d9015d901999f8c8fa18988f19dcc6b267` |
| `manifest.json` | -- | machine-readable copy of the size/checksum table above |

`manifest.json` lists the same per-file name/size/sha256 data in JSON, for
an app to fetch once and use to drive its own download + integrity check
of the individual model files (as an alternative to downloading and
extracting this tar archive).

## Changes from the previous package

- Dropped `frontend.weights.ort`: it only ever supplied 3 constant tensors
  to `frontend.model.ort` (it's a zero-input graph with no per-call data),
  so consuming apps extract those once and ship them directly rather than
  downloading and running that graph on every load.
- Renamed the model directory (was `tiny-streaming-ar`).
