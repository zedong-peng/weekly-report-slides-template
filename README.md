# weekly-report-slides-template

A minimal Beamer template for weekly research reports, designed to work well with AI-generated blog drafts and AI-generated meeting summaries.

## What is included

```text
slides/
  beamer_template.tex
  .latexmkrc
  clean_latex.sh
examples/
  blog.md
  summary.md
```

## Workflow

1. Collect the week's progress, experiment outputs, and any meeting notes.
2. Ask your coding agent to write a short blog-style draft first.
3. Convert that draft into slides using `slides/beamer_template.tex`.
4. Compile with XeLaTeX or `latexmk`.
5. Use the AI summary as a memory aid after the meeting for follow-up tasks.

## Recommended prompting pattern

Give your agent:

- the blog draft for the week
- the `slides/beamer_template.tex` file
- optional experiment result directories
- optional meeting summary in `examples/summary.md`

Then ask it to:

- preserve a clear reporting logic
- keep slide English short and clean
- use section structure consistently
- avoid overly dense bullet lists
- update tables or figures from the provided experiment outputs

## Compile

From `slides/`:

```bash
latexmk beamer_template.tex
```

or

```bash
xelatex -interaction=nonstopmode beamer_template.tex
```

## Notes

- The template supports both Chinese and English via `ctex`.
- `clean_latex.sh` removes common auxiliary build files.
- This repo intentionally keeps the slide template minimal so it can be adapted to different labs and reporting styles.

## License

MIT
