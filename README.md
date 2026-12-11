# time

A GNU `time` clone written in [qdx](https://github.com/qdx-lang/qdx), extended with high-precision monotonic wall-clock timing, CPU pinning, multi-run summaries, and interleaved A/B comparison.

## Build and test

```sh
qdx build . -o build/time
qdx test .
```

## Usage

### GNU `time` compatible `run` mode (writes to stderr unless `-o` is given)

```sh
./build/time run -- bootstrap/qdx build tasks -o /tmp/out
./build/time run -v -- bootstrap/qdx build compiler -o /tmp/out
./build/time run -p -- /bin/true
./build/time run -f "%e %U %S %P %M %R %F %w %c %x" -- /bin/true
./build/time run -o bench.log -a -f "%C\t%e\t%M" -- /bin/true
./build/time run -n 7 -w 1 --pin-cpu 0 -q -- bootstrap/qdx build tasks -o /tmp/out
```

Supported `-f` format specifiers: `%e`, `%E`, `%U`, `%S`, `%P`, `%M`, `%R`, `%F`, `%W`, `%I`, `%O`, `%s`, `%r`, `%k`, `%w`, `%c`, `%Z`, `%x`, `%C`, `%%`, `\n`, `\t`, `\\`.

### Interleaved A/B `compare` mode

```sh
./build/time compare -n 7 -w 1 --pin-cpu 0 -v \
  "old-qdx build compiler -o /tmp/a" \
  "new-qdx build compiler -o /tmp/b"
```
