# bloodtail

A colorized `tail`: last N lines, follow mode, pattern
highlighting, and automatic log-level colors. Written in [Blood](https://blood-lang.org/), the pre-alpha
systems language from Anomaly (the OpenCode team). Built on 2026-12-30
against **Blood 0.0.28**. Blood is early pre-alpha with no backward
compatibility, so expect this code to need changes as the language moves.

## Usage

```
bloodtail [OPTIONS] [FILE...]
  -n N, --lines N   print the last N lines (default 10)
  -f, --follow      keep printing appended lines (files only)
  -e WORD           highlight WORD (repeatable)
  -q, --quiet       never print file headers
      --color=WHEN  auto (default), always, or never
  -h, --help        this help
  -V, --version     version
```

With no FILE (or FILE `-`), reads stdin. Multiple files get
`==> file <==` headers, including when a followed file gains new
lines. Whole-word log levels are colored automatically: ERROR/FATAL
red, WARN/WARNING yellow, INFO green, DEBUG cyan, TRACE gray;
`-e` patterns are bold magenta and win over level colors.

Follow mode polls file sizes every 250 ms and only emits complete
lines, so a half-written line is never printed in pieces; truncation
is reported on stderr and following resumes from the start. Honest
limits: whole files are re-read on each poll (fine for logs, not for
gigabyte files), there is no inotify, no `-F` reopen-by-name, and no
`+N` start-from-line mode.

## Build

```sh
# install Blood first: https://blood-lang.org/
blood test
blood build   # produces ./bloodtail (372 KB on Linux x86-64)
```

## License

MIT
