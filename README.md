# Timestamp Converter

A zero-dependency, single-file web tool that converts between Unix timestamps
and human-readable dates — and tells you how far away a moment is in plain
words ("3 hours ago", "in 2 days").

## Features

- **Live clock** — current Unix time in seconds and milliseconds, updating every
  second, with one-click copy.
- **Timestamp → date** — paste a timestamp in seconds or milliseconds (auto-detected);
  see the local time, UTC time, ISO 8601 string and relative time. Quick-fill
  chips for *Now*, *Start of today*, *A week ago* and *2000-01-01*.
- **Date → timestamp** — pick a local date and time and get the Unix timestamp
  in seconds and milliseconds, plus UTC and relative time.
- **Fully offline** — all conversion happens in the browser; nothing is sent
  anywhere.

## Usage

Just open `index.html` in any browser — no build step, no server, no
dependencies. Or serve it statically, e.g.:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/index.html
```

## How it works

- A value with an absolute magnitude ≥ 10¹² is treated as milliseconds,
  anything smaller as seconds (covers every realistic date).
- Relative time picks the largest fitting unit (years → months → days →
  hours → minutes → seconds) and phrases it as "… ago" or "in …".

## License

MIT — do whatever you like with it.
