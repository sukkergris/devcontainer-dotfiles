# Curriculum

Each module is one or two sessions. Lab folder: `lab/<NN>-<emne>/`.
The order matters: every module uses the previous ones. Part A is Octave,
part B is DSP, part C builds the modem. Skip or compress modules the user
already masters (check with a 2-question quiz, not by asking "do you know X").

## A. Octave

**0 Setup og arbejdsgang**
REPL vs. script vs. function file, `help`, `doc`, `which`, `lookfor`, tab
completion, `whos`, `clear`, `pkg list`. `~/.octaverc` loads the packages.
Task: a script printing Octave's version and the version of `signal`.

**1 Vektorer og matricer**
Row vs. column vectors, `:` ranges, `linspace`, `zeros/ones`, indexing from 1,
`end`, `size/numel/length`, `*` vs `.*`, `'` vs `.'`, broadcasting.
Task: build a time axis `t` for 10 ms at 48 kHz and a 1 kHz sine on it.
Acceptance: `numel(t) == 480`, the sine starts at 0.

**2 Vektorisering og logisk indeksering**
Logical masks, `find`, `any/all`, `cumsum`, `diff`, replacing loops.
`tic/toc` to compare. Task: count zero crossings in a noisy sine, loop and
vectorized versions, same result.

**3 Funktioner**
Function files, multiple outputs, `nargin` defaults, anonymous functions,
function handles, local functions, script vs. function workspace.
Task: `y = tone(f, dur, fs)`, used in all later modules.

**4 Plot og debugging**
`plot`, `stem`, `subplot`, `xlabel/title/legend`, `hold on`, `print -dpng`.
Debugging: `keyboard`, `dbstop in <fn> at <line>`, `dbstep`, `dbquit`.
Task: plot the first 2 ms of `tone(1000, 0.1, 48000)` with time in ms.

## B. DSP

**5 Sampling og aliasing**
Sample rate, Nyquist, aliasing seen in practice: sample 30 kHz at 48 kHz.
Audio: `audiowrite('x.wav', y, fs)`, values in [-1, 1], play on the host
with `pw-play`. Task: predict the alias frequency on paper, then verify.

**6 FFT og spektrum**
`fft`, frequency axis `(0:N-1)*fs/N`, `fftshift`, one-sided magnitude,
normalization, resolution `fs/N`, leakage, windows (`hann`).
Task: `[f, X] = spectrum(y, fs)` and find the peak of a 1200 Hz tone within
±fs/N.

**7 Foldning og FIR-filtre**
Convolution as a sum, `conv` vs. `filter`, impulse response, `fir1`,
`freqz`, group delay (N-1)/2 for linear-phase FIR.
Task: low-pass a mix of 1200 Hz + 5 kHz, keep 1200 Hz, compensate the delay.

**8 IIR-filtre**
Difference equations, `butter`, poles/zeros (`zplane`), stability, `filtfilt`
(zero phase, offline only). Task: same as 7 with `butter`; compare order and
delay with the FIR.

**9 Korrelation og matched filter**
Cross-correlation, `xcorr`, matched filter = filter with the time-reversed
template, normalized correlation. Walk through `barker_demo.m` line by line:
why `fliplr`, why divide by local energy, why Barker codes.
Task: detect the preamble at SNR 0 dB and −6 dB; where does it fail?

## C. Lydkort-modem

**10 AFSK-modulation**
Bits → tones. Bell 202 style: 1200 baud, mark 1200 Hz, space 2200 Hz.
Phase-continuous FSK (integrate the frequency) vs. naive switching, and how
the spectrum shows the difference. Task: `y = afsk_mod(bits, fs)` + wav file.

**11 Demodulation**
Non-coherent detection (two band-pass filters + envelope, or Goertzel:
not shipped with Octave 9 / signal 1.4, so the user writes it, a good
exercise in difference equations),
bit decision, sampling in the middle of the bit. Task: `bits = afsk_demod(y,
fs)` recovers the bits from module 10 without errors.

**12 Synkronisering og rammer**
Preamble detection (module 9) to find start, frame format (preamble, length,
payload, checksum), timing error and how it grows over a frame.
Task: send a text string through a wav file and back.

**13 Kanal og BER**
AWGN, `awgn` (communications), Eb/N0 vs. SNR, Monte Carlo BER, `semilogy`.
Compare with theory for non-coherent FSK: `0.5*exp(-EbN0/2)`.
Task: BER curve 0–12 dB, simulation vs. theory in one plot.

**14 Den rigtige lyd**
End to end through speakers and microphone with `pw-play`/`pw-record` on the
host: gain, clipping, sample rate mismatch, DC, echo. The user decides what to
improve. This module is open-ended.
