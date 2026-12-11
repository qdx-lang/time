# time

Independent wall-clock, CPU, and peak-RSS measurement and interleaved A/B comparison tool written in [qdx](https://github.com/qdx-lang/qdx).

## Build and test

```sh
qdx build . -o build/time
qdx test .
```

## Usage

Measure a single run or multiple runs:

```sh
./build/time run --pin-cpu 0 -- bootstrap/qdx build compiler -o /tmp/out
./build/time run -n 7 -w 1 --pin-cpu 0 -- bootstrap/qdx build tasks -o /tmp/out
```

Compare two commands in interleaved A/B pairs with median, delta, ratio, and 95% CI:

```sh
./build/time compare -n 7 -w 1 --pin-cpu 0 \
  "old-qdx build compiler -o /tmp/a" \
  "new-qdx build compiler -o /tmp/b"
```
