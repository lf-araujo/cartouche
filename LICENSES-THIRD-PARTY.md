# Third-party licenses

Cartouche includes code from these projects.

## sandwall (https://github.com/capocasa/sandwall)

```
MIT License

Copyright (c) 2026 Carlo Capocasa

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## wkbnode (a separate program shipped beside Cartouche)

The `wkbnode` binary in the download is not part of Cartouche's MIT-licensed
code: it is a separate program that Cartouche starts and talks to over HTTP
on 127.0.0.1. It is distributed under the GNU General Public License,
version 3, and links c-toxcore (GPL-3, https://github.com/TokTok/c-toxcore)
and libsodium (ISC, https://libsodium.org), both linked in statically. Its
complete source:

- wkbnode itself: https://github.com/lf-araujo/wkb-dag-tox (GPL-3.0-or-later),
  including `tools/cross-deps.sh`, which builds the static libraries
- the engine it is built on: https://github.com/lf-araujo/wkb-dag-ledger (MIT)
- the Tox binding: https://github.com/lf-araujo/nim-tuntox (GPL-3)
- c-toxcore 0.2.19: https://github.com/TokTok/c-toxcore/releases/tag/v0.2.19
- libsodium 1.0.20: https://download.libsodium.org/libsodium/releases/

Each release names the commits its wkbnode was built from.
