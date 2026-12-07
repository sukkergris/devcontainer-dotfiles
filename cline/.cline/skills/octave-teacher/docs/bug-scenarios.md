# Bug scenarios

Plant exactly one bug in code the user already wrote, on a topic from
"Sikkert" or "Usikkert" in the progress file. Give only the symptom. A good
bug produces a plausible wrong result, not just an error message; errors are
for the early modules.

| Topic (module) | Bug | Symptom to report |
| --- | --- | --- |
| Dimensions (1) | Turn a row vector into a column (`'`) before an elementwise operation | "Result is suddenly a matrix" or `nonconformant arguments` |
| `*` vs `.*` (1) | Replace `.*` with `*` or `.^` with `^` | Error, or a scalar where a vector was expected |
| Indexing (1) | `x(0:N)` or `x(2:N+1)` off by one | Index error, or one sample shifted |
| Shadowing (3) | A variable named `sum`, `max`, `i` or `filter` earlier in the script | "max() stopped working" |
| Script workspace (3) | Rely on a variable left over in the REPL that the script never sets | Works for the user, fails after `clear all` |
| Integer types (5) | Make the signal `int16` before scaling | Clipped/saturated values, odd spectrum |
| Clipping (5) | Amplitude 1.5 into `audiowrite` | Warning about clipping, distorted sound |
| Sample rate (5) | Write the wav at 44100 when the signal is generated at 48000 | Tone sounds slightly low; peak at the wrong place |
| Frequency axis (6) | `(1:N)*fs/N` or `fs/N` replaced with `N/fs` | Peak at the wrong frequency |
| FFT length (6) | `fft(y, 256)` with a long signal | Peak found but much too coarse |
| Normalization (6) | Remove division by N or forget factor 2 for one-sided | Amplitude wrong by a factor |
| Filter delay (7) | Remove the group-delay compensation | Output shifted relative to input |
| `filter` arguments (7–8) | Swap `b` and `a`, or `filter(b, 1, x)` for an IIR | Unstable or wrong response |
| Template direction (9) | Remove `fliplr` from the matched filter | Detection peak much weaker or wrong place |
| Energy normalization (9) | Divide by global instead of local energy | `rho` never near 1; threshold fails |
| Division by zero (9) | Silent leading segment (zeros) | `NaN` in `rho`, `max` ignores them silently |
| Phase continuity (10) | Restart phase at each bit | Clicks; extra sidelobes in the spectrum |
| Bit timing (11–12) | Sample at the bit edge instead of the middle | Random bit errors at high SNR |
| SNR definition (13) | Measure SNR per sample instead of Eb/N0 | BER curve shifted from theory |

Ideas beyond the table are welcome. Keep them realistic: bugs the user will
meet again with real audio.
