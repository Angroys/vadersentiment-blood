# vadersentiment-blood: a port of the Python library vaderSentiment in Blood

vadersentiment-blood is an independent port of part of the Python library [vaderSentiment](https://github.com/cjhutto/vaderSentiment) 3.3.2 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: whether a short English text is positive or negative. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/nlp.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`SentimentIntensityAnalyzer().polarity_scores` with all rules, the whole lexicon and all emoji

**Limits:** The lexicon is part of the library, so it cannot be changed or replaced. The original makes small letters of the whole text again for each word with a value, so long texts gain more than short ones.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/vadersentiment-blood.git
cd vadersentiment-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("vaderSentiment")
```

## Tests

4 tests in Blood, and 2493 cases with the same result as the original. The port refused 4 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 100 short posts, one by one | 8.19 | 0.65 | 13 times faster |
| One text of 100 sentences | 24.1 | 0.33 | 73 times faster |
| One sentence of 4 words | 0.0244 | 0.00386 | 6.3 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can vadersentiment-blood replace the Python library vaderSentiment?

Only for the part it covers: `SentimentIntensityAnalyzer().polarity_scores` with all rules, the whole lexicon and all emoji. The lexicon is part of the library, so it cannot be changed or replaced. The original makes small letters of the whole text again for each word with a value, so long texts gain more than short ones. For input it does not cover it stops with an error. You build it yourself, and importing vaderSentiment still loads the original.

### Is vadersentiment-blood faster than vaderSentiment?

In the main task (100 short posts, one by one) this project measured 8.19 ms for the original and 0.65 ms for the Blood version, which is 13 times faster. No measured task was slower.

### Does vadersentiment-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
