# jdcal-blood: a port of the Python library jdcal in Blood

jdcal-blood is an independent port of part of the Python library [jdcal](https://github.com/phn/jdcal) 1.4.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: Julian dates, as astronomers use them. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/dates.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`gcal2jd`, `jd2gcal`, `jcal2jd`, `jd2jcal` and `is_leap`, and a new `gcal2jd_many` for lists

**Limits:** Years, months and days below a thousand million. The work per date is tiny, so a single call gains little.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/jdcal-blood.git
cd jdcal-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("jdcal")
```

## Tests

3 tests in Blood, and 714 cases with the same result as the original. The port refused 2 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 1,000 dates to Julian dates, one call each | 1.39 | 1.43 | about the same |
| 1,000 Julian dates to dates, one call each | 2.87 | 2.1 | 1.4 times faster |
| 1,000 dates in one call (new function) | 1.31 | 0.274 | 4.8 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can jdcal-blood replace the Python library jdcal?

Only for the part it covers: `gcal2jd`, `jd2gcal`, `jcal2jd`, `jd2jcal` and `is_leap`, and a new `gcal2jd_many` for lists. Years, months and days below a thousand million. The work per date is tiny, so a single call gains little. For input it does not cover it stops with an error. You build it yourself, and importing jdcal still loads the original.

### Is jdcal-blood faster than jdcal?

In the main task (1,000 dates to Julian dates, one call each) this project measured 1.39 ms for the original and 1.43 ms for the Blood version, which is about the same. No measured task was slower.

### Does jdcal-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-2-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
