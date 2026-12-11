# time

A drop-in GNU `time` clone written in [qdx](https://github.com/qdx-lang/qdx), extended with high-precision monotonic wall-clock timing, CPU pinning, multi-run summaries, and interleaved A/B comparison.

## Build and test

```sh
qdx build . -o build/time
qdx test .
```

## Usage

### Direct GNU `time` invocation (writes to stderr unless `-o` is given)

```sh
./build/time qdx build tasks -o /tmp/out
./build/time -v qdx build compiler -o /tmp/out
./build/time -p ls -la
./build/time -f "%e %U %S %P %M %R %F %w %c %x" true
TIME="%C\t%e\t%M" ./build/time true
./build/time -o bench.log -a -f "%C\t%e\t%M" true
./build/time -q false
./build/time -n 7 -w 1 --pin-cpu=0 --silent qdx build tasks -o /tmp/out
```

Supported `-f` / `$TIME` specifiers: `%e`, `%E`, `%U`, `%S`, `%P`, `%M`, `%D`, `%K`, `%X`, `%p`, `%t`, `%R`, `%F`, `%W`, `%I`, `%O`, `%s`, `%r`, `%k`, `%w`, `%c`, `%Z`, `%x`, `%C`, `%%`, `\n`, `\t`, `\\`.

### Interleaved A/B `compare` mode

```sh
./build/time compare -n 7 -w 1 --pin-cpu 0 -v \
  "old-qdx build compiler -o /tmp/a" \
  "new-qdx build compiler -o /tmp/b"
```
