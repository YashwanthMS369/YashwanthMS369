## Hi, I'm Yashwanth 👋

I'm an M.Tech student in Computer Science at **IISc Bangalore** (GATE 2026 CS, All India Rank 85), after four years as a software engineer. I work on systems: memory isolation, GPU kernels, CPU scheduling and caches. I care about measuring things properly.

🌐 **Portfolio:** [yashwanthms369.github.io/Portfolio](https://yashwanthms369.github.io/Portfolio/) &nbsp;·&nbsp; 💼 [LinkedIn](https://linkedin.com/in/yash-ms) &nbsp;·&nbsp; ✉️ yashwanth.ms.369@gmail.com

### What I built at IISc (Fall 2026)

| Project | What it does | Result |
|---|---|---|
| **mpk-kv-guard** (Computer Systems Security) | Gives each user of a single llama.cpp inference server their own Intel MPK protection key, so a memory bug in one user's request can't read another user's KV cache or corrupt the model. ERIM-style call gates, per-user heap, seccomp-BPF hardening. | 5/5 injected attacks blocked by the CPU, 74 ns per user switch (147× cheaper than `mprotect`), no decode slowdown |
| **Grouped GEMM on GPU** (HPCA) | Five CUDA versions of a grouped matrix multiply with fused bias + ReLU: coalescing, shared-memory and register tiling, kernel fusion, one grouped launch. Every step explained with Nsight counters. | Up to 27.4× faster than the baseline on an RTX 2080 Ti |
| **SMT co-scheduling** (HPCA) | Classifies 10 unknown jobs with `perf` counters, measures all 45 pairs on SMT sibling threads with `perf_event_open`, then searches all 945 pairings. | Schedule score 1.555/2.0, beating the "memory with compute" rule (1.503) |
| [**Hawkeye in ChampSim**](https://github.com/YashwanthMS369/ChampSim-Hawkeye) (HPCA) | Hawkeye cache replacement (ISCA 2016): OPTgen, a PC-based predictor and RRIP aging as unit-tested modules, evaluated against LRU on SPEC CPU2006 traces. | |

### Before IISc
- **SDE (Consultant), Kaaya Tech, Inc.** (2024–2025): AR/VR training apps in Unity and C#
- **UI/UX Developer, Kaaya Virtualization Tech (HoloWorld)** (2022–2024): AR/VR/PC interfaces and React frontends
- **SDET, Kaaya Virtualization Tech (HoloWorld)** (2021–2022): HoloSuit hardware and AR/VR app testing

### Tools I use
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white) ![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white) ![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white) ![React](https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61DAFB) ![Node.js](https://img.shields.io/badge/Node.js-6DA55F?style=flat-square&logo=node.js&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

Also: x86-64 assembly, Intel MPK, seccomp-BPF, `perf`, Nsight Compute and Systems, ChampSim.

Fun fact: trader come cricketer 🏏
