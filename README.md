**English** | [简体中文](README.zh-CN.md)

# AI Is Always a Tool: Operational Autonomy and Practice Attribution

**Yugui Yu** (YYG Strategy Lab)

Eighth paper of the [human-referential fitting theory](https://github.com/yuyuguilab/practice-fitting-theory) program. "AI is a tool" is a normative stance within the theory; recent capacity gains, recursive self-improvement, and AI-assisted scientific discovery confront it with a question it cannot answer as a norm: systems already act autonomously --- are they still tools? This paper argues that the stance is not merely a norm but a fact:

- **The thesis** — the tool is a position within a practice, and AI's position is that of a tool, always --- however autonomous it becomes, so long as it has no mind.
- **The three interfaces** — an activity carried out by a person using AI systems is that person's practice, provided three interfaces sit on the human side: who poses the problem (goal setting), who sets the standard (verification standard), and where the output returns (deployment gate).
- **The structure** — three arguments support the thesis; two objections fix its structure; the mechanism of return explains why the thesis holds and what it demands.
- **The discourses** — intelligence fetishism and replacement fear, seemingly opposite, are answered by the same distinction.
- **The deliverables** — five falsification clauses and a three-question attribution protocol.

## Build

```bash
tectonic paper_zh.tex   # Chinese edition (Fandol fonts fetched on first run)
tectonic paper.tex      # English edition
```

Requires [tectonic](https://tectonic-typesetting.dev/). The first run downloads the CTAN bundle over the network; later builds work offline with `tectonic --only-cached`.

## Contents

- `paper.tex` / `paper.pdf` — English edition
- `paper_zh.tex` / `paper_zh.pdf` — Chinese edition
- `README.md` / `README.zh-CN.md` — this file

## Cite

Yugui Yu. *AI Is Always a Tool: Operational Autonomy and Practice Attribution*. Zenodo, v1.0.3. doi:[10.5281/zenodo.24744012](https://doi.org/10.5281/zenodo.24744012) (concept DOI; resolves to the latest version)

```bibtex
@article{yu2026tool,
  author  = {Yugui Yu},
  title   = {AI Is Always a Tool: Operational Autonomy and Practice Attribution},
  journal = {Zenodo},
  year    = {2026},
  version = {v1.0.3},
  doi     = {10.5281/zenodo.24744012},
  url     = {https://doi.org/10.5281/zenodo.24744012}
}
```

## License

CC BY 4.0. Author: Yugui Yu (YYG Strategy Lab).
