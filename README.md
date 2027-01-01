# tinyasr — English & Persian edition

This fork retains only the current English (`en-ru-uk.tzf.gz`) and Persian (`fa.tzf.gz`) ASR weights plus the three supporting models (Silero VAD, tinylid and tinypar). English shares weights with Russian and Ukrainian upstream, but this edition exposes only `en` and `fa`. The Rust inference engine is unchanged. The older `en-fa.tzf.gz` is excluded because the current upstream manifest does not advertise it.

**tinyasr** is a lightweight speech recognition library and collection of quantized INT4 Zipformer models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device — mobile, desktop, and browser (WebAssembly).

**Integrating into your app**: [INTEGRATION.md](INTEGRATION.md)

**Live Web Demo**: https://dkaraush.github.io/tinyasr/web/

**HuggingFace**: https://huggingface.co/TelegramMessenger/TinyASR

**Full Benchmark**: https://dkaraush.github.io/tinyasr/benchmark.html




### Features

- **Tiny download & memory footprint**: ~30–38 MiB gzipped models (two ASR files included in this edition), taking around 120 MiB in RAM.
- **Fast on-device inference**: ~48× realtime on Samsung Galaxy Z Fold7, ~155× realtime on Apple Silicon (M5 Pro, 4 threads), ~65× realtime on single-threaded WebAssembly (M5 Pro, relaxed SIMD; ~90×+ with 4 threads in Chrome) in full-context second-pass mode (`beam=4`).
- **Streaming + second pass**: live streaming with real-time updates for the open sentence, plus a higher-accuracy chunked full-context pass over finished recordings with constant ~2–3 MiB audio RAM.
- **Ready-to-use output**: punctuation, capitalization, word timestamps, automatic paragraph splitting for long text (>300 chars via 700 KB `tinypar`), built-in Silero VAD, and end-of-turn detection.
- **Spoken language identification**: `tinylid` (78 languages, 4-bit Whisper-tiny encoder, ~4 MiB) is part of the library, with its own C API (`include/tinylid.h`), and hears only the speech Silero VAD finds (`tinylid_set_vad`, `tinylid_speech`): music, noise and silence are left out.
- **Portable & zero dependencies**: multi-threaded Rust library with SIMD kernels for ARM (`i8mm`, `dotprod`, NEON), x86_64 (AVX-512 VNNI, AVX-VNNI, AVX2, AVX), and WebAssembly (SIMD128, Relaxed SIMD).

### Building (Native)

```bash
cargo build --release --features c-api
# library will be built at target/release/libtinyasr.a
# include headers are at include/tinyasr.h and include/tinylid.h (language identification)
```

### Models

**Full Benchmark**: https://dkaraush.github.io/tinyasr/benchmark.html

<table>
  <thead>
    <tr>
      <th rowspan="2">Size</th>
      <th rowspan="2">Language</th>
      <th colspan="4">FLEURS (WER / CER)</th>
      <th colspan="4">Common Voice 17 (WER / CER)</th>
    </tr>
    <tr>
      <th>tinyasr</th>
      <th>MLKit</th>
      <th>Apple Speech</th>
      <th>Apple Dict</th>
      <th>tinyasr</th>
      <th>MLKit</th>
      <th>Apple Speech</th>
      <th>Apple Dict</th>
    </tr>
  </thead>
  <tbody>
    <tr><td align="right">31.9 MiB</td><td>English</td><td align="right">7.8 / 3.4</td><td align="right">11.6 / 5.6</td><td align="right"><b>7.4 / 3.2</b></td><td align="right">12.1 / 5.6</td><td align="right">13.5 / 6.6</td><td align="right">22.3 / 12.9</td><td align="right"><b>11.7 / 5.8</b></td><td align="right">20.4 / 11.7</td></tr>
    <tr><td align="right">34.2 MiB</td><td>Persian</td><td align="right"><b>5.5 / 1.9</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right"><b>11.7 / 3.1</b></td><td align="right">—</td><td align="right">—</td><td align="right">—</td></tr>
  </tbody>
</table>

### License

tinyasr, including the model files in `models/`, is licensed under the [Apache License 2.0](LICENSE).

Models were trained primarily on [YODAS v3](https://huggingface.co/datasets/espnet/yodas3) (ESPnet, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)), a corpus of Creative Commons-licensed YouTube audio; see the dataset card for per-source attribution. Voice activity detection uses [Silero VAD](https://github.com/snakers4/silero-vad) (MIT).

### Attribution

<a id="uzbek-kotib"></a>
- The Uzbek model was trained in collaboration with [kotib.ai](https://kotib.ai/), which contributed to dataset collection and benchmarking.
