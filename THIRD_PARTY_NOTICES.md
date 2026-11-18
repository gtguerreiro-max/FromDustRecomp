# Third-party notices

This repository's own code is under the [MIT License](LICENSE). What it contains, modifies or
follows from other projects, with their licenses:

- **Xenia Canary** (BSD-3-Clause, below):
  - `patches/xenia.patch` modifies [Xenia Canary](https://github.com/xenia-canary/xenia-canary),
    whose graphics backend, XMA decoder and audio driver the build uses;
  - `third_party/xenia_gpu/` builds those parts of Xenia, with thin shims in place of its CPU,
    kernel and memory; `ffmpeg.cmake` is generated from Xenia's `third_party/CMakeLists.txt`;
  - `runtime/gpu/native/texture_storage.cpp` adapts layout rules from Xenia's
    `texture_util.cc`, and `runtime/kernel/exports_xam.cpp` follows the behaviour of Xenia's
    `xam_*.cc`.
- **XenonRecomp** and **XenosRecomp** (MIT, Copyright (c) 2025 hedge-dev and contributors):
  `patches/xenonrecomp.patch` and `patches/xenosrecomp.patch` modify
  [XenonRecomp](https://github.com/hedge-dev/XenonRecomp) and
  [XenosRecomp](https://github.com/hedge-dev/XenosRecomp); `runtime/kernel/loader.cpp` uses the
  ordinal-to-name tables of XenonRecomp's XenonUtils.
- **plume** (MIT, Copyright (c) 2024 renderbag and contributors): `patches/plume.patch`
  modifies [plume](https://github.com/renderbag/plume).
- **ReGPU** (MIT, Copyright (c) 2026 Scott): the structure of `runtime/gpu/native/upscaler.cpp`
  (NGX initialisation, feature recreation, evaluate parameters, Halton jitter phases) follows
  [ReGPU](https://github.com/zer0ducksgiven/ReGPU)'s `dlss.cpp`.
- NVIDIA DLSS, Streamline and the NGX SDK are under NVIDIA's licenses and fetched separately;
  they are not in this repository.

The MIT-licensed projects above are under the same terms as this repository's [LICENSE](LICENSE),
with their own copyright lines as given.

From Dust is © Ubisoft. This license covers none of the game: no game files, data or generated
code are in this repository. This project is not affiliated with or endorsed by Ubisoft.

## Xenia Canary (https://github.com/xenia-canary/xenia-canary)

```
Copyright (c) 2015, Ben Vanik.
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:
    * Redistributions of source code must retain the above copyright
      notice, this list of conditions and the following disclaimer.
    * Redistributions in binary form must reproduce the above copyright
      notice, this list of conditions and the following disclaimer in the
      documentation and/or other materials provided with the distribution.
    * Neither the name of the project nor the
      names of its contributors may be used to endorse or promote products
      derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL BEN VANIK BE LIABLE FOR ANY
DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

