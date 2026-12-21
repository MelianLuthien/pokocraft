# Build from source

The mod is a single C file, [`src/pokocraft.c`](../src/pokocraft.c), that uses
the Modtopia SDK header (`<modtopia/modtopia.h>`). The header ships with the
Modtopia SDK and is not part of this repository.

Zig builds every platform from either system. Use a full Zig (0.17.1 was used);
the stripped Zig bundled with Recompia has no Linux libc.

```sh
# Windows x64
zig cc -target x86_64-windows-gnu -shared -std=c11 -O2 -Wall -Wextra -Werror \
  -I "path/to/modtopia/include" \
  -o "bin/windows-x64/mod.dll" "src/pokocraft.c"

# Linux x64 and Steam Deck (-s keeps local paths out of the library)
zig cc -target x86_64-linux-gnu.2.31 -shared -fPIC -std=c11 -O2 -Wall -Wextra -Werror -s \
  -I "path/to/modtopia/include" \
  -o "bin/linux-x64/mod.so" "src/pokocraft.c"

# Linux arm64, and Android arm64 (the same file, see below)
zig cc -target aarch64-linux-gnu.2.31 -shared -fPIC -std=c11 -O2 -Wall -Wextra -Werror -s \
  -I "path/to/modtopia/include" \
  -o "bin/linux-arm64/mod.so" "src/pokocraft.c"
cp bin/linux-arm64/mod.so bin/android-arm64/mod.so
```

The mod calls no C library function, so the Linux libraries import nothing and
need no libc at all. That is why the same arm64 file also serves Android: Zig
cannot target Android's libc (bionic), and the Android loader accepts a library
with no dependencies. Build it with the Android NDK instead if you prefer.

Then package `mod.toml` and the four libraries in `bin/` into a `.pkmod`: a zip
with exactly those five paths, using forward slashes.

[Back to the README](../README.md)
