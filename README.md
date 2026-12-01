# bidama-mitoshi

mitoshi (見通し): a clear view ahead — what a running program shows of itself. Its levels: `rogu` (ログ, a structured log line at a level, written to stderr as JSON), `tsuiseki` (追跡, a span of work with a trace id, written to the log or a sink), `keisoku` (計測, counters, gauges and histograms a program keeps while it runs)

mitoshi (見通し): a blue bidama: a clear view ahead — what a running program shows of itself. Its levels

## Use

In a project's Bluefile:

```
source("bidama-mitoshi", "github:pleme-io/bidama-mitoshi", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("mitoshi", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/mitoshi/mitoshi.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/mitoshi` with its history.
