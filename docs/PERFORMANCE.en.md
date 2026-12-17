<p align="right">
  <a href="PERFORMANCE.md">Español</a> · <strong>English</strong>
</p>

# Performance

[← Overview](../README.en.md) · [Documentation index](README.en.md)

## Windows Release · Local build 1.0.5

Measurements came from an instrumented build during patch review, before the final lineup changes. Median time from startup to Home was **1.85 s**. Individual screens were measured separately.

| Operation | First open | Median on reopening |
| --- | ---: | ---: |
| Updates | 26.50 ms | 26.21 ms |
| Build selector | 67.96 ms | 26.67 ms |
| Smogon | 26.17 ms | 25.56 ms |
| Showdown | 26.34 ms | 25.74 ms |
| Tournaments | 28.16 ms | 26.63 ms |
| Battle editor | 36.73 ms | 27.22 ms |

Peak resident memory was 245.96 MiB and peak private memory was 1,023.96 MiB. These metrics measure different things. The three measured cycles showed no sustained growth. This was a short Windows sample.

## MegaTeams · On-demand loading

The initial integration produced 256 samples with Mawile A in Singles and Delphox A in Doubles. Median profile reopening times over ten repetitions were **21.68 and 22.62 ms**, respectively. Switching from Spanish to Japanese took **67.28 and 68.28 ms**. The reader logged 50 logical reads and four decompressions. The instrumentation did not count physical disk operations.

Both teams were measured in the same process, with Mawile first. Cache state and order affect first opens. In a separate check after the nature and SP changes, median time to switch back to Spanish increased by 5.86–6.74 ms. Both observations are retained with their context.

The following study covers a different platform and date.

## Android startup case

**Study date: 24 August 2026**, before 1.0.1. Base revision: a9930d4c5406642ff5557f8a044155e0d2f6507d. Profile APK on an Android 16/API 36 x86_64 emulator, 1080 × 2400 at 420 dpi/60 Hz, Impeller/OpenGLES; Flutter 3.44.6 and Dart 3.12.2. Hardware-backed emulator rendering used an NVIDIA GTX 1070. This is neither a HOST-only benchmark nor physical Android evidence.

Before and first after series used 10 cold, 10 warm and 5 force-stop launches; one invalid force-stop sample in the first after series was excluded. The later repeat obtained all 25 valid samples. The repeated cold median worsened to **6.121 s** under memory/swap pressure. No recent 1.0.1 benchmark is claimed.

The audit identified native audio initialisation on the critical path even when playback was unnecessary. That path was changed to reach the first useful frame before starting the native audio backend.

First comparable emulator series; P50 is the median:

| Metric | Before P50 | After P50 | Change |
| --- | ---: | ---: | ---: |
| Cold Android `TotalTime` | 5.118 s | 3.853 s | −24.7% |
| Warm `WaitTime` | 206 ms | 50 ms | −75.7% |
| Engine → first frame | 3.692 s | 0.395 s | −89.3% |
| Engine → useful tree | 3.722 s | 0.442 s | −88.1% |
| Engine → first useful raster | 4.251 s | 1.811 s | −57.4% |
| Median skipped frames | 196 | 57 | −70.9% |

## Important limitation

These numbers **did not declare Android startup universally solved**. A repeat on the same virtual device showed platform degradation under memory and swap pressure. End-to-end launch time worsened even though the Flutter portion remained substantially improved. Platform presentation and application work are distinct metrics.

## Method and scoped change

The audit combined Android launch timings, logcat timestamps, Flutter timeline markers, memory/process snapshots and repeated cold/warm runs. It also checked for expensive catalogue loading or workers unexpectedly appearing at startup.

```text
Simplified path of the historical change:
Android → Flutter → runApp → Home → first frame
                           ├─ data / preferences: asynchronous
                           └─ native audio: after explicit activation
```

This explains that change; it does not replace the startup contract of later versions, including storage migrations.

## What it demonstrates

App-controlled critical-path work improved substantially in that series. Total Android presentation remained sensitive to the environment. Improvement and limitation are published together; first-frame timing is not turned into a promise of complete startup time.

[Validation & QA](VALIDATION.en.md) · [Architecture](ARCHITECTURE.en.md)
