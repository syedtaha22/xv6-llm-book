# xv6-llm-book

LaTeX source for a technical book documenting the integration of a minimal LLM inference runtime (based on `llama2.c`) into the xv6-riscv teaching operating system.

---

## Overview

The book describes the project goals, design decisions, kernel and userland changes, the inference engine implementation, networking and persistence mechanisms, and the performance experiments carried out during the course project.

The text is organized into three parts:

- Part I — Foundations: C library, strings, math, and core xv6 concepts
- Part II — LLM integration: the inference runtime, model/weight handling, networking, and persistence
- Part III — Concurrency and scheduling: threads, parallelism, and schedulers

---

## Repository layout

- `*.tex` — chapter source files (e.g. `p1-chp01-xv6.tex`, `p2-chp07-llama2-code.tex`)
- `build/` — intermediate files produced during compilation
- `Makefile` — build rules (produces `book.pdf`)

---

## Build (quickstart)

Requirements (Ubuntu/Debian):

```bash
sudo apt update && sudo apt install -y texlive-latex-extra latexmk
```

Build the book:

```bash
make
```

Clean intermediate files:

```bash
make clean
```

---

## Project context & credits

This work was completed as part of an Operating Systems course. The implementation and materials were prepared by Syed Taha, Hamna Sajid, Hadiya Muneeb, and Zarmeen Rahman; supervision and guidance were provided by Dr. Salman and TA Abdul Wasay. See `acks.tex` for the full foreword and acknowledgments.

Runtime source and ancillary materials are available at: https://github.com/syedtaha22/xv6-llm-runtime-arch

Contact for questions or bug reports: s.taha.29208@khi.iba.edu.pk

---

## Contributing

- Open issues for bugs or suggestions and submit pull requests for content changes.
- Add new chapters as `p*-chpNN-*.tex` and update `book.tex` accordingly.
- Place images in `milestones/images/` or a dedicated `images/` folder and reference them in chapters.
- Run `make` locally before submitting a PR.

---

## License

This repository is licensed under the MIT License. See `LICENSE` for details.