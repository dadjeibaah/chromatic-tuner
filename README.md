# chromatic-tuner

A one-page chromatic tuner for finding and marking scale notes on ribbon and fretless instruments, such as an Otamatone.

Live: https://dadjeibaah.github.io/chromatic-tuner/

- Shows the nearest note, octave, cents sharp or flat, and frequency
- Ticks off each note of the scale once you hold it in tune
- Plays reference tones, so you can match by ear without the mic

It is a single `index.html` with no build step. Pitch detection (YIN) runs in the browser, and audio is never recorded or uploaded. The mic needs HTTPS or `localhost`; to run it locally, use `python3 -m http.server`.
