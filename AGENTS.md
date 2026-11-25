# AGENTS.md

Guidance for AI agents working in this repository.

## Project

This repository holds the author's MScAC (Master of Science in Applied Computing, University of Toronto) internship research report.

Project context (subject, company, problems, results) is not yet recorded here. The author provides it later. Until then, agents MUST NOT invent or infer facts about the company, the systems, the data, or the results.

## Layout

| Path | Purpose |
| --- | --- |
| `report/report.tex` | The report source. Single file, `ut-thesis` class. |
| `report/references.bib` | BibTeX database. |
| `report/figures/` | Figures, loaded by bare filename through `\graphicspath`. |
| `report/report.pdf` | Built report. Committed. |
| `report/build/` | Build output. Gitignored. |
| `private/` | Program-supplied reference material. Gitignored. |

## Confidentiality

- Agents MUST NOT commit, push, or stage anything under `private/`. It holds the program template, the program's writing guide, and another student's report.
- Agents MUST NOT copy text from `private/` into tracked files, apart from the template's LaTeX structure already in `report/report.tex`.
- Agents MUST NOT add confidential company information to tracked files: internal system names, customer data, internal metrics, source code, or credentials. When unsure whether a detail is confidential, ask the author.
- The repository is private. Agents MUST NOT change its visibility or push to any other remote.
- The industry supervisor reviews the report for disclosure before submission. Write so the report stays general enough to pass that review.

## Report requirements

These rules come from the MScAC writing guide in `private/`.

- Length SHOULD be 8–12 pages. Content matters more than length.
- The work MUST read as applied research: exploring, combining, and evaluating research results into a study or prototype. A list of programming tasks does not qualify.
- The title page MUST state the project title, the author, the partner company, the academic and industry supervisors, that the report fulfils the MScAC degree requirement, the Department of Computer Science, the University of Toronto, and the date.
- The abstract MUST fit on one double-spaced page and MUST stand alone. The program publishes it on its website, so it MUST NOT contain confidential details.
- Acknowledgements are optional. A third-party funder, such as Mitacs or NSERC, may require formal acknowledgement.

Chapters and what each MUST cover:

1. **Background Information**: what the company does and why; the overall problem and how it serves the company's goals; the specific piece the author worked on; the author's exact role. Attribution of each person's contribution applies only when several MScAC students share a project; this project had one, so the report does not credit teammates.
2. **Research Goals and Outcomes**: the research goals, why they matter, and formal problem definitions; how the goals were met, including any change from the initial goals; a literature review that shows the novelty of the work.
3. **Methodologies**: the research done and methods used; the implementation and algorithm choices, in enough detail to repeat the work; the purpose of each step, with references to prior work.
4. **Results and Discussions**: key findings, most important first. For each result, state the purpose, the experimental approach, the results, and their interpretation. Figures and tables MUST make sense without the text.
5. **Conclusions and Future Research Plans**: the answer to the research question and the take-home points; how others can use the findings; the impact on the company and beyond; open research questions and planned work; any expected publications, patents, or other IP.

References and appendices follow the chapters.

## Writing style

- Use plain words, short sentences, and active voice. Cut words that add nothing.
- Avoid stock phrases and buzzwords, such as "delve", "seamlessly", "robust", or "game-changer".
- Use a formal academic register. Define every term and acronym at first use.
- Back every factual claim about prior work with a citation.
- Never fabricate results, numbers, citations, or quotes. Leave a `% TODO:` comment where content is missing.

Settled decisions:

- Voice: use "we". MUST NOT use "I". Never refer to the writer as "the author" in the report; use "we" throughout, including Chapter 1.
- Citation style: `plain` (numbered, sorted by author), matching the example report.

## LaTeX conventions

- Keep the template's title page macro and chapter order unchanged.
- Keep `hyperref` as the last package loaded.
- Label chapters as `ch:`, sections `sec:`, figures `fig:`, tables `tab:`, and equations `eq:`. Use `\ref` or `\eqref`, never hard-coded numbers.
- Put each sentence on its own line so diffs stay readable.
- Store figures as vector PDF where possible. Use PNG for raster images.
- Add references to `references.bib` with a stable key, such as `author2024keyword`. Include a DOI or URL when one exists.

## Build

Requirements: TeX Live with `latexmk`, the `ut-thesis` class, and `cm-super` fonts. On a TeX Live basic install, add the class and fonts with:

```sh
tlmgr --usermode install ut-thesis cm-super
```

To build, run from `report/`:

```sh
latexmk
```

`report/.latexmkrc` writes build files to `report/build/` and places `report.pdf` in `report/`. To remove build output, run `latexmk -c`. Do not use `latexmk -C`, which also deletes the committed `report.pdf`.

BibTeX reports "I found no \citation commands" until the report has its first `\cite`. The References chapter appears once it does.

Before committing a change to `report.tex` or `references.bib`, rebuild and commit the updated `report.pdf` with it.
