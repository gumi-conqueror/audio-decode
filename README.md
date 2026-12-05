# audio-decode

Incremental audio decoding through Symphonia, with a native Rust crate and a prebuilt WASM package.
The wrapper code is MIT. Symphonia remains MPL-2.0.

## Scope

Use formats that Symphonia already supports. A new format does not justify another codec toolchain by itself.
The initial selection includes WAV PCM, AIFF PCM, FLAC, Ogg Vorbis, MP3, AAC-LC and ALAC.
AAC supports ADTS and MP4/M4A. HE-AAC, Opus, APE audio and WavPack are not included.
Matroska (MKV/MKA) supports the enabled audio codecs; it does not add Opus support or video playback.
Symphonia's `ape` feature, which this wrapper enables, only reads APE metadata.

The decoder detects file contents and selects one audio track through Symphonia.
For Matroska, an omitted `FlagDefault` can cause selection of the first audio track even when another track is implicitly the default.
Track selection is not exposed by this wrapper. Extract the desired track before decoding if needed.
It returns interleaved Float32 chunks at the decoded sample rate and channel count.
It does not resample, downmix, apply ReplayGain, play audio, or export files.
Callers must apply their own channel and precision policy.
Changing sample rate or channel layout within a stream is an error.
Corrupt packets are reported instead of silently omitted.

MP3 and Vorbis use supported gapless metadata. AAC can retain encoder delay and padding in Symphonia 0.6.1, including in MP4 and Matroska.
Float32 output does not preserve every bit of 32-bit integer PCM.

## Native

Use the `audio-decode` crate from an exact Git revision of this repository.
Cargo compiles it for the application's native target. No platform DLL is required.

```rust
let file = std::fs::File::open("music.flac")?;
let mut decoder = audio_decode::Decoder::open(file)?;
while let Some(samples) = decoder.next_chunk()? {
    // Consume interleaved samples and check cancellation between chunks.
}
```

## Browser and Vite

Install the versioned `.tgz` from this repository's GitHub Release.
Do not install the source checkout as an npm Git dependency: that checkout contains no prebuilt WASM.

```sh
npm install --save-exact https://github.com/gumi-conqueror/audio-decode/releases/download/v0.2.0/gumi-conqueror-audio-decode-0.2.0.tgz
```

Use the decoder inside a module Worker. Set Vite's `worker.format` to `es` when the Worker uses top-level `await`.

```js
import init, { AudioDecoder } from '@gumi-conqueror/audio-decode';
import wasmUrl from '@gumi-conqueror/audio-decode/index_bg.wasm?url';

await init({ module_or_path: wasmUrl });
const decoder = new AudioDecoder(encodedBytes);
try {
  let samples;
  while ((samples = decoder.nextChunk()) !== undefined) {
    postMessage({ samples }, [samples.buffer]);
    // Yield periodically to receive cancellation and progress messages.
  }
} finally {
  decoder.free();
}
```

Vite copies the WASM asset into the application output. Runtime loading uses the application's own URL, without a CDN.
The Worker must allow WebAssembly compilation through its CSP. `wasm-unsafe-eval` permits this without enabling JavaScript `unsafe-eval`.
Each chunk is copied into a new JS Float32Array. It remains valid after the next decode or `free()`.
Dropping the native decoder, freeing the WASM decoder, or terminating its Worker releases input and codec state.

## Development

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) lists every check and its order.
Locally, `npm run test:browser` also needs Chromium: `npm exec -- playwright install chromium`.

## Licensing

The WASM package includes generated `THIRD_PARTY_NOTICES.txt`, full dependency license texts, and exact-version source URLs.
Ship that file with your application's notices: npm metadata names only the MIT wrapper, not the embedded Rust dependencies.
Native applications must include their own notices for their resolved Cargo dependencies.
Codec patent questions are separate from source-code licenses.
